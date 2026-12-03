---
title: "Milestone 1: Thu thập dữ liệu arXiv & Siêu dữ liệu tham khảo"
short_title: "Milestone 1: Crawling"
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Milestone 1: Thu thập dữ liệu arXiv & Siêu dữ liệu tham khảo

Chương này trình bày thiết kế hệ thống, quy trình thu thập dữ liệu đa phiên bản, thống kê kho ngữ liệu và kết quả benchmark hiệu năng trên **Google Colab (CPU-only)** cho **Milestone 1** (`src/m1_crawling/`). Toàn bộ bảng số liệu và biểu đồ tương tác bên dưới được sinh tự động khi biên dịch Jupyter Book từ `m1_summary.json` (và tùy chọn `m1_resource_log.jsonl`).

```{code-cell} ipython3
:tags: [remove-input]

import json
from pathlib import Path
import pandas as pd

try:
    import plotly.graph_objects as go
    from plotly.subplots import make_subplots
    HAS_PLOTLY = True
except ImportError:
    HAS_PLOTLY = False
    import matplotlib.pyplot as plt

CANDIDATE_DIRS = [
    Path("data/01_crawling"),
    Path("../data/01_crawling"),
    Path("data/metadata"),
    Path("../data/metadata"),
    Path("."),
]

def find_file(filename: str) -> Path | None:
    for d in CANDIDATE_DIRS:
        p = d / filename
        if p.exists():
            return p
    return None

summary_path = find_file("m1_summary.json")
res_log_path = find_file("m1_resource_log.jsonl")
assert summary_path is not None, "Không tìm thấy m1_summary.json trong thư mục dữ liệu M1."

m1_data = json.loads(summary_path.read_text(encoding="utf-8"))
TARGET_N = m1_data["target_scale_papers"]
M1 = m1_data["members"]["member_1"]
M2 = m1_data["members"]["member_2"]
M3 = m1_data["members"]["member_3"]

PALETTE = {
    "primary": "#1F4E79",
    "secondary": "#2E8B57",
    "accent": "#D97706",
    "danger": "#DC2626",
    "muted": "#64748B",
}
```

## 1. Kiến trúc hệ thống & Quy trình thu thập dữ liệu

Pipeline Milestone 1 trong `src/m1_crawling/` được thiết kế theo mô hình **producer–consumer đa luồng** nhằm tách biệt các nút thắt I/O mạng và giải nén cục bộ, đồng thời tuân thủ nghiêm ngặt quy tắc giới hạn tần suất (rate limiting) của arXiv và Semantic Scholar:

1. **Khám phá danh sách bài báo & phiên bản (`generate_ids.py`, `discovery.py`)**:
   - Tạo danh sách arXiv ID đầu vào (`data/inputs/arxiv_ids.txt`), gọi **arXiv API** (`export.arxiv.org/api/query`) theo từng lô (`BATCH_SIZE = 50`) với bộ giới hạn tần suất 3 giây/request (`rate_limiter.py`) để lấy siêu dữ liệu và xác định số phiên bản mới nhất (`v1..vn`).
2. **Tải mã nguồn toàn văn đa phiên bản & Loại bỏ hình ảnh (`downloader.py`, `extractor.py`, `crawler.py`)**:
   - Sử dụng 3 hàng đợi (`metadata_queue`, `download_queue`, `extraction_queue`) cùng `NUM_DOWNLOADERS = 2` và `NUM_EXTRACTORS = 2`.
   - Tải riêng từng phiên bản qua endpoint `https://export.arxiv.org/src/{arxiv_id}v{k}` vào thư mục `data/raw/<arxiv_id>/v<k>/`.
   - **Loại bỏ hình ảnh ngay khi giải nén**: Xóa toàn bộ tệp nhị phân thuộc nhóm `IMAGE_EXTENSIONS` (`.png`, `.jpg`, `.jpeg`, `.pdf`, `.eps`, `.gif`, `.bmp`, `.ps`), chỉ giữ lại tệp `.tex` và `.bib` để phục vụ Milestone 2 mà không chỉnh sửa các lệnh `\includegraphics` hay môi trường `figure` trong mã LaTeX.
   - Cơ chế checkpoint nguyên tử (`state.py`) ghi tiến độ vào `data/metadata/papers.jsonl`, cho phép tạm dừng và chạy tiếp (resume) an toàn trên Google Colab.
