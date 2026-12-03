---
title: "Milestone 2: Hierarchical LaTeX Parsing & Standardization"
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

# Milestone 2: Hierarchical LaTeX Parsing & Standardization

This chapter documents the design, implementation, corpus statistics, and performance evaluation of our Milestone 2 pipeline (`src/m2_parsing/`). Starting from the raw multi-version LaTeX source archives collected in Milestone 1, the pipeline constructs a deduplicated hierarchical document representation (`elements` and `hierarchy`) alongside a standardized, cross-version deduplicated bibliography (`bibtex`).

All tables and interactive charts below are generated dynamically at build time from lightweight summary artifacts (`parsing_stats.json`, `bibtex_stats.json`, `m2_per_paper_summary.csv`, `m2_sample_paper.json`, and `m2_benchmark.json`).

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

# Locate summary data directory relative to the Jupyter Book page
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

assert parsing_path is not None, "parsing_stats.json not found in expected data directories."
assert bibtex_path is not None, "bibtex_stats.json not found in expected data directories."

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

## 1. Pipeline Architecture & Hierarchical Parsing

The Milestone 2 pipeline is split into two modular stages in `src/m2_parsing/`:

1. **Hierarchical Document Parsing (`parse_corpus.py`, `hierarchy.py`, `latex_text.py`)**: Transforms each crawled version under `data/raw/<arxiv_id>/<version>/` into a normalized tree of structural and leaf elements, emitting `elements.jsonl`, `hierarchy.jsonl`, and `parsed_versions.jsonl`.
2. **BibTeX Extraction & Deduplication (`bib_extract.py`, `bib_dedup.py`, `build_bibtex.py`)**: Scans all `.bib`, `.bbl`, and inline `thebibliography` sources across every version, standardizes entry fields, resolves duplicate entries both within and across versions, and emits `bibtex.jsonl`, `bibtex_entries.jsonl`, and `bibtex_stats.json`.

### 1.1 Multi-File Gathering & Root Resolution

Real-world arXiv submissions frequently split manuscripts across dozens of `.tex` files. For each version directory, our parser performs deterministic multi-file assembly:

- **Root `.tex` Detection**: Identifies the entry point containing `\documentclass` (prioritizing standard root filenames such as `main.tex` or `paper.tex` when multiple candidates exist, while ignoring commented lines prefixed by unescaped `%`).
- **Recursive Inclusion Expansion**: Resolves `\input{...}`, `\include{...}`, and `\subfile{...}` directives recursively, normalizing omitted `.tex` extensions and guarding against cyclic inclusions via a visited-path set.
- **Comment Stripping**: Strips LaTeX comments (`% ...`) prior to structural parsing while preserving escaped literal percent signs (`\%`).

### 1.2 Document Hierarchy Construction

Each assembled LaTeX version is parsed into a rooted tree stored across two normalized tables:

- **`elements`** (`element_id`, `arxiv_id`, `kind`, `content`): Stores each unique textual or structural node once per publication.
- **`hierarchy`** (`arxiv_id`, `version`, `element_id`, `parent_id`): Encodes version-specific parent–child edges linking the root `document` node down through `heading` nodes (chapters, sections, subsections, subsubsections) and container nodes (`paragraph`, `list`) to leaf nodes (`sentence`, `formula`, `figure`, `list_item`).

Across the 7,510 measured version trees in our corpus, hierarchy depth averages **6.22 levels** (median **6.0**, 95th percentile **9.0**, maximum **14**), reflecting nested sectioning, itemized environments, and sentence-level decomposition.

## 2. Standardization & Two-Level Deduplication

### 2.1 Text Cleaning & Formula Normalization

Before hashing and storing elements, `latex_text.py` standardizes raw LaTeX content:

