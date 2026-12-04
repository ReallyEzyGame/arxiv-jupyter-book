# Jupyter Book — Xây dựng Kho ngữ liệu toàn văn arXiv & Ghép nối tài liệu tham khảo

**Báo cáo trực tuyến (GitHub Pages):** [https://reallyezygame.github.io/arxiv-jupyter-book/](https://reallyezygame.github.io/arxiv-jupyter-book/)  
**Kho mã nguồn đồ án:** [https://github.com/Thuan54/arxiv-citation](https://github.com/Thuan54/arxiv-citation)  
**Công cụ biên dịch:** Jupyter Book v2 (`mystmd` / `myst.yml`) — toàn bộ bảng số liệu và biểu đồ tương tác Plotly được sinh tự động trong lúc biên dịch từ các khối `{code-cell} ipython3`.

## Thành viên nhóm

| MSSV | Họ và tên |
| :--- | :--- |
| `19120012` | Đào Anh Hào |
| `24120409` | Lê Thanh Phong |
| `24120459` | Huỳnh Minh Thuận |

---

## 1. Cấu trúc thư mục sách

```text
arxiv-jupyter-book/
├── myst.yml                     # Cấu hình mục lục (TOC) và giao diện Jupyter Book v2
├── intro.md                     # Trang giới thiệu tổng quan đồ án
├── milestone1_crawling.md       # Báo cáo Milestone 1: Thu thập dữ liệu (Crawling)
├── milestone2_parsing.md        # Báo cáo Milestone 2: Phân tích cú pháp (Parsing — 3 thành viên)
├── milestone3_matching.md       # Báo cáo Milestone 3: Ghép nối tài liệu tham khảo (Matching)
├── data/                        # Các tệp thống kê nhẹ (eval_report.json, phase6_evaluation.json, ...)
├── .gitignore                   # Bỏ qua _build/ và môi trường ảo
└── README.md                    # Hướng dẫn chạy local và deploy lên GitHub Pages
```

---

## 2. Cài đặt môi trường trên Local

Yêu cầu **Python 3.10+** và **Node.js 18+** (dùng bởi engine `mystmd` của Jupyter Book v2).

```bash
# 1. Clone repository sách
git clone https://github.com/ReallyEzyGame/arxiv-jupyter-book.git
cd arxiv-jupyter-book

# 2. Tạo và kích hoạt môi trường ảo
python3 -m venv .venv
source .venv/bin/activate  # Trên Windows PowerShell: .venv\Scripts\Activate.ps1

# 3. Cài đặt Jupyter Book v2 cùng các thư viện vẽ biểu đồ bắt buộc
pip install -U pip
pip install -r requirements.txt
```

> **Lưu ý:** Cần cài đủ `plotly` và `nbformat` trong đúng môi trường ảo đang chạy `jupyter-book`; nếu thiếu một trong hai gói này, các biểu đồ tương tác sẽ không hiển thị khi build.

---

## 3. Chạy xem trước trên Local (Live Preview)

Để mở máy chủ nội bộ và xem trực tiếp trên trình duyệt (tự động reload khi sửa tệp `.md`), dùng lệnh `start` kèm cờ `--execute`:

```bash
jupyter-book start --execute
```

Sau khi chạy, mở đường dẫn hiển thị trên terminal (mặc định `http://localhost:3000`).

- **Xóa cache thực thi cũ** khi bạn vừa sửa số liệu hoặc mã nguồn trong các `{code-cell}`:

```bash
rm -rf _build/execute && jupyter-book start --execute
```

> **Lưu ý quan trọng:** Không dùng `jupyter-book build --html` để xem trực tiếp trên trình duyệt vì lệnh `build` chỉ sinh tệp tĩnh vào `_build/html` rồi thoát luôn, không giữ server chạy nền. Ngoài ra, luôn chạy lệnh bên trong thư mục riêng của repo book (không đặt chung thư mục dữ liệu thô hàng GB) để tránh quá tải bộ nhớ khi MyST quét tệp.

---

## 4. Build và Host lên GitHub Pages (`github.io`)

### Bước 1 — Build bản HTML tĩnh với `BASE_URL`

Do trang web được host dưới đường dẫn con `/arxiv-jupyter-book/`, bắt buộc truyền biến môi trường `BASE_URL` khi build để đường dẫn CSS, JS và các chương không bị lỗi 404:

```bash
rm -rf _build/html _build/execute
BASE_URL="/arxiv-jupyter-book" jupyter-book build --html --execute
```

*(Trên Windows PowerShell, thay dòng thứ 2 bằng:)*

```powershell
$env:BASE_URL="/arxiv-jupyter-book"; jupyter-book build --html --execute
```

### Bước 2 — Đẩy bản build lên nhánh `gh-pages` bằng `ghp-import`

Cờ `-n` tự tạo tệp `.nojekyll` để GitHub Pages không ẩn các thư mục bắt đầu bằng dấu gạch dưới (`_static/`, `_build/`):

```bash
ghp-import -n -p -f _build/html
```

### Bước 3 — Cấu hình GitHub Pages (chỉ cần làm lần đầu)

1. Mở repository trên GitHub → chọn **Settings** → **Pages**.
2. Ở mục **Build and deployment**, chọn:
   - **Source:** `Deploy from a branch`
   - **Branch:** `gh-pages` — thư mục `/ (root)` → nhấn **Save**.
3. Đợi khoảng 1–2 phút và truy cập [https://reallyezygame.github.io/arxiv-jupyter-book/](https://reallyezygame.github.io/arxiv-jupyter-book/).