3. **Thu thập siêu dữ liệu tài liệu tham khảo & Xuất bảng chuẩn (`s2_references.py`, `export_tables.py`)**:
   - Truy vấn **Semantic Scholar Graph API** (`/graph/v1/paper/arXiv:{arxiv_id}`) lưu toàn bộ tài liệu tham khảo thô vào `data/metadata/s2_references.jsonl` (kèm cơ chế thử lại khi gặp HTTP 429).
   - Chuẩn hóa và xuất 2 bảng đầu ra của Milestone 1: `papers_table.jsonl` (`arxiv_id`, `title`, `authors`, `submission_date`, `revised_dates`, `venue`) và `references_table.jsonl` (`arxiv_id`, `ref_arxiv_id`, `ref_title`, `ref_authors`, `ref_submission_date`, `ref_s2_id` — lọc các tham khảo có arXiv ID làm tập ứng viên cho Milestone 3).

## 2. Thống kê kho ngữ liệu thu thập được (Mốc chuẩn 5.000 bài báo)

Trong quá trình triển khai nhóm 3 thành viên trên Google Colab (CPU-only), **Thành viên 2** đã hoàn tất trọn vẹn mốc chuẩn **5.000 bài báo** (khớp với tập dữ liệu dùng cho Milestone 2 và Milestone 3), trong khi **Thành viên 1** (`1.042` bài) và **Thành viên 3** (`1.112` bài) chạy kiểm chứng trên các dải bài nhỏ hơn (và cung cấp trực tiếp tỉ lệ thành công Semantic Scholar chi tiết theo từng pass).

```{code-cell} ipython3
:tags: [remove-input]

# Tính tỉ lệ thành công S2 tham chiếu gộp từ M1 & M3 (2.154 bài)
s2_ok_comb = M1["s2_papers_succeeded"] + M3["s2_papers_succeeded"]
s2_tot_comb = M1["crawled_papers"] + M3["crawled_papers"]
s2_rate_comb = 100.0 * s2_ok_comb / s2_tot_comb
s2_refs_comb = M1["references_total"] + M3["references_total"]
avg_refs_all_comb = s2_refs_comb / s2_tot_comb

overview_rows = [
    ("Số ID đầu vào / Số bài phát hiện (Thành viên 2)", f"{M2['assigned_papers']:,} / {M2['crawled_papers']:,} ({M2['discovery_success_rate_pct']:.2f}%)"),
    ("Tổng số phiên bản lên lịch / Tải & giải nén thành công", f"{M2['versions_scheduled']:,} / {M2['versions_succeeded']:,} ({M2['version_success_rate_pct']:.2f}%)"),
    ("Số phiên bản không có mã nguồn LaTeX (PDF-only / lỗi)", f"{M2['versions_failed']:,} ({100 - M2['version_success_rate_pct']:.2f}%)"),
    ("Tổng số tệp hình ảnh đã loại bỏ", f"{M2['files_removed']:,} tệp"),
    ("Kích thước trung bình / phiên bản (Trước -> Sau bỏ ảnh)", f"{M2['avg_bytes_before_per_version']:,.0f} B ({M2['avg_bytes_before_per_version']/1e6:.2f} MB) -> {M2['avg_bytes_after_per_version']:,.0f} B ({M2['avg_bytes_after_per_version']/1e6:.2f} MB)"),
    ("Kích thước trung bình / bài báo (Trước -> Sau bỏ ảnh)", f"{M2['avg_bytes_before_per_paper']:,.0f} B ({M2['avg_bytes_before_per_paper']/1e6:.2f} MB) -> {M2['avg_bytes_after_per_paper']:,.0f} B ({M2['avg_bytes_after_per_paper']/1e6:.2f} MB)"),
    ("Tỷ lệ tiết kiệm dung lượng nhờ loại bỏ hình ảnh", f"{M2['size_reduction_pct']:.2f}% (giảm {(M2['total_bytes_before_figures'] - M2['total_bytes_after_figures'])/(1024**3):.2f} GiB)"),
    ("Tổng số reference có arXiv ID (bảng `references`, 5.000 bài)", f"{M2['arxiv_references_total']:,} ({M2['avg_arxiv_references_per_paper']:.2f} ref arXiv / bài)"),
    ("Số reference trung bình (tất cả nguồn S2, kiểm chứng trên 2.154 bài M1+M3)", f"{avg_refs_all_comb:.2f} ref / bài (M1: {M1['avg_all_references_per_paper']:.2f}, M3: {M3['avg_all_references_per_paper']:.2f})"),
    ("Tỷ lệ thành công crawl reference metadata S2 (kiểm chứng M1+M3)", f"{s2_rate_comb:.2f}% ({s2_ok_comb:,}/{s2_tot_comb:,} bài)"),
]

pd.DataFrame(overview_rows, columns=["Chỉ số thống kê", "Giá trị đo được"]).style.hide(axis="index").set_properties(**{"text-align": "left"})
```

