---
title: "Milestone 3: Ghép nối tài liệu tham khảo bằng Học máy cổ điển"
short_title: "Milestone 3: Matching"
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

# Milestone 3: Ghép nối tài liệu tham khảo (Reference Matching)

Chương này trình bày toàn bộ quy trình **Milestone 3** (`src/m3_matching/`): liên kết các mục tài liệu tham khảo `bibtex` trích xuất ở Milestone 2 với siêu dữ liệu tham khảo có arXiv ID (`references`) thu thập ở Milestone 1. Toàn bộ pipeline sử dụng **100% học máy cổ điển (Classical ML)** — không dùng LLM, không dùng vector nhúng huấn luyện sẵn (pretrained neural embeddings) và không gọi API ngoài trong bước gán nhãn hay suy luận.

Tất cả bảng số liệu và biểu đồ tương tác bên dưới được sinh tự động khi biên dịch Jupyter Book từ `eval_report.json` và `phase6_evaluation.json`.

```{code-cell} ipython3
:tags: [remove-input]

import json
from pathlib import Path
import pandas as pd

try:
    import plotly.graph_objects as go
    HAS_PLOTLY = True
except ImportError:
    HAS_PLOTLY = False
    import matplotlib.pyplot as plt

CANDIDATE_DIRS = [
    Path("data/03_matching"),
    Path("../data/03_matching"),
    Path("data/matching/models"),
    Path("../data/matching/models"),
    Path("data/matching/analysis"),
    Path("../data/matching/analysis"),
    Path("."),
]

def find_file(filename: str) -> Path | None:
    for d in CANDIDATE_DIRS:
        p = d / filename
        if p.exists():
            return p
    return None

eval_path = find_file("eval_report.json")
phase6_path = find_file("phase6_evaluation.json")

assert eval_path is not None, "Không tìm thấy eval_report.json trong thư mục dữ liệu M3."
eval_report = json.loads(eval_path.read_text(encoding="utf-8"))
phase6_eval = json.loads(phase6_path.read_text(encoding="utf-8")) if phase6_path else None

PALETTE = {
    "primary": "#1F4E79",
    "secondary": "#2E8B57",
    "accent": "#D97706",
    "danger": "#DC2626",
    "muted": "#64748B",
    "teal": "#0F766E",
}

def base_layout(title: str, height: int = 360, showlegend: bool = True, left_margin: int = 60) -> dict:
    return dict(
        title=dict(text=title, x=0.02, font=dict(size=14)),
        height=height,
        template="plotly_white",
        showlegend=showlegend,
        legend=dict(orientation="h", yanchor="top", y=-0.22, xanchor="center", x=0.5),
        margin=dict(t=55, b=75 if showlegend else 45, l=left_margin, r=45),
    )
```

## 1. Thiết lập bài toán, Gán nhãn & Phân chia dữ liệu

### 1.1 Phát biểu bài toán (Entity Resolution theo từng bài báo)

Với mỗi bài báo $p$ có $m$ mục BibTeX (từ bảng `bibtex`) và $n$ tài liệu tham khảo có arXiv ID (từ bảng `references`), không gian ứng viên là ma trận nhị phân $m \times n$ trong phạm vi nội bộ bài báo $p$:
- Mỗi mục BibTeX có **tối đa một** `ref_arxiv_id` đúng (nếu bài được trích dẫn tồn tại trong tập tham khảo arXiv đã thu thập), hoặc **`null` (`no-match`)** nếu là sách/bài báo không có trên arXiv.
- Pipeline xuất danh sách xếp hạng **top-5 ứng viên** (`cand_1` đến `cand_5`) cho từng mục BibTeX và đánh giá bằng **Mean Reciprocal Rank @5 (`MRR@5`)**.

### 1.2 Quy trình làm sạch, gán nhãn & chống rò rỉ dữ liệu