- **Inline & Display Math Preservation**: Extracts display equations (`equation`, `align`, `gather`, `\[ ... \]`, `$$ ... $$`) as dedicated `formula` elements and normalizes whitespace and delimiters so equivalent expressions across revisions share canonical forms.
- **Macro & Formatting Cleanup**: Strips non-semantic layout macros (e.g., `\vspace`, `\hspace`, `\label`, font-size switches) while preserving readable text, inline math, and `\cite{...}` tokens.
- **Sentence Splitting**: Splits prose paragraphs into clean `sentence` leaves while guarding against false splits on abbreviations, decimals, and inline math boundaries.

### 2.2 Two-Level Deduplication Strategy

Because arXiv papers undergo iterative revisions (`v1`, `v2`, ..., `v10`), storing every version independently causes substantial redundancy. We deduplicate at two distinct levels:

1. **Full-Text Cross-Version Deduplication (`elements` + `hierarchy`)**: Identical normalized elements appearing across multiple versions of the same publication receive a shared `element_id` in `elements.jsonl`, while `hierarchy.jsonl` records which `version` references each `element_id` under which `parent_id`.
2. **Bibliography Deduplication & Citation Key Unification (`bibtex`)**: Within each publication, `bib_dedup.py` normalizes titles, author surnames, years, and DOIs to merge duplicate entries both *within a single version* (3,571 duplicates) and *across versions* (142,061 duplicates). When conflicting keys refer to the same underlying reference, the parser records a canonical `citation_key` and logs a version-level `\cite{...}` rename mapping (`5,868` renamed keys; `289` ambiguous keys flagged).

## 3. Corpus & Deduplication Statistics

### 3.1 Overall Parsing Success & Coverage Summary

The table below summarizes parsing success rates, version coverage, and two-level deduplication reductions across all 5,000 publications (8,086 crawled versions).

```{code-cell} ipython3
:tags: [remove-input]

cs = parsing_stats["corpus_summary"]
vc = parsing_stats["version_coverage"]
ed = parsing_stats["elements_deduplication"]
ht = parsing_stats["hierarchy_tree"]
st = parsing_stats["storage"]

summary_rows = [
    ("Total Publications (M1 Input)", f"{cs['total_publications']:,}"),
    ("Publications Parsed Successfully", f"{cs['publications_parsed_successfully']:,} ({cs['publication_success_rate_pct']:.2f}%)"),
    ("Total Expected Versions", f"{cs['total_expected_versions']:,}"),
    ("Versions Parsed Successfully", f"{cs['total_parsed_versions']:,} ({cs['version_success_rate_pct']:.2f}%)"),
    ("Mean / Median Version Coverage per Paper", f"{vc['mean_coverage_pct']:.2f}% / {vc['median_coverage_pct']:.1f}%"),
    ("Papers with 100% Version Coverage", f"{vc['publications_full_coverage_100pct']:,} ({vc['publications_full_coverage_100pct'] / cs['total_publications'] * 100:.2f}%)"),
    ("Elements Before Deduplication (Hierarchy Nodes)", f"{ed['elements_before_dedup_hierarchy_nodes']:,}"),
    ("Elements After Deduplication (Unique Elements)", f"{ed['elements_after_dedup_unique']:,}"),
    ("Full-Text Deduplication Reduction", f"{ed['duplicates_removed']:,} removed ({ed['dedup_reduction_pct']:.2f}%)"),
    ("BibTeX Entries Before Deduplication", f"{bibtex_stats['entries_before']:,}"),
    ("BibTeX Entries After Deduplication", f"{bibtex_stats['entries_after']:,}"),
    ("BibTeX Deduplication Reduction", f"{bibtex_stats['entries_before'] - bibtex_stats['entries_after']:,} removed ({bibtex_stats['reduction_pct']:.2f}%)"),
    ("Reference Extraction / BibTeX Parse Errors", f"{cs['total_reference_extraction_errors']} / {bibtex_stats['parse_errors']}"),
    ("Hierarchy Tree Depth (Mean / Median / Max)", f"{ht['mean_depth']:.2f} / {ht['median_depth']:.1f} / {ht['max_depth']}"),
    ("Total M2 Output Size (All JSONL + Stats)", f"{st['total_mb']:,.2f} MB ({st['total_bytes'] / (1024**3):.2f} GB)"),
]

summary_df = pd.DataFrame(summary_rows, columns=["Metric", "Value"])
summary_df.style.hide(axis="index").set_properties(**{"text-align": "left"})
```

