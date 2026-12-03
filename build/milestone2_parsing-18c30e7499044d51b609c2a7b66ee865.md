---
title: "Milestone 2: Phân tích cú pháp phân cấp LaTeX & Chuẩn hóa dữ liệu"
short_title: "Milestone 2: Parsing"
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

# Milestone 2: Phân tích cú pháp phân cấp LaTeX & Chuẩn hóa dữ liệu

Chương này trình bày thiết kế kiến trúc, chi tiết cài đặt, thống kê toàn tập dữ liệu và đánh giá hiệu năng cho pipeline **Milestone 2** (`src/m2_parsing/`). Xuất phát từ kho mã nguồn LaTeX đa phiên bản thu thập ở Milestone 1, pipeline xây dựng biểu diễn tài liệu dạng cây phân cấp đã khử trùng lặp (`elements` và `hierarchy`), đồng thời chuẩn hóa và hợp nhất danh mục tài liệu tham khảo xuyên phiên bản (`bibtex`).

Toàn bộ bảng số liệu và biểu đồ tương tác bên dưới được sinh tự động khi biên dịch Jupyter Book từ các tệp thống kê nhẹ (`parsing_stats.json`, `bibtex_stats.json`, `m2_per_paper_summary.csv`, `m2_sample_paper.json` và `m2_benchmark.json`).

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

# Tự động tìm thư mục dữ liệu thống kê M2 tương đối với trang Jupyter Book
CANDIDATE_DIRS = [
    Path("data/02_parsing"),
    Path("../data/02_parsing"),
    Path("docs/02_parsing/stats"),
    Path("../docs/02_parsing/stats"),
    Path("."),
]

def find_file(filename: str) -> Path | None:
    for d in CANDIDATE_DIRS:
        p = d / filename
        if p.exists():
            return p
    return None

parsing_path = find_file("parsing_stats.json")
bibtex_path = find_file("bibtex_stats.json")
per_paper_path = find_file("m2_per_paper_summary.csv")
sample_path = find_file("m2_sample_paper.json")
benchmark_path = find_file("m2_benchmark.json")
resource_log_path = find_file("m2_resource_log.jsonl")

assert parsing_path is not None, "Không tìm thấy parsing_stats.json trong các thư mục dữ liệu."
assert bibtex_path is not None, "Không tìm thấy bibtex_stats.json trong các thư mục dữ liệu."

with parsing_path.open("r", encoding="utf-8") as f:
    parsing_stats = json.load(f)

with bibtex_path.open("r", encoding="utf-8") as f:
    bibtex_stats = json.load(f)

per_paper_df = pd.read_csv(per_paper_path) if per_paper_path else None
sample_paper = json.loads(sample_path.read_text(encoding="utf-8")) if sample_path else None
m2_benchmark = json.loads(benchmark_path.read_text(encoding="utf-8")) if benchmark_path else None