1. **Làm sạch & chuẩn hóa (`clean.py`, `data.py`)**: Chuyển chữ thường, loại bỏ dấu câu và macro LaTeX, chuẩn hóa họ tác giả, tách mã arXiv/DOI ẩn trong văn bản thô (`bibtex_entries.jsonl`) và bổ sung siêu dữ liệu từ `s2_references.jsonl`.
2. **Gán nhãn thủ công & tự động (`labeltool.py`, `autolabel.py`)**:
   - **Tập thủ công (Manual pool)**: Nhóm 3 thành viên ($k = 3$) gán nhãn thủ công **15 bài báo** ($\ge 5 \times 3$, mỗi bài $\ge 20$ mục, vượt chuẩn $\ge 300$ mục), được kiểm tra đối chiếu và căn chỉnh sạch toàn bộ 22 cột CSV trước khi hợp nhất vào `labels.jsonl`.
   - **Tập tự động (Automatic pool)**: Bộ gán nhãn cổ điển bằng luật khớp định danh và độ tương đồng chuỗi gán nhãn toàn bộ mục BibTeX của **606 bài báo** ngoài tập thủ công (~**12,2%** toàn bộ 4.985 bài còn lại và ~**15,2%** tập đủ điều kiện — vượt ngưỡng tối thiểu 10% của đề bài).
3. **Chia tập theo cấp bài báo (`splits_600.json`)**: Mỗi `arxiv_id` chỉ thuộc duy nhất một phân hoạch (**0% rò rỉ dữ liệu**), tuân thủ đúng quy định chia $k$ bài thủ công + $k$ bài tự động cho mỗi tập kiểm định:
   - **Train**: `609` bài (`9` thủ công + `600` tự động; `28.213` mục, `10.617` mục matchable = `37,63%`).
   - **Validation**: `6` bài (`3` thủ công + `3` tự động; `240` mục, `91` mục matchable = `37,92%`).
   - **Held-Out Test**: `6` bài (`3` thủ công + `3` tự động; `498` mục, `338` mục matchable = `67,87%`).

## 2. Thiết kế đặc trưng (Feature Engineering)

Để vừa xếp hạng ứng viên chính xác vừa phân biệt tốt mục không có match (`no-match`), chúng tôi xây dựng **2 tầng đặc trưng không rò rỉ**:

- **36 đặc trưng cấp cặp (Pairwise Features — `features.py`)** chia thành 5 nhóm:
  1. **Định danh (Identifiers)**: `arxiv_eq`, `doi_eq`, `arxiv_in_raw`, `id_conflict` — tín hiệu chính xác tuyệt đối khi bài báo có mã arXiv hoặc DOI.
  2. **Tiêu đề (Title Similarity)**: `title_exact`, `title_word_tfidf_cos`, `title_char_ngram_cos`, `title_bm25_rr`, `title_tok_jaccard`, `title_lcs_ratio`, `title_len_ratio` — nắm bắt độ khớp từ vựng, cụm ký tự và thứ hạng BM25 trong nội bộ bài báo.
  3. **Tác giả (Author Similarity)**: `first_surname_jw`, `surname_containment`, `first_surname_eq`, `surname_jaccard`, `first_initial_match` — xử lý viết tắt tên tác giả và khác biệt định dạng họ–tên.
  4. **Năm & Nơi công bố (Year & Venue)**: `year_diff_abs`, `year_eq`, `year_within_2`, `venue_tok_jaccard` — xử lý độ trễ 1–2 năm giữa bản preprint arXiv và bản hội nghị/tạp chí.
  5. **Dự phòng văn bản thô (Raw-Text Fallbacks)**: `raw_cand_surname_hit`, `raw_cand_title_cov`, `raw_cand_year_hit` — đối chiếu trực tiếp với chuỗi BibTeX/bibitem thô để chống suy giảm khi bước trích xuất trường ở Milestone 2 thiếu tiêu đề hoặc tác giả.