```{code-cell} ipython3
:tags: [remove-input]

# Biểu đồ 1: Phễu thu thập 5.000 bài & Tác động loại bỏ hình ảnh (GiB)
funnel_labels = [
    "ID đầu vào",
    "Bài phát hiện",
    "Phiên bản lên lịch",
    "Tải & giải nén OK",
    "Không có LaTeX",
]
funnel_vals = [
    M2["assigned_papers"],
    M2["crawled_papers"],
    M2["versions_scheduled"],
    M2["versions_succeeded"],
    M2["versions_failed"],
]
funnel_colors = [
    PALETTE["muted"],
    PALETTE["primary"],
    "#2B6CB0",
    PALETTE["secondary"],
    PALETTE["danger"],
]

gib_before = M2["total_bytes_before_figures"] / (1024**3)
gib_after = M2["total_bytes_after_figures"] / (1024**3)
gib_saved = gib_before - gib_after

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Phễu thu thập & Độ phủ phiên bản (5.000 bài)",
            "Tổng dung lượng trước vs. sau khi xóa 116.219 ảnh (GiB)",
        ),
    )
    fig.add_trace(
        go.Bar(
            x=funnel_vals[::-1],
            y=funnel_labels[::-1],
            orientation="h",
            text=[f"{v:,}" for v in funnel_vals[::-1]],
            textposition="outside",
            marker_color=funnel_colors[::-1],
            showlegend=False,
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            x=["Trước bỏ ảnh", "Tiết kiệm (Ảnh xóa)", "Giữ lại (.tex/.bib)"],
            y=[gib_before, gib_saved, gib_after],
            text=[
                f"{gib_before:.2f} GiB",
                f"{gib_saved:.2f} GiB<br>(-{M2['size_reduction_pct']:.1f}%)",
                f"{gib_after:.2f} GiB<br>({100 - M2['size_reduction_pct']:.1f}%)",
            ],
            textposition="outside",
            marker_color=[PALETTE["muted"], PALETTE["accent"], PALETTE["secondary"]],
            showlegend=False,
        ),
        row=1, col=2,
    )
    fig.update_xaxes(title_text="Số lượng", range=[0, 9600], row=1, col=1)
    fig.update_yaxes(title_text="Dung lượng (GiB)", range=[0, 47], row=1, col=2)
    fig.update_layout(
        height=420,
        template="plotly_white",
        margin=dict(t=60, b=50, l=135, r=30),
    )
    fig.show()
```