PALETTE = {
    "primary": "#1F4E79",
    "secondary": "#2E8B57",
    "accent": "#D97706",
    "muted": "#64748B",
    "danger": "#DC2626",
    "light": "#CBD5E1",
}
```

## 1. Kiến trúc Pipeline & Phân tích cú pháp phân cấp

Pipeline Milestone 2 trong `src/m2_parsing/` được tách thành hai giai đoạn độc lập:

1. **Phân tích cấu trúc tài liệu phân cấp (`parse_corpus.py`, `hierarchy.py`, `latex_text.py`)**: Chuyển đổi từng phiên bản đã thu thập trong `data/raw/<arxiv_id>/<version>/` thành cây phân cấp gồm các nút cấu trúc và nút lá, xuất ra `elements.jsonl`, `hierarchy.jsonl` và `parsed_versions.jsonl`.
2. **Trích xuất & Khử trùng lặp BibTeX (`bib_extract.py`, `bib_dedup.py`, `build_bibtex.py`)**: Quét toàn bộ tệp `.bib`, `.bbl` và khối `thebibliography` nội tuyến trên mọi phiên bản, chuẩn hóa các trường siêu dữ liệu, hợp nhất các mục trùng lặp trong cùng phiên bản lẫn xuyên phiên bản, xuất ra `bibtex.jsonl`, `bibtex_entries.jsonl` và `bibtex_stats.json`.

### 1.1 Gom đa tệp (Multi-File Gathering) & Xác định tệp gốc

Các bài báo arXiv thực tế thường chia nội dung ra nhiều tệp `.tex` con. Với mỗi thư mục phiên bản, bộ phân tích thực hiện gom tệp xác định:

- **Nhận diện tệp `.tex` gốc**: Tìm điểm vào chứa lệnh `\documentclass` (ưu tiên tên tệp chuẩn như `main.tex` hoặc `paper.tex` nếu có nhiều ứng viên, đồng thời bỏ qua các dòng chú thích bắt đầu bằng `%` không được escape).
- **Mở rộng đệ quy các lệnh nhúng**: Truy vết đệ quy `\input{...}`, `\include{...}` và `\subfile{...}`, tự bổ sung đuôi `.tex` nếu thiếu và dùng tập `visited` để tránh vòng lặp vô hạn.
- **Loại bỏ chú thích LaTeX**: Xóa các đoạn chú thích (`% ...`) trước khi dựng cây cấu trúc nhưng vẫn giữ nguyên ký tự phần trăm thực (`\%`).

### 1.2 Xây dựng cây phân cấp tài liệu

Mỗi phiên bản sau khi gom nguồn được phân tích thành một cây có gốc và lưu chuẩn hóa qua hai bảng:

- **`elements`** (`element_id`, `arxiv_id`, `kind`, `content`): Lưu duy nhất một lần mỗi phần tử văn bản hoặc cấu trúc đã chuẩn hóa trong phạm vi một bài báo.
- **`hierarchy`** (`arxiv_id`, `version`, `element_id`, `parent_id`): Lưu các cạnh cha–con theo từng phiên bản, nối từ nút gốc `document` qua các nút `heading` (chương, mục, tiểu mục) và nút chứa (`paragraph`, `list`) đến các nút lá (`sentence`, `formula`, `figure`, `list_item`).

Trên 7.510 cây phiên bản đo được, độ sâu cây phân cấp đạt trung bình **6,22 tầng** (trung vị **6,0**, phân vị thứ 95 là **9,0**, tối đa **14**), phản ánh cấu trúc phân mục lồng nhau, danh sách liệt kê và tách câu chi tiết.

## 2. Chuẩn hóa văn bản & Chiến lược khử trùng lặp 2 mức

### 2.1 Làm sạch văn bản & Chuẩn hóa công thức toán

Trước khi băm (hash) và lưu phần tử, `latex_text.py` chuẩn hóa nội dung LaTeX thô:

- **Bảo toàn công thức toán học**: Tách các phương trình hiển thị (`equation`, `align`, `gather`, `\[ ... \]`, `$$ ... $$`) thành phần tử `formula` riêng biệt và chuẩn hóa khoảng trắng/ký hiệu phân cách để các công thức giống nhau giữa các phiên bản có cùng biểu diễn chuẩn.
- **Lược bỏ macro trình bày**: Loại bỏ các lệnh định dạng không mang ngữ nghĩa (như `\vspace`, `\hspace`, `\label`, đổi cỡ chữ) trong khi giữ nguyên văn bản thuần, toán nội tuyến và khóa trích dẫn `\cite{...}`.
- **Tách câu an toàn**: Tách đoạn văn thành các nút lá `sentence`, đồng thời tránh tách nhầm tại từ viết tắt, số thập phân và biên công thức toán.

### 2.2 Khử trùng lặp ở 2 mức

Do bài báo trên arXiv thường trải qua nhiều lần chỉnh sửa (`v1`, `v2`, ..., `v10`), việc lưu độc lập từng phiên bản gây dư thừa lớn. Pipeline khử trùng lặp ở hai mức:

1. **Khử trùng lặp toàn văn xuyên phiên bản (`elements` + `hierarchy`)**: Các phần tử sau chuẩn hóa giống hệt nhau giữa nhiều phiên bản của cùng một bài báo dùng chung một `element_id` trong `elements.jsonl`, còn `hierarchy.jsonl` ghi nhận phiên bản nào tham chiếu `element_id` đó dưới nút cha `parent_id` nào.
2. **Khử trùng lặp tài liệu tham khảo & Thống nhất khóa trích dẫn (`bibtex`)**: Trong từng bài báo, `bib_dedup.py` chuẩn hóa tiêu đề, họ tác giả, năm và DOI để hợp nhất các mục trùng lặp cả *trong cùng một phiên bản* (**3.571** mục trùng) lẫn *xuyên phiên bản* (**142.061** mục trùng). Khi các khóa `\cite` khác nhau trỏ tới cùng một tài liệu, hệ thống chọn một `citation_key` chuẩn và ghi lại bảng ánh xạ đổi tên (**5.868** khóa được đổi tên; **289** khóa mơ hồ được gắn cờ).

## 3. Thống kê tập dữ liệu & Hiệu quả khử trùng lặp

### 3.1 Tổng hợp tỷ lệ thành công, độ phủ phiên bản & khử trùng lặp

Bảng dưới đây tổng hợp tự động toàn bộ chỉ số bắt buộc trên 5.000 bài báo (8.086 phiên bản đã crawl từ Milestone 1).

```{code-cell} ipython3
:tags: [remove-input]