- **46 đặc trưng cấp mục (Entry-Level Has-Match Features — `has_match.py`)**: Tổng hợp từ phân phối điểm Stage-1 (`top1_score`, `score_margin_1_2`, `norm_entropy`), tín hiệu cạnh tranh giữa các mục cùng nhắm một ứng viên (`claimant_score_gap`, `is_best_claimant`, `top1_cand_claim_count`) và các đặc trưng của ứng viên top-1.

```{code-cell} ipython3
:tags: [remove-input]

s1_gain = eval_report.get("top_10_stage1_features_gain", {})
hm_gain = eval_report.get("has_match", {}).get("top_10_features_gain", {})

s1_items = sorted(s1_gain.items(), key=lambda kv: kv[1], reverse=True)[:8]
hm_items = sorted(hm_gain.items(), key=lambda kv: kv[1], reverse=True)[:8]
s1_tot = sum(v for _, v in s1_items) or 1.0
hm_tot = sum(v for _, v in hm_items) or 1.0

if HAS_PLOTLY:
    fig_s1 = go.Figure(
        go.Bar(
            x=[round(100 * v / s1_tot, 1) for _, v in reversed(s1_items)],
            y=[k for k, _ in reversed(s1_items)],
            orientation="h",
            text=[f"{100 * v / s1_tot:.1f}%" for _, v in reversed(s1_items)],
            textposition="outside",
            marker_color=PALETTE["primary"],
        )
    )
    fig_s1.update_xaxes(title_text="Tỷ trọng Split Gain (%)", range=[0, 48])
    fig_s1.update_layout(**base_layout("Top-8 đặc trưng Stage-1 Ranker (% Split Gain)", height=360, showlegend=False, left_margin=175))
    fig_s1.show()

    fig_hm = go.Figure(
        go.Bar(
            x=[round(100 * v / hm_tot, 1) for _, v in reversed(hm_items)],
            y=[k for k, _ in reversed(hm_items)],
            orientation="h",
            text=[f"{100 * v / hm_tot:.1f}%" for _, v in reversed(hm_items)],
            textposition="outside",
            marker_color=PALETTE["secondary"],
        )
    )
    fig_hm.update_xaxes(title_text="Tỷ trọng Split Gain (%)", range=[0, 56])
    fig_hm.update_layout(**base_layout("Top-8 đặc trưng Stage-1.5 Has-Match (% Split Gain)", height=360, showlegend=False, left_margin=190))
    fig_hm.show()
else:
    display(pd.DataFrame(s1_items, columns=["Đặc trưng Stage-1", "Gain"]))
```

Hai đặc trưng dự phòng văn bản thô (`raw_cand_surname_hit` và `raw_cand_title_cov`) dẫn đầu tỷ trọng gain của Stage-1 Ranker, khẳng định tầm quan trọng của việc giữ lại chuỗi thô khi xử lý các mục `\bibitem` không theo chuẩn. Ở Stage-1.5, hai tín hiệu mạnh nhất là `top1_score` và `claimant_score_gap` (mức chênh lệch điểm so với mục cạnh tranh cùng ứng viên).

## 3. Kiến trúc mô hình nhiều tầng (Model Ladder)

Pipeline mô hình hóa (`models.py`, `has_match.py`) được thiết kế tăng tiến theo 4 bậc và huấn luyện bằng **5-fold `GroupKFold(by=arxiv_id)`** để sinh đặc trưng out-of-fold không rò rỉ:

