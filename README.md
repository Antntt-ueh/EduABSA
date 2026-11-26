# EduABSA – Khai thác phản hồi học viên bằng phân tích cảm xúc theo khía cạnh (ABSA)

Mã nguồn và kết quả của đề tài 08 (Chuyên đề ngoại khóa). Lần chạy báo cáo, nguồn của mọi số liệu trong bài: **20261122T022829200130Z**.

| Tệp | Nội dung |
|---|---|
| `EduABSA_A.ipynb` | Notebook thực nghiệm chính (Colab, GPU T4): dữ liệu, EDA, kiểm tra leakage, baseline TF-IDF + LR, XLM-R cho ACD/ACSA/BIO, liên kết khía cạnh–ý kiến, đánh giá trên test. Đã chạy, giữ output và nhận xét kết quả. |
| `EduABSA_BoSung.ipynb` | Nạp lại mô hình đã lưu, không huấn luyện lại: F1 train trên toàn bộ tập train, kiểm tra subword/cắt cụt, tỷ lệ chê qua chuỗi ACD → ACSA → `ADDENDUM.json`. |
| `ADDENDUM.json` | Kết quả của notebook bổ sung (Bảng 5.4, Mục 4.1.2, Bảng 5.10). |
| `EduABSA_A_ketqua_20261122T022829200130Z.zip` | `RESULTS.json`, các tệp dự đoán trên test, hình do notebook vẽ. |
| `PhanTich_scripts.zip` | Script phân tích, vẽ hình và tính Business Case từ tệp kết quả (Bảng A.1 của báo cáo), kèm hướng dẫn chạy trong `README.md` của gói. |
| `eduai-demo.zip` | Mã nguồn ứng dụng thử nghiệm (FastAPI). |
| `EduAI_Demo_Colab.ipynb` | Chạy demo trên Colab với ba mô hình của lần chạy báo cáo; kiểm tra khớp kết quả trước khi mở (ACSA 100%, ACD 98% trên 150 review test). Địa chỉ demo `https://edu.antntt.com` chỉ hoạt động khi notebook đang chạy. |

Trọng số mô hình (`acd.pt`, `acsa.pt`, `bio.pt`, khoảng 3,3 GB) không đưa lên vì dung lượng.

**Dữ liệu:** EduRABSA v2.1 (Hua et al., 2026), https://doi.org/10.5281/zenodo.18500517, giấy phép CC BY-NC-SA 4.0, chỉ dùng cho nghiên cứu, phi thương mại.