cs = parsing_stats["corpus_summary"]
vc = parsing_stats["version_coverage"]
ed = parsing_stats["elements_deduplication"]
ht = parsing_stats["hierarchy_tree"]
st = parsing_stats["storage"]

summary_rows = [
    ("Tổng số bài báo đầu vào (Milestone 1)", f"{cs['total_publications']:,}"),
    ("Số bài báo phân tích thành công", f"{cs['publications_parsed_successfully']:,} ({cs['publication_success_rate_pct']:.2f}%)"),
    ("Tổng số phiên bản kỳ vọng", f"{cs['total_expected_versions']:,}"),
    ("Số phiên bản phân tích thành công", f"{cs['total_parsed_versions']:,} ({cs['version_success_rate_pct']:.2f}%)"),
    ("Độ phủ phiên bản trung bình / trung vị mỗi bài", f"{vc['mean_coverage_pct']:.2f}% / {vc['median_coverage_pct']:.1f}%"),
    ("Số bài đạt độ phủ 100% phiên bản", f"{vc['publications_full_coverage_100pct']:,} ({vc['publications_full_coverage_100pct'] / cs['total_publications'] * 100:.2f}%)"),
    ("Số phần tử trước khử trùng lặp (nút hierarchy)", f"{ed['elements_before_dedup_hierarchy_nodes']:,}"),
    ("Số phần tử sau khử trùng lặp (elements duy nhất)", f"{ed['elements_after_dedup_unique']:,}"),
    ("Mức giảm toàn văn nhờ khử trùng lặp", f"Loại bỏ {ed['duplicates_removed']:,} ({ed['dedup_reduction_pct']:.2f}%)"),
    ("Số mục BibTeX trước khử trùng lặp", f"{bibtex_stats['entries_before']:,}"),
    ("Số mục BibTeX sau khử trùng lặp", f"{bibtex_stats['entries_after']:,}"),
    ("Mức giảm BibTeX nhờ khử trùng lặp", f"Loại bỏ {bibtex_stats['entries_before'] - bibtex_stats['entries_after']:,} ({bibtex_stats['reduction_pct']:.2f}%)"),
    ("Số lỗi trích xuất reference / lỗi parse BibTeX", f"{cs['total_reference_extraction_errors']} / {bibtex_stats['parse_errors']}"),
    ("Độ sâu cây phân cấp (TB / Trung vị / Tối đa)", f"{ht['mean_depth']:.2f} / {ht['median_depth']:.1f} / {ht['max_depth']}"),
    ("Tổng dung lượng đầu ra M2 (JSONL + Stats)", f"{st['total_mb']:,.2f} MB ({st['total_bytes'] / (1024**3):.2f} GB)"),
]