1. **B1 (`B1_lexical`)**: Baseline heuristic cộng trọng số từ vựng thuần túy.
2. **M3 (`M3_logreg`)**: Hồi quy Logistic chuẩn hóa trên 36 đặc trưng cặp.
3. **M4 (`M4_lgbm_rank`)**: **LightGBM LambdaRank** tối ưu trực tiếp thứ tự xếp hạng các ứng viên trong từng mục BibTeX.
4. **Stage-1.5 Has-Match (`H1_logreg`) + M5 (`M5_collective`)**: Bộ phân loại xác suất `P(has_match)` chọn ngưỡng tối ưu trên Valid (`t* = 0,1323`), kết hợp thuật toán **gán tập thể Hungarian 2 bước** (`T = 0,25`, `tau = 0,1`, `alpha = 0,3`) đảm bảo mỗi tài liệu tham khảo `ref_arxiv_id` trong cùng một bài báo không bị gán trùng cho nhiều mục khác nhau (`duplicate_assigned_rate = 0,0%`).

## 4. Kết quả đánh giá (Valid, Held-Out Test & Hard-Citation Stress)

### 4.1 Bảng tổng hợp hiệu năng đa phân hoạch

Để minh bạch tuyệt đối, chúng tôi báo cáo đồng thời **All-Labelled MRR@5** (kèm trần lý thuyết `Oracle Ceiling` bằng tỷ lệ mục có match) và **Matchable-Only MRR@5**, cùng các chỉ số quyết định đầu–cuối (`Gated F1@1`, `Null Detection Acc`, `Overall Decision Acc`).

```{code-cell} ipython3
:tags: [remove-input]

def fmt_row(split_name: str, model_name: str, d: dict) -> dict:
    return {
        "Phân hoạch": split_name,
        "Mô hình": model_name,
        "Số mục (Matchable)": f"{d['n_entries']:,} ({d['n_matchable']:,})",
        "Oracle Ceiling": f"{d['oracle_ceiling']:.4f}",
        "MRR@5 (All)": f"{d['mrr5_all']:.4f}",
        "MRR@5 (Matchable)": f"{d['mrr5_matchable']:.4f}",
        "Hit@1 (Matchable)": f"{d['hit1_matchable']:.4f}",
        "Hit@5 (Matchable)": f"{d['hit5_matchable']:.4f}",
        "Gated F1@1": f"{d['gated_f1_at_1']:.4f}" if "gated_f1_at_1" in d else "—",
        "Overall Acc": f"{d['overall_decision_acc']:.4f}" if "overall_decision_acc" in d else "—",
    }

rows = [
    fmt_row("Train OOF (609 bài)", "M5 Collective", eval_report["train_oof_M5"]),
    fmt_row("Clean Valid (6 bài)", "B1 Lexical", eval_report["valid_ladder"]["B1_lexical"]),
    fmt_row("Clean Valid (6 bài)", "M3 LogReg", eval_report["valid_ladder"]["M3_logreg"]),
    fmt_row("Clean Valid (6 bài)", "M4 LGBM Rank", eval_report["valid_ladder"]["M4_lgbm_rank"]),
    fmt_row("Clean Valid (6 bài)", "M5 Collective", eval_report["valid_ladder"]["M5_collective"]),
    fmt_row("Held-Out Test (6 bài)", "B1 Lexical", eval_report["test_ladder"]["B1_lexical"]),
    fmt_row("Held-Out Test (6 bài)", "M3 LogReg", eval_report["test_ladder"]["M3_logreg"]),
    fmt_row("Held-Out Test (6 bài)", "M4 LGBM Rank", eval_report["test_ladder"]["M4_lgbm_rank"]),
    fmt_row("Held-Out Test (6 bài)", "M5 Collective", eval_report["test_ladder"]["M5_collective"]),
]
res_df = pd.DataFrame(rows)
res_df.style.hide(axis="index")
```

### 4.2 So sánh Held-Out Test & Asymmetric Hard-Citation Stress

Trên tập dữ liệu sạch, các tín hiệu tiêu đề và tác giả đủ mạnh để cả 4 mô hình đạt gần trần (`MRR@5 Matchable = 1,0000` trên Valid và `0,9941` trên Held-Out Test, `Hit@5 = 1,0000`). Để đánh giá khả năng chống chịu trong kịch bản khắc nghiệt hơn, chúng tôi chạy thêm **Asymmetric Hard-Citation Stress** (ẩn toàn bộ arXiv ID/DOI, làm mất tiêu đề 20%, đổi tiêu đề preprint 25% và chèn nhiễu 15%).