Out of 5,000 publications, **4,609 (92.18%)** parsed successfully, covering **7,512 of 8,086 versions (92.90%)**. The remaining **574 empty versions** correspond largely to **564 versions with `source_unavailable`** (e.g., PDF-only submissions without LaTeX source archives) and **10 versions** where bibliography sources were extracted (`complete`: 7,522) despite empty document bodies. Across 69,685 scanned reference files, the extractor recorded **zero parsing errors**.

### 3.2 Version Coverage Across Publications

```{code-cell} ipython3
:tags: [remove-input]

vc = parsing_stats["version_coverage"]
ver_dist = vc["publications_by_version_count"]
ver_x = [f"v1..v{k}" if int(k) > 1 else "v1 only" for k in ver_dist.keys()]
ver_y = list(ver_dist.values())

cov_labels = ["100% Coverage", "Partial Coverage", "0% Coverage (No Source)"]
cov_values = [
    vc["publications_full_coverage_100pct"],
    vc["publications_partial_coverage"],
    vc["publications_zero_coverage"],
]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Publication Version Coverage Breakdown",
            "Publications by Number of Versions",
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
            name="Coverage",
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
            name="Version Count",
        ),
        row=1, col=2,
    )
    fig.update_xaxes(title_text="Coverage Category", row=1, col=1)
    fig.update_yaxes(title_text="Number of Publications", range=[0, 5200], row=1, col=1)
    fig.update_xaxes(title_text="Number of Versions per Paper", row=1, col=2)
    fig.update_yaxes(title_text="Number of Publications", range=[0, 3400], row=1, col=2)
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
    axes[0].set_title("Publication Version Coverage Breakdown")
    axes[0].set_ylabel("Number of Publications")
    axes[1].bar(list(ver_dist.keys()), ver_y, color=PALETTE["primary"])
    axes[1].set_title("Publications by Number of Versions")
    axes[1].set_xlabel("Number of Versions")
    plt.tight_layout()
    plt.show()
```

### 3.3 Full-Text & BibTeX Deduplication Impact

Comparing counts before and after deduplication highlights how multi-version overlap drives storage savings across both full-text elements and bibliographic references:

- **Full-Text Elements**: Reduced from **3,781,237** version-level hierarchy nodes to **2,566,636** unique elements (**32.12% reduction**, removing 1,214,601 redundant nodes).
- **BibTeX Entries**: Reduced from **379,912** raw entries to **234,280** deduplicated entries (**38.33% reduction**, removing 142,061 cross-version duplicates and 3,571 within-version duplicates).