summary_df = pd.DataFrame(summary_rows, columns=["Chỉ số", "Giá trị"])
summary_df.style.hide(axis="index").set_properties(**{"text-align": "left"})
```

Trong tổng số 5.000 bài báo, có **4.609 bài (92,18%)** được phân tích thành công, bao phủ **7.512 / 8.086 phiên bản (92,90%)**. Trong **574 phiên bản trống (`empty`)**, phần lớn là **564 phiên bản thuộc trạng thái `source_unavailable`** (bài nộp chỉ có PDF, không có mã nguồn LaTeX) và **10 phiên bản** trích xuất được danh mục tham khảo (`complete`: 7.522) dù thân văn bản trống. Trên toàn bộ 69.685 tệp tham khảo đã quét, bộ trích xuất ghi nhận **0 lỗi phân tích cú pháp**.

### 3.2 Độ phủ phiên bản theo từng bài báo

```{code-cell} ipython3
:tags: [remove-input]

vc = parsing_stats["version_coverage"]
ver_dist = vc["publications_by_version_count"]
ver_y = list(ver_dist.values())

cov_labels = ["Độ phủ 100%", "Độ phủ một phần", "Độ phủ 0% (Không có nguồn)"]
cov_values = [
    vc["publications_full_coverage_100pct"],
    vc["publications_partial_coverage"],
    vc["publications_zero_coverage"],
]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Phân loại độ phủ phiên bản theo bài báo",
            "Phân bố số lượng phiên bản mỗi bài báo",
        ),
        specs=[[{"type": "bar"}, {"type": "bar"}]],
    )
    fig.add_trace(
        go.Bar(
            x=cov_labels,
            y=cov_values,
            text=[f"{v:,}<br>({v/5000*100:.1f}%)" for v in cov_values],
            textposition="outside",
            marker_color=[PALETTE["secondary"], PALETTE["accent"], PALETTE["danger"]],
            name="Độ phủ",
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            x=list(ver_dist.keys()),
            y=ver_y,
            text=[f"{v:,}" for v in ver_y],
            textposition="outside",
            marker_color=PALETTE["primary"],
            name="Số phiên bản",
        ),
        row=1, col=2,
    )
    fig.update_xaxes(title_text="Nhóm độ phủ", row=1, col=1)
    fig.update_yaxes(title_text="Số lượng bài báo", range=[0, 5200], row=1, col=1)
    fig.update_xaxes(title_text="Số phiên bản của bài báo", row=1, col=2)
    fig.update_yaxes(title_text="Số lượng bài báo", range=[0, 3400], row=1, col=2)
    fig.update_layout(
        height=420,
        showlegend=False,
        template="plotly_white",
        margin=dict(t=60, b=50, l=50, r=30),
    )
    fig.show()
else:
    fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))
    axes[0].bar(cov_labels, cov_values, color=[PALETTE["secondary"], PALETTE["accent"], PALETTE["danger"]])
    axes[0].set_title("Phân loại độ phủ phiên bản theo bài báo")
    axes[0].set_ylabel("Số lượng bài báo")
    axes[1].bar(list(ver_dist.keys()), ver_y, color=PALETTE["primary"])
    axes[1].set_title("Phân bố số lượng phiên bản mỗi bài báo")
    axes[1].set_xlabel("Số phiên bản")
    plt.tight_layout()
    plt.show()
```

### 3.3 Hiệu quả khử trùng lặp toàn văn & BibTeX

So sánh số lượng trước và sau khử trùng lặp cho thấy mức độ tiết kiệm lưu trữ rõ rệt khi hợp nhất đa phiên bản:

- **Phần tử toàn văn (`elements`)**: Giảm từ **3.781.237** nút phân cấp theo phiên bản xuống còn **2.566.636** phần tử duy nhất (**giảm 32,12%**, loại bỏ 1.214.601 nút lặp).
- **Mục tài liệu tham khảo (`bibtex`)**: Giảm từ **379.912** mục thô xuống còn **234.280** mục chuẩn hóa (**giảm 38,33%**, gồm 142.061 trùng lặp xuyên phiên bản và 3.571 trùng lặp trong cùng phiên bản).

```{code-cell} ipython3
:tags: [remove-input]

