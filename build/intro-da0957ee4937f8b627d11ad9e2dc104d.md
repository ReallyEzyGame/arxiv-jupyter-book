---
title: "Xây dựng Kho ngữ liệu toàn văn arXiv & Ghép nối tài liệu tham khảo"
short_title: "Giới thiệu"
---

# Xây dựng Kho ngữ liệu toàn văn arXiv & Ghép nối tài liệu tham khảo

:::{note}
**Phiên bản tài liệu:** 3.0 (Hoàn thiện Milestone 1 – 3)  
**Môn học:** Nhập môn Khoa học Dữ liệu — Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS)
:::

## Tổng quan & Mục tiêu đồ án

Cuốn Jupyter Book này trình bày trọn vẹn quy trình kỹ thuật dữ liệu (Data Engineering) và học máy (Machine Learning) đầu–cuối cho đồ án môn **Nhập môn Khoa học Dữ liệu**.

Trong khi nhiều nghiên cứu thư mục truyền thống trên **arXiv** chỉ khai thác siêu dữ liệu tóm tắt hoặc tệp PDF khó xử lý cấu trúc, đồ án này xây dựng kho dữ liệu có cấu trúc trực tiếp từ **mã nguồn toàn văn LaTeX** trên mọi phiên bản chỉnh sửa của từng bài báo.

Mục tiêu trọng tâm là chuyển hóa các bản tiền ấn phẩm (preprints) thô, phi cấu trúc từ khâu thu thập, phân tích cú pháp cây phân cấp đến xây dựng **Pipeline Ghép nối tài liệu tham khảo (Reference Matching)** hoàn toàn bằng học máy cổ điển, được đánh giá bằng chỉ số **Mean Reciprocal Rank @5 ($\text{MRR}@5$)**.

## Lộ trình & 3 Milestone của đồ án

Đồ án được triển khai tích lũy qua ba giai đoạn liên kết chặt chẽ:

- **Milestone 1 — Thu thập dữ liệu & Phân tích kho ngữ liệu (`Crawling`):**  
  Khám phá danh sách bài báo trong dải arXiv ID được giao, thu thập siêu dữ liệu bài báo và tài liệu tham khảo qua arXiv API và Semantic Scholar API, tải toàn bộ mã nguồn LaTeX của từng phiên bản (`v1` đến `vN`), lọc bỏ hình ảnh nhị phân ngay khi giải nén và đánh giá hiệu năng trên Google Colab (CPU-only).
- **Milestone 2 — Phân tích cú pháp phân cấp & Chuẩn hóa (`Parsing`):**  
  Gom đa tệp `.tex` đệ quy, phân tích thành cây cấu trúc phân cấp thống nhất (`elements` và `hierarchy`), chuẩn hóa văn bản cùng công thức toán học, chuyển đổi các chuỗi `\bibitem`/`.bib` thành bản ghi BibTeX chuẩn (`bibtex`) và khử trùng lặp hai mức xuyên phiên bản.
- **Milestone 3 — Ghép nối tài liệu tham khảo (`Matching`):**  
  Thiết kế và đánh giá pipeline học máy cổ điển (làm sạch, gán nhãn thủ công + tự động, xây dựng 36 đặc trưng cặp và 46 đặc trưng phân loại `has_match`, huấn luyện thang mô hình `B1/M3/M4/M5` kết hợp thuật toán gán tập thể Hungarian), đánh giá bằng $\text{MRR}@5$ và xuất bản bộ dữ liệu 6 bảng Parquet lên Hugging Face.

## Về bộ dữ liệu

Phân vùng được giao của nhóm gồm **15.000 bài báo arXiv** (nhóm 3 thành viên, mỗi thành viên **5.000 bài báo**). Khác với các tập dữ liệu ảnh chụp một thời điểm, kho ngữ liệu của nhóm lưu giữ đầy đủ lịch sử chỉnh sửa theo chiều dọc của bài báo:

- **Độ phủ đa phiên bản:** Mọi phiên bản hiện có (`v1`, `v2`, ..., `vN`) được theo dõi độc lập để ghi nhận sự thay đổi về siêu dữ liệu, cấu trúc văn bản và danh mục tài liệu tham khảo theo thời gian.
- **Mã nguồn toàn văn LaTeX:** Kho lưu trữ `.tar.gz` được giải nén vào các thư mục theo từng phiên bản (`data/raw/<arxiv_id>/v<k>/`) chỉ giữ lại `.tex`/`.bib` (giảm hơn 91% dung lượng so với bản gốc chứa hình ảnh).
- **Khả năng tái lập (Reproducibility):** Toàn bộ bảng thống kê và biểu đồ tương tác trong cuốn sách này được sinh tự động bằng mã Python trong quá trình biên dịch Jupyter Book.

## Thành viên nhóm & Phân công công việc

Đồ án được thực hiện bởi nhóm sinh viên **Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM**:

| MSSV | Họ và tên | Nhiệm vụ chính |
| :---: | :--- | :--- |
| `19120012` | **Đào Anh Hào** | Kiểm thử, chạy thực nghiệm trên Google Colab |
| `24120409` | **Lê Thanh Phong** | Xây dựng Jupyter Book, thuật toán ghép nối (Matching), kiểm thử & rà lỗi (QA) |
| `24120459` | **Huỳnh Minh Thuận** | Xây dựng Crawler, phân tích cú pháp bài báo (Parsing), khử trùng lặp (Deduplication) |

*(Lưu ý: Cập nhật bổ sung đầy đủ mã số sinh viên còn thiếu trong bảng trên trước khi xuất bản bản cuối.)*

## Cấu trúc cuốn sách

| Chương | Nội dung chính |
| :--- | :--- |
| **Giới thiệu** | Tổng quan mục tiêu, bộ dữ liệu và phân công nhóm |
| **Milestone 1 — Crawling** | Kiến trúc crawler đa luồng, thống kê kho nguồn 5.000 bài và benchmark Google Colab CPU-only |
| **Milestone 2 — Parsing** | Phân tích cây phân cấp LaTeX, chuẩn hóa BibTeX và khử trùng lặp 2 mức |
| **Milestone 3 — Matching** | Kỹ thuật đặc trưng, thang mô hình học máy cổ điển (`B1`–`M5`), đánh giá $\text{MRR}@5$ và xuất bản Hugging Face |