Việc loại bỏ hình ảnh ngay trong bước giải nén giúp tổng dung lượng kho nguồn giảm mạnh từ **39,68 GiB** (`42,61 GB`) xuống chỉ còn **3,55 GiB** (`3,81 GB`) — tiết kiệm **91,07%** dung lượng lưu trữ mà vẫn bảo toàn toàn bộ cấu trúc LaTeX cho Milestone 2.

## 3. Đánh giá hiệu năng & Tài nguyên trên Google Colab (CPU-only)

### 3.1 So sánh thực đo & Quy đổi chuẩn hóa về mốc 5.000 bài giữa 3 thành viên

Do Thành viên 1 (`1.042` bài) và Thành viên 3 (`1.112` bài) chạy trên tập con nhỏ hơn 5.000 bài, bảng dưới đây trình bày song song **giá trị thực đo** và **giá trị quy đổi tuyến tính về mốc 5.000 bài** (đối chiếu trực tiếp với mốc thực đo đầy đủ 5.000 bài của Thành viên 2). Riêng **RAM** mang tính ổn định theo kiến trúc streaming đa luồng (không tăng tuyến tính theo số bài), nên giữ nguyên giá trị đo thực tế.

```{code-cell} ipython3
:tags: [remove-input]

def scale_to_5k(val: float, n_crawled: int) -> float:
    return val * (TARGET_N / max(n_crawled, 1))

# Lưu ý: crawler mới của M1/M3 chạy resume (0.73s / 0.40s), nên tham chiếu RAM crawler của M2 (full 5.000 bài)
perf_rows = [
    {
        "Thành viên": "Thành viên 2 (Chuẩn 5.000 bài)",
        "Số bài thực đo": f"{M2['crawled_papers']:,}",
        "Wall Time thực đo (s)": f"{M2['end_to_end_wall_seconds']:,.1f}s ({M2['end_to_end_wall_seconds']/3600:.2f}h)",
        "Wall Time quy đổi 5.000 bài": f"{M2['end_to_end_wall_seconds']:,.1f}s ({M2['end_to_end_wall_seconds']/3600:.2f}h) [Thực đo]",
        "TB / bài (s)": f"{M2['avg_seconds_per_paper']:.2f}s",
        "Peak / Avg RAM Crawler (MB)": f"{M2['crawler_peak_ram_mb']:.2f} / {M2['crawler_avg_ram_mb']:.2f}",
        "Peak / Avg RAM S2 (MB)": f"{M2['s2_peak_ram_mb']:.2f} / {M2['s2_avg_ram_mb']:.2f}",
        "Disk cuối thực đo (MB)": f"{M2['final_disk_mb']:,.1f}",
        "Disk quy đổi 5.000 bài (MB)": f"{M2['final_disk_mb']:,.1f} [Thực đo]",
    },
    {
        "Thành viên": "Thành viên 1 (Tập con)",
        "Số bài thực đo": f"{M1['crawled_papers']:,}",
        "Wall Time thực đo (s)": f"{M1['end_to_end_wall_seconds']:,.1f}s ({M1['end_to_end_wall_seconds']/3600:.2f}h)",
        "Wall Time quy đổi 5.000 bài": f"{scale_to_5k(M1['end_to_end_wall_seconds'], M1['crawled_papers']):,.1f}s ({scale_to_5k(M1['end_to_end_wall_seconds'], M1['crawled_papers'])/3600:.2f}h) [Quy đổi]",
        "TB / bài (s)": f"{M1['avg_seconds_per_paper']:.2f}s",
        "Peak / Avg RAM Crawler (MB)": f"~{M2['crawler_peak_ram_mb']:.2f} / {M2['crawler_avg_ram_mb']:.2f} (tham chiếu M2)",
        "Peak / Avg RAM S2 (MB)": f"{M1['s2_peak_ram_mb']:.2f} / {M1['s2_avg_ram_mb']:.2f}",
        "Disk cuối thực đo (MB)": f"{M1['final_disk_mb']:,.1f}",
        "Disk quy đổi 5.000 bài (MB)": f"{scale_to_5k(M1['final_disk_mb'], M1['crawled_papers']):,.1f} [Quy đổi]",
    },
    {
        "Thành viên": "Thành viên 3 (Tập con)",
        "Số bài thực đo": f"{M3['crawled_papers']:,}",
        "Wall Time thực đo (s)": f"{M3['end_to_end_wall_seconds']:,.1f}s ({M3['end_to_end_wall_seconds']/3600:.2f}h)",
        "Wall Time quy đổi 5.000 bài": f"{scale_to_5k(M3['end_to_end_wall_seconds'], M3['crawled_papers']):,.1f}s ({scale_to_5k(M3['end_to_end_wall_seconds'], M3['crawled_papers'])/3600:.2f}h) [Quy đổi]",
        "TB / bài (s)": f"{M3['avg_seconds_per_paper']:.2f}s",
        "Peak / Avg RAM Crawler (MB)": f"~{M2['crawler_peak_ram_mb']:.2f} / {M2['crawler_avg_ram_mb']:.2f} (tham chiếu M2)",
        "Peak / Avg RAM S2 (MB)": f"{M3['s2_peak_ram_mb']:.2f} / {M3['s2_avg_ram_mb']:.2f}",
        "Disk cuối thực đo (MB)": f"{M3['final_disk_mb']:,.1f}",
        "Disk quy đổi 5.000 bài (MB)": f"{scale_to_5k(M3['final_disk_mb'], M3['crawled_papers']):,.1f} [Quy đổi]",
    },
]
pd.DataFrame(perf_rows).style.hide(axis="index")
```

