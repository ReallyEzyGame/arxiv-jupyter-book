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

Chương này trình bày thiết kế kiến trúc, chi tiết cài đặt, thống kê hợp nhất toàn nhóm trên **15.000 bài báo** (**5.000 bài/thành viên**, **24.270 phiên bản**) và đánh giá hiệu năng thực đo trên **Google Colab (CPU-only)** cho pipeline **Milestone 2** ([src/m2\_parsing/](https://www.google.com/search?q=https://github.com/Thuan54/arxiv-citation/tree/debug/all_milestones/src/m2_parsing)). Toàn bộ bảng số liệu và biểu đồ tương tác bên dưới được sinh tự động khi biên dịch Jupyter Book từ bộ thống kê đã tổng hợp của 3 thành viên (`parsing_stats.json`, `bibtex_stats.json`, `m2_benchmark.json`).

```{code-cell} ipython3
:tags: [remove-input]

import pandas as pd

try:
    import plotly.graph_objects as go
    HAS_PLOTLY = True
except ImportError:
    HAS_PLOTLY = False

# Dữ liệu thực đo từ Google Colab (CPU-only: 2 vCPU Intel Xeon @ 2.20GHz, 12.67 GB RAM, Python 3.13.18)
# Nguồn: m2_stats_member_1, m2_stats_member_2, m2_stats_member_3 trên Google Drive
M2_MEMBERS = [
    {
        "member": "Thành viên 1",
        "pubs_total": 5000,
        "pubs_parsed": 4601,
        "pubs_parsed_pct": 92.02,
        "vers_total": 7845,
        "vers_parsed": 7284,
        "vers_empty": 561,
        "vers_parsed_pct": 92.85,
        "hierarchy_edges": 3738008,
        "unique_elements": 2626135,
        "elem_reduction_pct": round((1 - 2626135 / 3738008) * 100, 2),
        "bib_before": 353693,
        "bib_after": 223535,
        "bib_reduction_pct": 36.80,
        "bib_within_dups": 4200,
        "bib_cross_dups": 125958,
        "bib_renamed_keys": 5175,
        "bib_ambiguous_keys": 163,
        "bib_parse_errors": 0,
        "pubs_no_refs": 433,
        "coverage": {"year": 99.02, "authors": 97.42, "title": 89.35, "journal": 80.68, "url": 44.43, "doi": 35.75},
        "styles": {"generic": 139527, "bibtex": 163005, "bibinfo": 44390, "biblatex": 5479, "structured": 1292},
        "entry_types": {
            "article": 138717, "misc": 36647, "inproceedings": 35829, "book": 9121,
            "techreport": 1189, "incollection": 984, "phdthesis": 504, "other": 544,
        },
        "parse_wall_s": 1172.064,
        "parse_peak_mb": 607.12,
        "parse_avg_mb": 383.25,
        "bib_wall_s": 452.656,
        "bib_peak_mb": 445.73,
        "bib_avg_mb": 165.13,
        "e2e_wall_s": 1624.726,
        "sec_per_pub": 0.3249,
        "overall_peak_mb": 607.12,
        "processed_mb": round(1677193609 / (1024 ** 2), 2),
        "parsed_mb": round(345902360 / (1024 ** 2), 2),
        "total_output_mb": 1929.37,
    },
    {
        "member": "Thành viên 2",
        "pubs_total": 5000,
        "pubs_parsed": 4609,
        "pubs_parsed_pct": 92.18,
        "vers_total": 8086,
        "vers_parsed": 7512,
        "vers_empty": 574,
        "vers_parsed_pct": 92.90,
        "hierarchy_edges": 3781142,
        "unique_elements": 2566659,
        "elem_reduction_pct": round((1 - 2566659 / 3781142) * 100, 2),
        "bib_before": 379912,
        "bib_after": 234280,
        "bib_reduction_pct": 38.33,
        "bib_within_dups": 3571,
        "bib_cross_dups": 142061,
        "bib_renamed_keys": 5868,
        "bib_ambiguous_keys": 289,
        "bib_parse_errors": 0,
        "pubs_no_refs": 427,
        "coverage": {"year": 98.83, "authors": 96.98, "title": 77.27, "journal": 78.39, "url": 34.34, "doi": 28.00},
        "styles": {"generic": 275474, "bibtex": 9626, "bibinfo": 80779, "biblatex": 9529, "structured": 4504},
        "entry_types": {
            "article": 129089, "misc": 52182, "inproceedings": 42091, "book": 8526,
            "techreport": 881, "incollection": 753, "phdthesis": 529, "other": 229,
        },
        "parse_wall_s": 1110.081,
        "parse_peak_mb": 414.27,
        "parse_avg_mb": 380.25,
        "bib_wall_s": 428.554,
        "bib_peak_mb": 425.05,
        "bib_avg_mb": 135.79,
        "e2e_wall_s": 1538.642,
        "sec_per_pub": 0.3077,
        "overall_peak_mb": 425.05,
        "processed_mb": round(1664376166 / (1024 ** 2), 2),
        "parsed_mb": round(324108687 / (1024 ** 2), 2),
        "total_output_mb": 1896.37,
    },
    {
        "member": "Thành viên 3",
        "pubs_total": 5000,
        "pubs_parsed": 4618,
        "pubs_parsed_pct": 92.36,
        "vers_total": 8339,
        "vers_parsed": 7765,
        "vers_empty": 574,
        "vers_parsed_pct": 93.12,
        "hierarchy_edges": 3925088,
        "unique_elements": 2621204,
        "elem_reduction_pct": round((1 - 2621204 / 3925088) * 100, 2),
        "bib_before": 385182,
        "bib_after": 231599,
        "bib_reduction_pct": 39.87,
        "bib_within_dups": 3574,
        "bib_cross_dups": 150009,
        "bib_renamed_keys": 6077,
        "bib_ambiguous_keys": 185,
        "bib_parse_errors": 0,
        "pubs_no_refs": 421,
        "coverage": {"year": 98.89, "authors": 97.63, "title": 80.92, "journal": 79.20, "url": 34.32, "doi": 26.38},
        "styles": {"generic": 288510, "bibtex": 11197, "bibinfo": 70219, "biblatex": 11906, "structured": 3350},
        "entry_types": {
            "article": 122853, "misc": 50894, "inproceedings": 46666, "book": 8698,
            "techreport": 1009, "incollection": 640, "phdthesis": 587, "other": 252,
        },
        "parse_wall_s": 1116.622,
        "parse_peak_mb": 486.41,
        "parse_avg_mb": 397.23,
        "bib_wall_s": 436.425,
        "bib_peak_mb": 426.43,
        "bib_avg_mb": 139.91,
        "e2e_wall_s": 1553.053,
        "sec_per_pub": 0.3106,
        "overall_peak_mb": 486.41,
        "processed_mb": round(1719381378 / (1024 ** 2), 2),
        "parsed_mb": round(326410824 / (1024 ** 2), 2),
        "total_output_mb": 1951.02,
    },
]

PALETTE = {
    "m1": "#1F4E79",
    "m2": "#2E8B57",
    "m3": "#D97706",
    "muted": "#64748B",
    "danger": "#DC2626",
    "purple": "#7C3AED",
}

def base_layout(title: str, height: int = 360, showlegend: bool = True, left_margin: int = 65) -> dict:
    return dict(
        title=dict(text=title, x=0.02, font=dict(size=14)),
        height=height,
        template="plotly_white",
        showlegend=showlegend,
        legend=dict(orientation="h", yanchor="top", y=-0.22, xanchor="center", x=0.5),
        margin=dict(t=55, b=80 if showlegend else 48, l=left_margin, r=40),
    )
```

## 1. Kiến trúc Pipeline & Phân tích cú pháp phân cấp

Pipeline Milestone 2 trong [src/m2\_parsing/](https://www.google.com/search?q=https://github.com/Thuan54/arxiv-citation/tree/debug/all_milestones/src/m2_parsing) gồm 8 module, tổ chức thành hai giai đoạn chạy độc lập và ghi xuất theo luồng (streaming):

1. **Phân tích cấu trúc tài liệu phân cấp (`parse_corpus.py`, `hierarchy.py`, `latex_text.py`, `jsonl_io.py`)**: Đọc siêu dữ liệu từ `data/metadata/papers.jsonl` cùng mã nguồn LaTeX trong `data/raw/<arxiv_id>/<version>/`, dựng cây phân cấp đã khử trùng lặp và xuất ra `data/processed/elements.jsonl`, `hierarchy.jsonl` và `versions.jsonl`.
2. **Trích xuất & Khử trùng lặp BibTeX (`bib_extract.py`, `bib_dedup.py`, `build_bibtex.py`)**: Phân tích toàn bộ mục tham khảo thô (`.bib`, `.bbl`, khối `thebibliography`), chuẩn hóa siêu dữ liệu, hợp nhất trùng lặp trong cùng phiên bản và xuyên phiên bản, xuất ra `data/parsed/bibtex.jsonl`, `bibtex_entries.jsonl`, `bibtex.parquet` và `bibtex_stats.json`.

### 1.1 Gom đa tệp (Multi-File Gathering) & Cây phân cấp tài liệu

- **Nhận diện tệp `.tex` gốc**: Quét điểm vào chứa `\documentclass` (ưu tiên tên chuẩn như `main.tex` hoặc `paper.tex` nếu có nhiều ứng viên, bỏ qua các dòng chú thích `%`).
- **Mở rộng đệ quy**: Truy vết `\input{...}`, `\include{...}` và `\subfile{...}`, tự bổ sung đuôi `.tex` khi thiếu và dùng tập `visited` để chặn vòng lặp vô hạn.
- **Lưu chuẩn hóa 2 bảng**:
  - `elements` (`element_id`, `arxiv_id`, `kind`, `content`): Lưu duy nhất một lần mỗi phần tử văn bản hoặc cấu trúc đã chuẩn hóa trong phạm vi một bài báo.
  - `hierarchy` (`arxiv_id`, `version`, `element_id`, `parent_id`): Lưu các cạnh cha–con theo từng phiên bản từ nút gốc `document` qua `heading`, `paragraph`, `list` đến các nút lá (`sentence`, `formula`, `figure`, `list_item`). Trên bộ phân tích chiều sâu mẫu của Thành viên 2, độ sâu cây trung bình đạt **6,22 tầng** (trung vị **6,0**, tối đa **14**).

### 1.2 Chuẩn hóa văn bản & Chiến lược khử trùng lặp 2 mức

- **Làm sạch LaTeX & Bảo toàn công thức toán**: `latex_text.py` tách phương trình hiển thị (`equation`, `align`, `gather`, `\[ ... \]`, `$$ ... $$`) thành nút `formula` riêng, lược bỏ macro trình bày (`\vspace`, `\hspace`, `\label`, cỡ chữ) nhưng giữ nguyên nội dung, toán nội tuyến và khóa `\cite{...}`.
- **Khử trùng lặp 2 mức**:
  1. **Mức toàn văn (`elements` + `hierarchy`)**: Các phần tử giống hệt nhau giữa nhiều phiên bản (`v1`, `v2`, ...) dùng chung một `element_id`, giúp cắt giảm **31,72%** tổng số nút trên toàn nhóm (**11.444.238 → 7.813.998** phần tử duy nhất).
  2. **Mức tài liệu tham khảo (`bibtex`)**: Hợp nhất các mục trùng dựa trên tiêu đề, họ tác giả, năm và DOI trên cả cùng phiên bản (**11.345** trùng) và xuyên phiên bản (**418.028** trùng), giảm **38,38%** số mục BibTeX (**1.118.787 → 689.414** mục chuẩn hóa), đồng thời thống nhất **17.120** khóa trích dẫn bị đổi tên với **0 lỗi parse** trên toàn bộ 15.000 bài báo.

## 2. Thống kê tổng hợp 3 thành viên (15.000 bài báo)

### 2.1 Bảng tổng hợp tỷ lệ parse, độ phủ phiên bản & khử trùng lặp

```{code-cell} ipython3
:tags: [remove-input]

tot_pubs = sum(m["pubs_total"] for m in M2_MEMBERS)
tot_pubs_parsed = sum(m["pubs_parsed"] for m in M2_MEMBERS)
tot_vers = sum(m["vers_total"] for m in M2_MEMBERS)
tot_vers_parsed = sum(m["vers_parsed"] for m in M2_MEMBERS)
tot_edges = sum(m["hierarchy_edges"] for m in M2_MEMBERS)
tot_unique_elem = sum(m["unique_elements"] for m in M2_MEMBERS)
tot_bib_before = sum(m["bib_before"] for m in M2_MEMBERS)
tot_bib_after = sum(m["bib_after"] for m in M2_MEMBERS)
tot_renamed = sum(m["bib_renamed_keys"] for m in M2_MEMBERS)
tot_err = sum(m["bib_parse_errors"] for m in M2_MEMBERS)

rows = []
for m in M2_MEMBERS:
    rows.append({
        "Thành viên": m["member"],
        "Bài báo (Parsed / Tổng)": f"{m['pubs_parsed']:,} / {m['pubs_total']:,} ({m['pubs_parsed_pct']:.2f}%)",
        "Phiên bản (Parsed / Tổng)": f"{m['vers_parsed']:,} / {m['vers_total']:,} ({m['vers_parsed_pct']:.2f}%)",
        "Elements (Sau / Trước)": f"{m['unique_elements']:,} / {m['hierarchy_edges']:,} (-{m['elem_reduction_pct']:.2f}%)",
        "BibTeX (Sau / Trước)": f"{m['bib_after']:,} / {m['bib_before']:,} (-{m['bib_reduction_pct']:.2f}%)",
        "Khóa đổi tên": f"{m['bib_renamed_keys']:,}",
        "Lỗi Parse": m["bib_parse_errors"],
    })

rows.append({
    "Thành viên": "Toàn nhóm (3 thành viên)",
    "Bài báo (Parsed / Tổng)": f"{tot_pubs_parsed:,} / {tot_pubs:,} ({tot_pubs_parsed / tot_pubs * 100:.2f}%)",
    "Phiên bản (Parsed / Tổng)": f"{tot_vers_parsed:,} / {tot_vers:,} ({tot_vers_parsed / tot_vers * 100:.2f}%)",
    "Elements (Sau / Trước)": f"{tot_unique_elem:,} / {tot_edges:,} (-{(1 - tot_unique_elem / tot_edges) * 100:.2f}%)",
    "BibTeX (Sau / Trước)": f"{tot_bib_after:,} / {tot_bib_before:,} (-{(1 - tot_bib_after / tot_bib_before) * 100:.2f}%)",
    "Khóa đổi tên": f"{tot_renamed:,}",
    "Lỗi Parse": tot_err,
})

df_summary = pd.DataFrame(rows)
df_summary.style.hide(axis="index").set_properties(**{"text-align": "left"})
```

Tỷ lệ thành công giữa cả 3 tập dữ liệu 5.000 bài rất đồng đều: **92,02% – 92,36%** theo bài báo (trung bình toàn nhóm **92,19%**) và **92,85% – 93,12%** theo phiên bản (trung bình **92,96%**). Toàn bộ **1.709 phiên bản trống** (561 / 574 / 574 ở 3 thành viên) đến từ các bài nộp arXiv chỉ có PDF (không có mã nguồn LaTeX), không có ca crash hay lỗi parse BibTeX nào (**0 lỗi**).

### 2.2 Biểu đồ tỷ lệ thành công & hiệu quả khử trùng lặp giữa 3 thành viên

```{code-cell} ipython3
:tags: [remove-input]

names = [m["member"] for m in M2_MEMBERS]

if HAS_PLOTLY:
    # Biểu đồ 1: Tỷ lệ parse thành công bài báo và phiên bản
    fig_rate = go.Figure()
    fig_rate.add_trace(go.Bar(
        name="Bài báo parse thành công (%)",
        x=names,
        y=[m["pubs_parsed_pct"] for m in M2_MEMBERS],
        text=[f"{m['pubs_parsed_pct']:.2f}%" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m1"],
    ))
    fig_rate.add_trace(go.Bar(
        name="Phiên bản parse thành công (%)",
        x=names,
        y=[m["vers_parsed_pct"] for m in M2_MEMBERS],
        text=[f"{m['vers_parsed_pct']:.2f}%" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m2"],
    ))
    fig_rate.update_yaxes(title_text="Tỷ lệ thành công (%)", range=[85, 96])
    fig_rate.update_layout(barmode="group", **base_layout("Tỷ lệ phân tích thành công theo bài báo & phiên bản (5.000 bài/thành viên)", height=360))
    fig_rate.show()

    # Biểu đồ 2: Khử trùng lặp phần tử toàn văn (Elements)
    fig_elem = go.Figure()
    fig_elem.add_trace(go.Bar(
        name="Trước khử trùng lặp (Cạnh hierarchy)",
        x=names,
        y=[m["hierarchy_edges"] / 1e6 for m in M2_MEMBERS],
        text=[f"{m['hierarchy_edges']/1e6:.2f}M" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["muted"],
    ))
    fig_elem.add_trace(go.Bar(
        name="Sau khử trùng lặp (Elements duy nhất)",
        x=names,
        y=[m["unique_elements"] / 1e6 for m in M2_MEMBERS],
        text=[f"{m['unique_elements']/1e6:.2f}M (-{m['elem_reduction_pct']:.1f}%)" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m1"],
    ))
    fig_elem.update_yaxes(title_text="Số phần tử (triệu)", range=[0, 4.5])
    fig_elem.update_layout(barmode="group", **base_layout("Hiệu quả khử trùng lặp toàn văn (Elements) giữa 3 thành viên", height=360))
    fig_elem.show()

    # Biểu đồ 3: Khử trùng lặp BibTeX
    fig_bib = go.Figure()
    fig_bib.add_trace(go.Bar(
        name="BibTeX trước khử trùng lặp",
        x=names,
        y=[m["bib_before"] / 1e3 for m in M2_MEMBERS],
        text=[f"{m['bib_before']:,}" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["muted"],
    ))
    fig_bib.add_trace(go.Bar(
        name="BibTeX sau khử trùng lặp",
        x=names,
        y=[m["bib_after"] / 1e3 for m in M2_MEMBERS],
        text=[f"{m['bib_after']:,} (-{m['bib_reduction_pct']:.1f}%)" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m2"],
    ))
    fig_bib.update_yaxes(title_text="Số mục BibTeX (nghìn)", range=[0, 445])
    fig_bib.update_layout(barmode="group", **base_layout("Hiệu quả khử trùng lặp tài liệu tham khảo (BibTeX) giữa 3 thành viên", height=360))
    fig_bib.show()
else:
    display(df_summary)
```

Nhận xét đáng chú ý: Thành viên 3 có số phiên bản trung bình cao nhất (**8.339 phiên bản** trên 5.000 bài, tương đương 1,67 phiên bản/bài so với 1,57 ở Thành viên 1), nên mức giảm nhờ khử trùng lặp xuyên phiên bản cũng cao nhất ở cả hai tầng (**−33,22%** ở `elements` và **−39,87%** ở `bibtex`).

## 3. Phân tích chất lượng trường BibTeX & Định dạng nguồn

Chất lượng trích xuất các trường chuẩn hóa (`year`, `authors`, `title`, `journal`, `url`, `doi`) ảnh hưởng trực tiếp tới hiệu quả khớp tài liệu tham khảo ở Milestone 3.

```{code-cell} ipython3
:tags: [remove-input]

fields = ["year", "authors", "title", "journal", "url", "doi"]
style_keys = ["generic", "bibtex", "bibinfo", "biblatex", "structured"]
type_keys = ["article", "misc", "inproceedings", "book", "techreport", "incollection", "phdthesis", "other"]

if HAS_PLOTLY:
    # Biểu đồ 4: Độ phủ 6 trường BibTeX giữa 3 thành viên
    fig_cov = go.Figure()
    for m, col in zip(M2_MEMBERS, [PALETTE["m1"], PALETTE["m2"], PALETTE["m3"]]):
        vals = [m["coverage"][f] for f in fields]
        fig_cov.add_trace(go.Bar(
            name=m["member"],
            x=fields,
            y=vals,
            text=[f"{v:.1f}%" for v in vals],
            textposition="outside",
            marker_color=col,
        ))
    fig_cov.update_yaxes(title_text="Độ phủ trường (%)", range=[0, 114])
    fig_cov.update_layout(barmode="group", **base_layout("So sánh độ phủ 6 trường dữ liệu BibTeX giữa 3 thành viên (%)", height=380))
    fig_cov.show()

    # Biểu đồ 5: Phân bố định dạng nguồn tham khảo gốc (tỷ trọng %)
    fig_sty = go.Figure()
    style_colors = [PALETTE["m1"], PALETTE["m2"], PALETTE["m3"], PALETTE["purple"], PALETTE["muted"]]
    for sk, col in zip(style_keys, style_colors):
        pcts = [round(m["styles"][sk] / m["bib_before"] * 100, 1) for m in M2_MEMBERS]
        fig_sty.add_trace(go.Bar(
            name=sk,
            x=names,
            y=pcts,
            text=[f"{p:.1f}%" if p >= 5 else "" for p in pcts],
            textposition="inside",
            marker_color=col,
        ))
    fig_sty.update_yaxes(title_text="Tỷ trọng mục tham khảo thô (%)", range=[0, 105])
    fig_sty.update_layout(barmode="stack", **base_layout("Cơ cấu định dạng nguồn tham khảo gốc theo từng thành viên (%)", height=370))
    fig_sty.show()

    # Biểu đồ 6: Tổng hợp phân bố loại mục BibTeX toàn nhóm (689.414 mục)
    tot_types = [sum(m["entry_types"][tk] for m in M2_MEMBERS) for tk in type_keys]
    fig_typ = go.Figure(go.Bar(
        x=type_keys,
        y=tot_types,
        text=[f"{v:,}" for v in tot_types],
        textposition="outside",
        marker_color=PALETTE["m1"],
    ))
    fig_typ.update_yaxes(title_text="Số mục BibTeX chuẩn hóa", range=[0, 445000])
    fig_typ.update_layout(**base_layout("Phân bố loại mục BibTeX chuẩn hóa trên toàn nhóm (689.414 mục)", height=350, showlegend=False))
    fig_typ.show()
else:
    display(pd.DataFrame([{"Thành viên": m["member"], **m["coverage"]} for m in M2_MEMBERS]))
```

Biểu đồ cơ cấu nguồn tham khảo cho thấy một điểm khác biệt rõ rệt theo phân vùng dữ liệu:

- **Tập của Thành viên 1** có tới **46,09%** mục tham khảo gốc ở định dạng `.bib` chuẩn (`bibtex`: 163.005 mục), trong khi **Thành viên 2** và **Thành viên 3** chủ yếu là `\bibitem` tự do (`generic`: **72,51%** và **74,90%**).
- Nhờ tỷ lệ tệp `.bib` cấu trúc sẵn cao hơn, tập Thành viên 1 đạt độ phủ vượt trội ở `title` (**89,35%** so với 77,27% và 80,92%), `doi` (**35,75%** so với 28,00% và 26,38%) và `url` (**44,43%** so với 34,34% và 34,32%).
- Trên cả 3 tập, hai trường cốt lõi `year` (**98,83% – 99,02%**) và `authors` (**96,98% – 97,63%**) đều đạt độ phủ gần tuyệt đối, đảm bảo đầu vào đồng nhất cho mô hình ghép nối ở Milestone 3.

## 4. Đánh giá hiệu năng & Tài nguyên trên Google Colab (CPU-only)

Cả 3 thành viên đều chạy benchmark trọn vẹn **5.000 bài báo** trên cùng cấu hình tiêu chuẩn của **Google Colab (CPU-only)**: **2 vCPU Intel(R) Xeon(R) @ 2.20GHz**, **12,67 GB RAM**, **Python 3.13.18**, giải nén dữ liệu trên ổ SSD cục bộ `/content/` để tránh nghẽn I/O từ Google Drive.

### 4.1 Bảng tổng hợp thời gian chạy, RAM & dung lượng lưu trữ

```{code-cell} ipython3
:tags: [remove-input]

perf_rows = []
for m in M2_MEMBERS:
    perf_rows.append({
        "Thành viên": m["member"],
        "parse_corpus (s)": f"{m['parse_wall_s']:,.1f}",
        "build_bibtex (s)": f"{m['bib_wall_s']:,.1f}",
        "Tổng End-to-End": f"{m['e2e_wall_s']:,.1f}s ({m['e2e_wall_s']/60:.2f} phút)",
        "TB / bài (s)": f"{m['sec_per_pub']:.4f}",
        "Peak RAM parse / bib (MB)": f"{m['parse_peak_mb']:.1f} / {m['bib_peak_mb']:.1f}",
        "Avg RAM parse / bib (MB)": f"{m['parse_avg_mb']:.1f} / {m['bib_avg_mb']:.1f}",
        "Dung lượng đầu ra (MB)": f"{m['total_output_mb']:,.2f}",
    })

avg_parse = sum(m["parse_wall_s"] for m in M2_MEMBERS) / 3
avg_bib = sum(m["bib_wall_s"] for m in M2_MEMBERS) / 3
avg_e2e = sum(m["e2e_wall_s"] for m in M2_MEMBERS) / 3
tot_storage_mb = sum(m["total_output_mb"] for m in M2_MEMBERS)
max_peak = max(m["overall_peak_mb"] for m in M2_MEMBERS)

perf_rows.append({
    "Thành viên": "Trung bình / Tổng nhóm",
    "parse_corpus (s)": f"TB {avg_parse:,.1f}",
    "build_bibtex (s)": f"TB {avg_bib:,.1f}",
    "Tổng End-to-End": f"TB {avg_e2e:,.1f}s ({avg_e2e/60:.2f} phút)",
    "TB / bài (s)": f"{avg_e2e / 5000:.4f}",
    "Peak RAM parse / bib (MB)": f"Đỉnh {max_peak:.1f} MB",
    "Avg RAM parse / bib (MB)": f"{sum(m['parse_avg_mb'] for m in M2_MEMBERS)/3:.1f} / {sum(m['bib_avg_mb'] for m in M2_MEMBERS)/3:.1f}",
    "Dung lượng đầu ra (MB)": f"Tổng {tot_storage_mb:,.2f} ({tot_storage_mb/1024:.2f} GiB)",
})

df_perf = pd.DataFrame(perf_rows)
df_perf.style.hide(axis="index").set_properties(**{"text-align": "left"})
```

### 4.2 Biểu đồ so sánh thời gian chạy, tiêu thụ RAM & dung lượng đĩa

```{code-cell} ipython3
:tags: [remove-input]

if HAS_PLOTLY:
    # Biểu đồ 7: Thời gian chạy 2 giai đoạn (giây)
    fig_time = go.Figure()
    fig_time.add_trace(go.Bar(
        name="parse_corpus.py (s)",
        x=names,
        y=[m["parse_wall_s"] for m in M2_MEMBERS],
        text=[f"{m['parse_wall_s']:,.1f}s" for m in M2_MEMBERS],
        textposition="inside",
        marker_color=PALETTE["m1"],
    ))
    fig_time.add_trace(go.Bar(
        name="build_bibtex.py (s)",
        x=names,
        y=[m["bib_wall_s"] for m in M2_MEMBERS],
        text=[f"{m['bib_wall_s']:,.1f}s" for m in M2_MEMBERS],
        textposition="inside",
        marker_color=PALETTE["m2"],
    ))
    fig_time.update_yaxes(title_text="Thời gian chạy (giây)", range=[0, 1850])
    fig_time.update_layout(barmode="stack", **base_layout("Thời gian chạy End-to-End trên Google Colab CPU-only (5.000 bài/thành viên)", height=360))
    fig_time.show()

    # Biểu đồ 8: Tiêu thụ RAM Peak & Average theo giai đoạn (MB)
    fig_ram = go.Figure()
    fig_ram.add_trace(go.Bar(
        name="Peak RAM — parse_corpus",
        x=names,
        y=[m["parse_peak_mb"] for m in M2_MEMBERS],
        text=[f"{m['parse_peak_mb']:.1f}" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m1"],
    ))
    fig_ram.add_trace(go.Bar(
        name="Avg RAM — parse_corpus",
        x=names,
        y=[m["parse_avg_mb"] for m in M2_MEMBERS],
        text=[f"{m['parse_avg_mb']:.1f}" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["muted"],
    ))
    fig_ram.add_trace(go.Bar(
        name="Peak RAM — build_bibtex",
        x=names,
        y=[m["bib_peak_mb"] for m in M2_MEMBERS],
        text=[f"{m['bib_peak_mb']:.1f}" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m2"],
    ))
    fig_ram.add_trace(go.Bar(
        name="Avg RAM — build_bibtex",
        x=names,
        y=[m["bib_avg_mb"] for m in M2_MEMBERS],
        text=[f"{m['bib_avg_mb']:.1f}" for m in M2_MEMBERS],
        textposition="outside",
        marker_color=PALETTE["m3"],
    ))
    fig_ram.update_yaxes(title_text="Bộ nhớ RSS (MB)", range=[0, 710])
    fig_ram.update_layout(barmode="group", **base_layout("Tiêu thụ RAM Peak vs. Average RSS trên Colab CPU-only (Giới hạn: 12.670 MB)", height=390))
    fig_ram.show()

    # Biểu đồ 9: Cơ cấu dung lượng lưu trữ đầu ra (MB)
    fig_disk = go.Figure()
    fig_disk.add_trace(go.Bar(
        name="data/processed/ (elements, hierarchy, versions)",
        x=names,
        y=[m["processed_mb"] for m in M2_MEMBERS],
        text=[f"{m['processed_mb']:,.1f} MB" for m in M2_MEMBERS],
        textposition="inside",
        marker_color=PALETTE["m1"],
    ))
    fig_disk.add_trace(go.Bar(
        name="data/parsed/ (bibtex JSONL, Parquet, stats)",
        x=names,
        y=[m["parsed_mb"] for m in M2_MEMBERS],
        text=[f"{m['parsed_mb']:,.1f} MB" for m in M2_MEMBERS],
        textposition="inside",
        marker_color=PALETTE["m3"],
    ))
    fig_disk.update_yaxes(title_text="Dung lượng lưu trữ (MB)", range=[0, 2250])
    fig_disk.update_layout(barmode="stack", **base_layout("Cơ cấu dung lượng lưu trữ đầu ra Milestone 2 theo thành viên (MB)", height=360))
    fig_disk.show()
else:
    display(df_perf)
```

- **Tốc độ xử lý ổn định cao**: Toàn bộ 5.000 bài hoàn tất End-to-End chỉ trong **25,64 – 27,08 phút** (**0,3077 – 0,3249 giây/bài**), trong đó `parse_corpus.py` chiếm ~72% thời gian (`1.110 – 1.172s`) và `build_bibtex.py` (kèm xuất Parquet) chiếm ~28% (`428 – 453s`).
- **Dấu chân bộ nhớ rất nhỏ**: Nhờ xử lý theo từng bài và ghi streaming JSONL, đỉnh RAM cao nhất trong cả 3 lượt chạy chỉ đạt **607,12 MB** (trung bình ~380–397 MB ở `parse_corpus` và ~136–165 MB ở `build_bibtex`), tức chưa tới **5%** giới hạn 12,67 GB RAM của Google Colab CPU-only.
- **Dung lượng đầu ra gọn nhẹ**: Mỗi thành viên sinh ra **1,85 – 1,91 GiB** dữ liệu đã cấu trúc (`processed/` ~1,59–1,64 GiB và `parsed/` ~309–330 MB, trong đó `bibtex.parquet` chỉ ~23–27 MB nhờ nén cột); tổng toàn nhóm 15.000 bài là **5,64 GiB**.

## 5. Thách thức kỹ thuật & Bài học rút ra

- **Dấu toán học `$` không đóng & Regex Backtracking**: Các phiên bản thử nghiệm đầu gặp tình trạng treo hơn 2 giờ trên 5.000 bài do catastrophic backtracking khi gặp dấu `$` lẻ trong `clean_latex()` và tách câu. Việc chuyển sang quét tuyến tính và loại bỏ cắt chuỗi $O(N^2)$ giúp thời gian xử lý toàn bộ 5.000 bài trên 2 vCPU Colab giảm xuống chỉ còn **~26 phút**.
- **Đa dạng định dạng thư mục tham khảo theo từng phân vùng**: Sự chênh lệch lớn giữa tập Thành viên 1 (46,1% `.bib` chuẩn) và tập Thành viên 2–3 (72,5%–74,9% `\bibitem` tự do) chứng minh tính cần thiết của bộ trích xuất đa chiến lược hỗ trợ đủ 5 kiểu (`generic`, `bibinfo`, `bibtex`, `biblatex`, `structured`), giúp duy trì **0 lỗi parse** trên hơn **1,11 triệu** mục tham khảo thô.
- **Tối ưu I/O trên Google Colab**: Việc giải nén tệp `Data Member <x>.zip` ra ổ SSD cục bộ `/content/` trước khi chạy và chỉ đồng bộ các tệp thống kê + bản nén kết quả về Google Drive giúp tránh hoàn toàn tình trạng nghẽn FUSE khi đọc hàng chục nghìn tệp `.tex`/`.bib`.