```{code-cell} ipython3
:tags: [remove-input]

ed = parsing_stats["elements_deduplication"]
kinds = ed["elements_by_kind"]
kind_df = pd.DataFrame(
    [
        {
            "Element Kind": k,
            "Unique Count": v,
            "Share (%)": round(v / ed["elements_after_dedup_unique"] * 100, 2),
        }
        for k, v in kinds.items()
    ]
)

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=2,
        subplot_titles=(
            "Before vs. After Deduplication (Log Scale)",
            "Unique Elements by Structural Kind",
        ),
    )
    fig.add_trace(
        go.Bar(
            name="Before Dedup",
            x=["Full-Text Elements", "BibTeX Entries"],
            y=[ed["elements_before_dedup_hierarchy_nodes"], bibtex_stats["entries_before"]],
            text=[f"{ed['elements_before_dedup_hierarchy_nodes']:,}", f"{bibtex_stats['entries_before']:,}"],
            textposition="outside",
            marker_color=PALETTE["muted"],
        ),
        row=1, col=1,
    )
    fig.add_trace(
        go.Bar(
            name="After Dedup",
            x=["Full-Text Elements", "BibTeX Entries"],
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
            x=kind_df["Unique Count"][::-1],
            y=kind_df["Element Kind"][::-1],
            orientation="h",
            text=[f"{c:,} ({s:.1f}%)" for c, s in zip(kind_df["Unique Count"][::-1], kind_df["Share (%)"][::-1])],
            textposition="outside",
            marker_color=PALETTE["secondary"],
            showlegend=False,
        ),
        row=1, col=2,
    )
    fig.update_yaxes(type="log", title_text="Count (log scale)", row=1, col=1)
    fig.update_xaxes(title_text="Unique Element Count", range=[0, 2200000], row=1, col=2)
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

### 3.4 BibTeX Quality, Entry Types & Source Styles

Because Milestone 3 relies on standardized BibTeX fields (`title`, `authors`, `year`, `doi`, `journal`, `url`) for reference matching, field completeness is a critical quality indicator.

```{code-cell} ipython3
:tags: [remove-input]

cov = bibtex_stats["column_coverage_pct"]
types_top = list(bibtex_stats["entry_types"].items())[:7]
styles = bibtex_stats["bibliography_styles"]