### 3.2 Biểu đồ giảm dung lượng hình ảnh & So sánh thời gian chạy 5.000 bài

```{code-cell} ipython3
:tags: [remove-input]

members_lbl = ["Thành viên 1\n(1.042 bài)", "Thành viên 2\n(5.000 bài — Chuẩn)", "Thành viên 3\n(1.112 bài)"]
before_mb = [
    M1["avg_bytes_before_per_paper"] / 1e6,
    M2["avg_bytes_before_per_paper"] / 1e6,
    M3["avg_bytes_before_per_paper"] / 1e6,
]
after_mb = [
    M1["avg_bytes_after_per_paper"] / 1e6,
    M2["avg_bytes_after_per_paper"] / 1e6,
    M3["avg_bytes_after_per_paper"] / 1e6,
]
wall_5k_hours = [
    scale_to_5k(M1["end_to_end_wall_seconds"], M1["crawled_papers"]) / 3600.0,
    M2["end_to_end_wall_seconds"] / 3600.0,
    scale_to_5k(M3["end_to_end_wall_seconds"], M3["crawled_papers"]) / 3600.0,
]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Kích thước trung bình mỗi bài báo trước & sau bỏ ảnh (MB)",
            "Thời gian chạy End-to-End chuẩn hóa cho 5.000 bài (giờ)",
        ),
    )
    fig.add_trace(
        go.Bar(
            name="Trước bỏ ảnh (MB)",
            x=members_lbl,
            y=before_mb,
            text=[f"{v:.2f} MB" for v in before_mb],
            textposition="outside",
            marker_color=PALETTE["muted"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="Sau bỏ ảnh (MB)",
            x=members_lbl,
            y=after_mb,
            text=[f"{v:.2f} MB" for v in after_mb],
            textposition="outside",
            marker_color=PALETTE["secondary"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="Thời gian 5.000 bài (giờ)",
            x=members_lbl,
            y=wall_5k_hours,
            text=[f"{v:.2f}h" for v in wall_5k_hours],
            textposition="outside",
            marker_color=[PALETTE["accent"], PALETTE["primary"], PALETTE["accent"]],
            showlegend=False,
        ),
        row=1, col=2,
    )
    fig.update_yaxes(title_text="Dung lượng TB / bài (MB)", range=[0, 12.5], row=1, col=1)
    fig.update_yaxes(title_text="Thời gian (giờ)", range=[0, 7.0], row=1, col=2)
    fig.update_layout(
        height=430,
        barmode="group",
        template="plotly_white",
        legend=dict(orientation="h", yanchor="bottom", y=1.08, x=0.05),
        margin=dict(t=75, b=55, l=55, r=30),
    )
    fig.show()
else:
    display(pd.DataFrame({"Thành viên": members_lbl, "Trước (MB)": before_mb, "Sau (MB)": after_mb, "Giờ (5k)": wall_5k_hours}))
```