```{code-cell} ipython3
:tags: [remove-input]

test_l = eval_report["test_ladder"]
stress_l = eval_report["stress_benchmark"]["asymmetric_hard_stress"]
models_clean = [("B1 Lexical", "B1_lexical"), ("M3 LogReg", "M3_logreg"), ("M4 LGBM Rank", "M4_lgbm_rank"), ("M5 Collective", "M5_collective")]
models_stress = [("B1 Lexical", "B1_no_id"), ("M3 LogReg", "M3_no_id"), ("M4 LGBM Rank", "M4_no_id"), ("M5 Collective", "M5_no_id")]

if HAS_PLOTLY:
    fig_test = go.Figure()
    fig_test.add_trace(
        go.Bar(
            name="MRR@5 (Matchable Only)",
            x=[m for m, _ in models_clean],
            y=[test_l[k]["mrr5_matchable"] for _, k in models_clean],
            text=[f"{test_l[k]['mrr5_matchable']:.4f}" for _, k in models_clean],
            textposition="outside",
            marker_color=PALETTE["primary"],
        )
    )
    fig_test.add_trace(
        go.Bar(
            name="MRR@5 (All Labelled)",
            x=[m for m, _ in models_clean],
            y=[test_l[k]["mrr5_all"] for _, k in models_clean],
            text=[f"{test_l[k]['mrr5_all']:.4f}" for _, k in models_clean],
            textposition="outside",
            marker_color=PALETTE["accent"],
        )
    )
    fig_test.update_yaxes(title_text="Điểm MRR@5", range=[0, 1.15])
    fig_test.update_layout(barmode="group", **base_layout("Held-Out Test: Dual MRR@5 (6 bài, 498 mục)", height=370))
    fig_test.show()

    fig_stress = go.Figure()
    fig_stress.add_trace(
        go.Bar(
            name="MRR@5 (Matchable Only)",
            x=[m for m, _ in models_stress],
            y=[stress_l[k]["mrr5_matchable"] for _, k in models_stress],
            text=[f"{stress_l[k]['mrr5_matchable']:.4f}" for _, k in models_stress],
            textposition="outside",
            marker_color=PALETTE["primary"],
        )
    )
    fig_stress.add_trace(
        go.Bar(
            name="MRR@5 (All Labelled)",
            x=[m for m, _ in models_stress],
            y=[stress_l[k]["mrr5_all"] for _, k in models_stress],
            text=[f"{stress_l[k]['mrr5_all']:.4f}" for _, k in models_stress],
            textposition="outside",
            marker_color=PALETTE["accent"],
        )
    )
    fig_stress.update_yaxes(title_text="Điểm MRR@5", range=[0, 1.10])
    fig_stress.update_layout(barmode="group", **base_layout("Asymmetric Hard-Citation Stress (Ẩn IDs + Nhiễu)", height=370))
    fig_stress.show()
```

### 4.3 Hiệu năng phân loại Stage-1.5 Has-Match & Khử xung đột M5

```{code-cell} ipython3
:tags: [remove-input]

hm_m = eval_report["has_match"]["metrics"]
hm_rows = [
    ("Train OOF (28.213 mục)", "H1_logreg", hm_m["train_oof"]["H1_logreg"]),
    ("Clean Valid (240 mục)", "H1_logreg", hm_m["valid"]["H1_logreg"]),
    ("Held-Out Test (498 mục)", "H1_logreg", hm_m["test"]["H1_logreg"]),
    ("Hard-Citation Stress (240 mục)", "H1_logreg (no-ID)", eval_report["stress_benchmark"]["asymmetric_hard_stress"]["has_match_stress"]),
]
hm_df = pd.DataFrame(
    [
        {
            "Phân hoạch": sp,
            "Mô hình": md,
            "ROC-AUC": f"{d['roc_auc']:.4f}",
            "PR-AUC": f"{d['pr_auc']:.4f}",
            "F1": f"{d['f1']:.4f}",
            "Precision": f"{d['precision']:.4f}",
            "Recall": f"{d['recall']:.4f}",
            "10-bin ECE": f"{d['ece_10bin']:.4f}",
            "Brier": f"{d['brier']:.4f}",
        }
        for sp, md, d in hm_rows
    ]
)
hm_df.style.hide(axis="index")
```