if HAS_PLOTLY:
    fig = make_subplots(
        rows=1, cols=3,
        subplot_titles=(
            "BibTeX Field Coverage (%)",
            "Top 7 BibTeX Entry Types",
            "Source Bibliography Styles",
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
    fig.update_yaxes(range=[0, 112], title_text="Coverage (%)", row=1, col=1)
    fig.update_yaxes(title_text="Entries", row=1, col=2)
    fig.update_yaxes(title_text="Raw Entries", row=1, col=3)
    fig.update_layout(
        height=400,
        showlegend=False,
        template="plotly_white",
        margin=dict(t=60, b=70, l=50, r=30),
    )
    fig.show()
else:
    display(pd.DataFrame(list(cov.items()), columns=["Field", "Coverage (%)"]))
```

High coverage on `year` (**98.83%**) and `authors` (**96.98%**) provides strong blocking and ranking signals for Milestone 3, whereas sparser `doi` (**28.00%**) and `url` (**34.34%**) coverage reflects the prevalence of unformatted `\bibitem` entries (`generic`: 275,474 raw entries vs. native `bibtex`/`biblatex`: 19,155 combined).

### 3.5 Sample Multi-Version Output Inspection

When `m2_sample_paper.json` is present, the cell below previews a concrete multi-version publication from our parsed corpus.

```{code-cell} ipython3
:tags: [remove-input]

if sample_paper:
    s = sample_paper["summary"]
    print(
        f"Sample Paper: {sample_paper['arxiv_id']} | "
        f"Versions: {s.get('parsed_versions')}/{s.get('total_versions')} | "
        f"Hierarchy Nodes: {s.get('hierarchy_nodes_total')} -> Unique Elements: {s.get('unique_elements')} "
        f"(-{s.get('dedup_reduction_pct')}%) | Max Tree Depth: {s.get('max_tree_depth')} | "
        f"BibTeX Entries: {s.get('bibtex_entries')}"
    )
    elem_preview = pd.DataFrame(sample_paper.get("elements_sample", [])[:8])
    if not elem_preview.empty:
        if "content" in elem_preview.columns:
            elem_preview["content"] = elem_preview["content"].astype(str).str.slice(0, 110)
        display(elem_preview)
else:
    print("Note: Place `m2_sample_paper.json` in `data/02_parsing/` to render a live multi-version sample preview.")
```

## 4. Parser Performance & Resource Benchmark

Per the benchmark specification, runtime and memory measurements are evaluated on **Google Colab (CPU-only)** across both stages (`parse_corpus.py` and `build_bibtex.py`), recording end-to-end wall time, average time per publication, peak RSS RAM, and final output storage footprint.

```{code-cell} ipython3
:tags: [remove-input]

# Storage table (always available from parsing_stats.json)
storage_files = parsing_stats["storage"]["files_bytes"]
storage_rows = [
    {
        "Output File": fname,
        "Size (Bytes)": f"{sz:,}",
        "Size (MB)": round(sz / (1024 * 1024), 2),
    }
    for fname, sz in storage_files.items()
]
storage_rows.append(
    {
        "Output File": "Total Milestone 2 Output",
        "Size (Bytes)": f"{parsing_stats['storage']['total_bytes']:,}",
        "Size (MB)": parsing_stats["storage"]["total_mb"],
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
        f"Benchmark Environment: {'Google Colab' if env.get('is_colab') else 'Local'} | "
        f"CPU: {env.get('cpu_model')} ({env.get('cpu_count')} vCPU) | "
        f"RAM: {env.get('total_ram_gb')} GB | Python {env.get('python_version')}"
    )
    stage_rows = [
        {
            "Stage": st["phase"],
            "Wall Time (s)": st["wall_seconds"],
            "Avg Time / Paper (s)": round(st["wall_seconds"] / max(e2e["num_publications"], 1), 4),
            "Peak RAM (MB)": st["peak_rss_mb"],
            "Avg RAM (MB)": st["avg_rss_mb"],
            "Exit Code": st["exit_code"],
        }
        for st in m2_benchmark["stages"]
    ]
    stage_rows.append(
        {
            "Stage": "End-to-End Total",
            "Wall Time (s)": e2e["total_wall_seconds"],
            "Avg Time / Paper (s)": e2e["seconds_per_publication"],
            "Peak RAM (MB)": e2e["overall_peak_rss_mb"],
            "Avg RAM (MB)": "-",
            "Exit Code": 0,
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
            title="Process-Tree Memory Footprint Over Time (Google Colab CPU-only)",
            xaxis_title="Elapsed Time Within Stage (seconds)",
            yaxis_title="Process-Tree RSS (MB)",
            template="plotly_white",
            height=380,
        )
        fig.show()
else:
    bib_perf = bibtex_stats["performance"]
    fallback_df = pd.DataFrame(
        [
            {
                "Stage": "parse_corpus.py",
                "Environment": "Pending Colab CPU-only run",
                "Wall Time (s)": "TBD (run colab_m2_benchmark.py)",
                "Avg Time / Paper (s)": "TBD",
                "Peak RAM (MB)": "TBD",
            },
            {
                "Stage": "build_bibtex.py",
                "Environment": "Local measurement (from bibtex_stats.json)",
                "Wall Time (s)": bib_perf["wall_seconds"],
                "Avg Time / Paper (s)": bib_perf["seconds_per_publication"],
                "Peak RAM (MB)": bib_perf["max_rss_mb"],
            },
        ]
    )
    display(fallback_df.style.hide(axis="index"))
```

## 5. Challenges & Key Takeaways

- **Unclosed Math Delimiters & Regex Backtracking**: Early profiling on 5,000 papers revealed multi-hour stalls caused by catastrophic regex backtracking on malformed or unclosed `$` delimiters during text cleaning and sentence splitting. Replacing nested backtracking patterns with linear-time scanning reduced runtime to production scale.
- **Heterogeneous Bibliography Formats**: Over 72% of raw bibliography items (`275,474` out of `379,912`) originated from free-form `\bibitem` entries rather than structured `.bib` files, requiring multi-style parsers (`generic`, `bibinfo`, `bibtex`, `biblatex`, `structured`) and careful key disambiguation (`5,868` renamed keys).
- **Source Unavailability**: All **391** zero-coverage publications stem from upstream PDF-only submissions (`564` versions marked `source_unavailable`) rather than parser crashes, confirming pipeline robustness across valid LaTeX archives.