### 3.3 Biểu đồ tiêu thụ RAM & Cơ cấu dung lượng đĩa

```{code-cell} ipython3
:tags: [remove-input]

# Biểu đồ 3: Peak vs. Avg RAM (MB) & Cơ cấu dung lượng đĩa cuối cùng (data/raw vs. data/metadata)
ram_phases = [
    "Crawler\n(TV2 - 5k bài)",
    "S2 Refs\n(TV2 - 5k bài)",
    "S2 Refs\n(TV1 - 1.042 bài)",
    "S2 Refs\n(TV3 - 1.112 bài)",
]
ram_peak = [
    M2["crawler_peak_ram_mb"],
    M2["s2_peak_ram_mb"],
    M1["s2_peak_ram_mb"],
    M3["s2_peak_ram_mb"],
]
ram_avg = [
    M2["crawler_avg_ram_mb"],
    M2["s2_avg_ram_mb"],
    M1["s2_avg_ram_mb"],
    M3["s2_avg_ram_mb"],
]

disk_members = ["Thành viên 1\n(1.042 bài)", "Thành viên 2\n(5.000 bài)", "Thành viên 3\n(1.112 bài)"]
raw_mb = [M1["raw_dir_bytes"] / (1024**2), M2["raw_dir_bytes"] / (1024**2), M3["raw_dir_bytes"] / (1024**2)]
meta_mb = [M1["metadata_dir_bytes"] / (1024**2), M2["metadata_dir_bytes"] / (1024**2), M3["metadata_dir_bytes"] / (1024**2)]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Tiêu thụ RAM: Peak vs. Average RSS (MB)",
            "Cơ cấu dung lượng lưu trữ cuối cùng (MiB)",
        ),
    )
    fig.add_trace(
        go.Bar(
            name="Peak RAM (MB)",
            x=ram_phases,
            y=ram_peak,
            text=[f"{v:.1f}" for v in ram_peak],
            textposition="outside",
            marker_color=PALETTE["primary"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="Average RAM (MB)",
            x=ram_phases,
            y=ram_avg,
            text=[f"{v:.1f}" for v in ram_avg],
            textposition="outside",
            marker_color=PALETTE["secondary"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="data/raw (.tex/.bib)",
            x=disk_members,
            y=raw_mb,
            text=[f"{v:,.0f}" for v in raw_mb],
            textposition="inside",
            marker_color=PALETTE["accent"],
        ),
        row=1, col=2,
    )
    fig.add_trace(
        go.Bar(
            name="data/metadata (.jsonl)",
            x=disk_members,
            y=meta_mb,
            text=[f"{v:,.0f}" for v in meta_mb],
            textposition="outside",
            marker_color=PALETTE["muted"],
        ),
        row=1, col=2,
    )
    fig.update_yaxes(title_text="RAM (MB)", range=[0, 440], row=1, col=1)
    fig.update_yaxes(title_text="Dung lượng đĩa (MiB)", range=[0, 4300], row=1, col=2)
    fig.update_layout(
        height=430,
        barmode="group",
        template="plotly_white",
        legend=dict(orientation="h", yanchor="bottom", y=1.08, x=0.02),
        margin=dict(t=75, b=55, l=55, r=30),
    )
    fig.show()
```