- **Độ hiệu chỉnh xác suất (Calibration) vượt trội**: Trên Held-Out Test, `H1_logreg` đạt `ROC-AUC = 0,9996`, `PR-AUC = 0,9998`, `F1 = 0,9970` và sai số hiệu chỉnh `10-bin ECE = 0,0088`.
- **Giá trị thực tế của tầng gán tập thể `M5_collective`**:
  - Trên **Held-Out Test**, `M5` vượt `M4` ở cả `Gated F1@1` (`0,9867` vs. `0,9852`), `Null Detection Acc` (**`1,0000`**, nhận diện đúng 160/160 mục không có match) và `Overall Decision Acc` (**`0,9900`**, 493/498 mục).
  - Trên **Hard-Citation Stress**, `M5` (`0,8123`) cải thiện so với `M4` (`0,7916`) và `B1` (`0,7425`), đồng thời loại bỏ hoàn toàn tỷ lệ gán trùng lặp top-1 (`6,78% -> 0,0%`; trên Train OOF là `1,76% -> 0,0%` qua 95 nhóm xung đột).

## 5. Đóng gói & Xuất bản Dataset Parquet (Hugging Face)

Toàn bộ kết quả của cả 3 milestone được đóng gói thành 6 bảng **sharded Parquet** chuẩn hóa, không chứa trường lồng nhau, kèm thẻ `README.md` khai báo cấu hình đọc streaming trực tiếp bằng `datasets.load_dataset`:

| Bảng Parquet | Nguồn | Vai trò chính |
| :--- | :---: | :--- |
| `papers` | Milestone 1 | Siêu dữ liệu 5.000 bài báo arXiv (`arxiv_id`, `title`, `authors`, `submission_date`, `revised_dates`, `venue`) |
| `references` | Milestone 1 | Siêu dữ liệu các tài liệu tham khảo có arXiv ID từ Semantic Scholar |
| `elements` | Milestone 2 | 2.566.636 phần tử văn bản/cấu trúc duy nhất sau khử trùng lặp xuyên phiên bản |
| `hierarchy` | Milestone 2 | 3.781.237 cạnh cây phân cấp cha–con theo từng phiên bản |
| `bibtex` | Milestone 2 | 234.280 mục BibTeX chuẩn hóa sau khử trùng lặp |
| `predictions` | Milestone 3 | Kết quả xếp hạng `cand_1..cand_5` và `groundtruth_arxiv_id` cho 621 bài trong `train` / `valid` / `test` |

## 6. Hạn chế & Hướng phát triển

- **Cỡ mẫu đánh giá nhỏ trên Valid/Test**: Theo thiết kế chia $k$ thủ công + $k$ tự động ($k = 3$), mỗi tập Valid và Test có 6 bài báo, khiến các chênh lệch nhỏ giữa mô hình tuyến tính (`M3`) và cây tăng cường (`M4`/`M5`) trên kịch bản Stress có khoảng tin cậy tương đối rộng.
- **Chất lượng dữ liệu nguồn BibTeX**: Các mục `\bibitem` thiếu tiêu đề hoặc tác giả làm giảm độ nhạy của đặc trưng parsed; bổ sung trích xuất ngữ cảnh câu trích dẫn (`citing_sentence`) từ cây phân cấp Milestone 2 là hướng cải tiến tự nhiên cho các phiên bản tiếp theo.