ed = parsing_stats["elements_deduplication"]
kinds = ed["elements_by_kind"]
kind_df = pd.DataFrame(
    [
        {
            "Loại phần tử": k,
            "Số lượng duy nhất": v,
            "Tỷ trọng (%)": round(v / ed["elements_after_dedup_unique"] * 100, 2),
        }
        for k, v in kinds.items()
    ]
)

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Trước vs. Sau khử trùng lặp (Thang log)",
            "Phân bố phần tử duy nhất theo loại cấu trúc",
        ),
    )
    fig.add_trace(
        go.Bar(
            name="Trước khử trùng lặp",
            x=["Phần tử toàn văn", "Mục BibTeX"],
            y=[ed["elements_before_dedup_hierarchy_nodes"], bibtex_stats["entries_before"]],
            text=[f"{ed['elements_before_dedup_hierarchy_nodes']:,}", f"{bibtex_stats['entries_before']:,}"],
            textposition="outside",
            marker_color=PALETTE["muted"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="Sau khử trùng lặp",
            x=["Phần tử toàn văn", "Mục BibTeX"],
            y=[ed["elements_after_dedup_unique"], bibtex_stats["entries_after"]],
            text=[
                f"{ed['elements_after_dedup_unique']:,}<br>(-{ed['dedup_reduction_pct']:.1f}%)",
                f"{bibtex_stats['entries_after']:,}<br>(-{bibtex_stats['reduction_pct']:.1f}%)",
            ],
            textposition="outside",
            marker_color=PALETTE["primary"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            x=kind_df["Số lượng duy nhất"][::-1],
            y=kind_df["Loại phần tử"][::-1],
            orientation="h",
            text=[f"{c:,} ({s:.1f}%)" for c, s in zip(kind_df["Số lượng duy nhất"][::-1], kind_df["Tỷ trọng (%)"][::-1])],
            textposition="outside",
            marker_color=PALETTE["secondary"],
            showlegend=False,
        ),
        row=1, col=2,
    )
    fig.update_yaxes(type="log", title_text="Số lượng (thang log)", row=1, col=1)
    fig.update_xaxes(title_text="Số phần tử duy nhất", range=[0, 2200000], row=1, col=2)
    fig.update_layout(
        height=450,
        barmode="group",
        template="plotly_white",
        legend=dict(orientation="h", yanchor="bottom", y=1.08, x=0.02),
        margin=dict(t=70, b=50, l=60, r=60),
    )
    fig.show()
else:
    display(kind_df)
```

### 3.4 Chất lượng trường dữ liệu BibTeX, loại mục & định dạng nguồn

Vì Milestone 3 dựa trực tiếp vào các trường BibTeX chuẩn hóa (`title`, `authors`, `year`, `doi`, `journal`, `url`) để ghép nối tài liệu tham khảo, độ đầy đủ của từng trường là chỉ báo chất lượng then chốt.

```{code-cell} ipython3
:tags: [remove-input]

cov = bibtex_stats["column_coverage_pct"]
types_top = list(bibtex_stats["entry_types"].items())[:7]
styles = bibtex_stats["bibliography_styles"]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=3,
        subplot_titles=(
            "Độ phủ từng trường BibTeX (%)",
            "Top 7 loại mục BibTeX",
            "Phân bố định dạng nguồn tham khảo",
        ),
    )
    fig.add_trace(
        go.Bar(
            x=list(cov.keys()),
            y=list(cov.values()),
            text=[f"{v:.1f}%" for v in cov.values()],
            textposition="outside",
            marker_color=PALETTE["primary"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            x=[k for k, _ in types_top],
            y=[v for _, v in types_top],
            text=[f"{v:,}" for _, v in types_top],
            textposition="outside",
            marker_color=PALETTE["secondary"],
        ),
        row=1, col=2,
    )
    fig.add_trace(
        go.Bar(
            x=list(styles.keys()),
            y=list(styles.values()),
            text=[f"{v:,}" for v in styles.values()],
            textposition="outside",
            marker_color=PALETTE["accent"],
        ),
        row=1, col=3,
    )
    fig.update_yaxes(range=[0, 112], title_text="Độ phủ (%)", row=1, col=1)
    fig.update_yaxes(title_text="Số mục", row=1, col=2)
    fig.update_yaxes(title_text="Số mục thô", row=1, col=3)
    fig.update_layout(
        height=400,
        showlegend=False,
        template="plotly_white",
        margin=dict(t=60, b=70, l=50, r=30),
    )
    fig.show()
else:
    display(pd.DataFrame(list(cov.items()), columns=["Trường", "Độ phủ (%)"]))
```

Độ phủ rất cao ở `year` (**98,83%**) và `authors` (**96,98%**) tạo nền tảng mạnh cho bước ghép nối ở Milestone 3, trong khi `doi` (**28,00%**) và `url` (**34,34%**) thưa hơn do tỷ trọng lớn các mục `\bibitem` tự do (`generic`: 275.474 mục thô so với `bibtex`/`biblatex` gốc chỉ 19.155 mục).

### 3.5 Minh họa đầu ra một bài báo đa phiên bản

Khi tệp `m2_sample_paper.json` có mặt trong thư mục dữ liệu, đoạn mã dưới đây hiển thị trực tiếp mẫu trích xuất từ một bài báo đa phiên bản trong tập dữ liệu.

```{code-cell} ipython3
:tags: [remove-input]

if sample_paper:
    s = sample_paper["summary"]
    print(
        f"Bài báo mẫu: {sample_paper['arxiv_id']} | "
        f"Phiên bản: {s.get('parsed_versions')}/{s.get('total_versions')} | "
        f"Nút hierarchy: {s.get('hierarchy_nodes_total')} -> Elements duy nhất: {s.get('unique_elements')} "
        f"(-{s.get('dedup_reduction_pct')}%) | Độ sâu tối đa: {s.get('max_tree_depth')} | "
        f"Mục BibTeX: {s.get('bibtex_entries')}"
    )
    elem_preview = pd.DataFrame(sample_paper.get("elements_sample", [])[:8])
    if not elem_preview.empty:
        if "content" in elem_preview.columns:
            elem_preview["content"] = elem_preview["content"].astype(str).str.slice(0, 110)
        display(elem_preview)
else:
    print("Ghi chú: Đặt tệp `m2_sample_paper.json` vào `data/02_parsing/` để hiển thị bảng mẫu bài báo đa phiên bản.")
```

## 4. Đánh giá hiệu năng & Tài nguyên của Parser

Theo quy chuẩn đo lường của đồ án, thời gian chạy và mức tiêu thụ bộ nhớ được đánh giá trên **Google Colab (chế độ CPU-only)** cho cả hai giai đoạn (`parse_corpus.py` và `build_bibtex.py`), ghi nhận thời gian đầu–cuối (end-to-end wall time), thời gian trung bình mỗi bài báo, lượng RAM tối đa (Peak RSS) và dung lượng lưu trữ đầu ra cuối cùng.

```{code-cell} ipython3
:tags: [remove-input]

# Bảng dung lượng lưu trữ đầu ra (từ parsing_stats.json)
storage_files = parsing_stats["storage"]["files_bytes"]
storage_rows = [
    {
        "Tệp đầu ra": fname,
        "Kích thước (Bytes)": f"{sz:,}",
        "Kích thước (MB)": round(sz / (1024 * 1024), 2),
    }
    for fname, sz in storage_files.items()
]
storage_rows.append(
    {
        "Tệp đầu ra": "Tổng đầu ra Milestone 2",
        "Kích thước (Bytes)": f"{parsing_stats['storage']['total_bytes']:,}",
        "Kích thước (MB)": parsing_stats["storage"]["total_mb"],
    }
)
storage_df = pd.DataFrame(storage_rows)
display(storage_df.style.hide(axis="index"))
```

```{code-cell} ipython3
:tags: [remove-input]

if m2_benchmark:
    env = m2_benchmark["environment"]
    e2e = m2_benchmark["end_to_end"]
    print(
        f"Môi trường benchmark: {'Google Colab' if env.get('is_colab') else 'Local'} | "
        f"CPU: {env.get('cpu_model')} ({env.get('cpu_count')} vCPU) | "
        f"RAM: {env.get('total_ram_gb')} GB | Python {env.get('python_version')}"
    )
    stage_rows = [
        {
            "Giai đoạn": st["phase"],
            "Thời gian chạy (giây)": st["wall_seconds"],
            "Trung bình / bài (giây)": round(st["wall_seconds"] / max(e2e["num_publications"], 1), 4),
            "Peak RAM (MB)": st["peak_rss_mb"],
            "RAM trung bình (MB)": st["avg_rss_mb"],
            "Mã thoát": st["exit_code"],
        }
        for st in m2_benchmark["stages"]
    ]
    stage_rows.append(
        {
            "Giai đoạn": "Tổng cộng End-to-End",
            "Thời gian chạy (giây)": e2e["total_wall_seconds"],
            "Trung bình / bài (giây)": e2e["seconds_per_publication"],
            "Peak RAM (MB)": e2e["overall_peak_rss_mb"],
            "RAM trung bình (MB)": "-",
            "Mã thoát": 0,
        }
    )
    display(pd.DataFrame(stage_rows).style.hide(axis="index"))

    if resource_log_path and resource_log_path.exists() and HAS_PLOTLY:
        logs = [json.loads(line) for line in resource_log_path.read_text(encoding="utf-8").splitlines() if line.strip()]
        log_df = pd.DataFrame(logs)
        log_df["rss_mb"] = log_df["process_tree_rss_bytes"] / (1024 * 1024)
        fig = go.Figure()
        for phase, grp in log_df.groupby("phase"):
            fig.add_trace(
                go.Scatter(
                    x=grp["elapsed_seconds"],
                    y=grp["rss_mb"],
                    mode="lines",
                    name=f"{phase} RSS (MB)",
                )
            )
        fig.update_layout(
            title="Diễn biến tiêu thụ RAM theo thời gian (Google Colab CPU-only)",
            xaxis_title="Thời gian trôi qua trong giai đoạn (giây)",
            yaxis_title="RSS cây tiến trình (MB)",
            template="plotly_white",
            height=380,
        )
        fig.show()
else:
    bib_perf = bibtex_stats["performance"]
    fallback_df = pd.DataFrame(
        [
            {
                "Giai đoạn": "parse_corpus.py",
                "Môi trường đo": "Đang chờ chạy Google Colab CPU-only",
                "Thời gian chạy (giây)": "Chờ m2_benchmark.json",
                "Trung bình / bài (giây)": "Chờ cập nhật",
                "Peak RAM (MB)": "Chờ cập nhật",
            },
            {
                "Giai đoạn": "build_bibtex.py",
                "Môi trường đo": "Đo trên máy local (từ bibtex_stats.json)",
                "Thời gian chạy (giây)": bib_perf["wall_seconds"],
                "Trung bình / bài (giây)": bib_perf["seconds_per_publication"],
                "Peak RAM (MB)": bib_perf["max_rss_mb"],
            },
        ]
    )
    display(fallback_df.style.hide(axis="index"))
```

## 5. Thách thức kỹ thuật & Bài học rút ra

- **Dấu toán học `$` không đóng & Regex Backtracking**: Quá trình tối ưu trên 5.000 bài báo ban đầu gặp hiện tượng treo hơn 2 giờ do catastrophic backtracking của biểu thức chính quy khi gặp dấu `$` lỗi/chưa đóng trong `clean_latex()` và tách câu. Chuyển sang quét tuyến tính và loại bỏ vòng lặp cắt chuỗi $O(N^2)$ giúp toàn bộ pipeline chạy ổn định ở quy mô lớn.
- **Đa dạng định dạng thư mục tham khảo**: Hơn 72% mục tham khảo thô (`275.474` / `379.912`) đến từ `\bibitem` viết tự do thay vì tệp `.bib` chuẩn, đòi hỏi hỗ trợ đồng thời 5 kiểu cú pháp (`generic`, `bibinfo`, `bibtex`, `biblatex`, `structured`) cùng cơ chế khử trùng lặp và đổi tên khóa (`5.868` khóa).
- **Bài báo không có mã nguồn LaTeX**: Toàn bộ **391** bài báo có độ phủ 0% đều bắt nguồn từ việc bài gốc trên arXiv chỉ nộp PDF (`564` phiên bản gắn nhãn `source_unavailable`), không xuất phát từ lỗi crash của parser.