```{code-cell} ipython3
:tags: [remove-input]

# Biểu đồ 4 (tự động hiển thị nếu có m1_resource_log.jsonl của Thành viên 2 trong data/01_crawling/)
if res_log_path and res_log_path.exists() and HAS_PLOTLY:
    rows = []
    with res_log_path.open("r", encoding="utf-8") as fh:
        for idx, line in enumerate(fh):
            if idx % 20 == 0 and line.strip():
                rows.append(json.loads(line))
    log_df = pd.DataFrame(rows)
    log_df["rss_mb"] = log_df["process_tree_rss_bytes"] / (1024 * 1024)
    fig = go.Figure()
    for phase, grp in log_df.groupby("phase"):
        fig.add_trace(
            go.Scatter(
                x=grp["elapsed_seconds"] / 60.0,
                y=grp["rss_mb"],
                mode="lines",
                name=f"{phase} RSS (MB)",
            )
        )
    fig.update_layout(
        title="Diễn biến tiêu thụ RAM theo thời gian (Google Colab CPU-only, 5.000 bài)",
        xaxis_title="Thời gian chạy (phút)",
        yaxis_title="RSS cây tiến trình (MB)",
        template="plotly_white",
        height=380,
    )
    fig.show()
```

- **Tốc độ xử lý ổn định giữa 3 lần chạy**: Thời gian trung bình mỗi bài báo nằm gọn trong khoảng **3,93 – 4,16 giây/bài** (~**5,46 – 5,78 giờ** cho trọn bộ 5.000 bài trên Google Colab CPU-only), trong đó pha **Entry Discovery** trên 5.000 bài của Thành viên 2 chỉ tốn **60,17 giây** (`107` lời gọi batch API).
- **Dấu chân bộ nhớ cực gọn**: Nhờ ghi nối trực tiếp xuống đĩa theo kiểu streaming, `crawler.py` chỉ tiêu thụ trung bình **57,63 MB RAM** (đỉnh **64,18 MB** trên 18.668 mẫu đo). Pha `s2_references.py` đạt đỉnh **374,18 MB** (trung bình **134,96 MB**), vẫn thấp hơn rất nhiều so với giới hạn 12,7 GB RAM của Google Colab CPU-only.
- **Dung lượng đĩa an toàn tuyệt đối**: Dung lượng đỉnh trong toàn quá trình thu thập 5.000 bài chỉ là **3.712,78 MB (~3,63 GiB)** (`data/raw`: `3,55 GiB`, `data/metadata`: `82,29 MiB`) nhờ cơ chế xóa ảnh tức thì sau khi giải nén từng bài báo.

## 4. Khó khăn gặp phải & Bài học kỹ thuật

- **Giới hạn tần suất (HTTP 429) của Semantic Scholar API**: Như ghi nhận ở đợt chạy của Thành viên 1 (`500` bài bị HTTP 429 ở pass 1), việc chạy cơ chế retry nhiều lượt (multi-pass backoff) đã khôi phục thành công nâng tỉ lệ thành công lên **99,62% – 99,82%**.
- **Bài báo chỉ nộp PDF (không có mã nguồn LaTeX)**: Khoảng **6,96%** số phiên bản (`564 / 8.102`) không có mã nguồn TeX; hệ thống vẫn giữ bản ghi siêu dữ liệu và đánh dấu trạng thái rỗng theo đúng yêu cầu của đề bài để Milestone 2 xử lý nhất quán.
- **Sự khác biệt dung lượng theo chuyên ngành**: Phân khúc bài của Thành viên 3 có dung lượng trung bình sau bỏ ảnh cao hơn (`1,70 MB`/bài so với `0,73 MB`/bài của Thành viên 2) do mật độ tệp `.tex`/`.bbl` và bảng dữ liệu lớn hơn, nhưng vẫn giảm được từ **84,0% đến 96,7%** nhờ lọc bỏ ảnh nhị phân.