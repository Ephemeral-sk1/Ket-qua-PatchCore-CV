# Kết quả & Trọng số mô hình PatchCore qua 4 cách chia quỹ đạo (`A_67`, `B_12`, `C_34`, `D_56`)

Repository này lưu trữ đầu ra trực quan (ảnh kết quả / bản đồ bất thường) và trọng số mô hình (`weights/lightning/model.ckpt`, backbone `ResNet18`, thư viện Anomalib) cho 4 cách chia quỹ đạo được báo cáo trong **Mục 3.4, 3.5 và 3.6** của **Báo cáo Đồ án Cơ sở — Chủ đề 17: Phát hiện dữ liệu bất thường và đánh giá độ tin cậy của hệ thống thị giác UAV** (Thái Kinh Bang, MSSV: 2410200).

## Liên kết các repository cùng đồ án
- **Mã nguồn, bảng số liệu & hình ảnh báo cáo:** [Du-lieu-ket-qua-do-an](https://github.com/Ephemeral-sk1/Du-lieu-ket-qua-do-an)
- **Bộ dữ liệu 1.600 ảnh MidAir_Split:** [Du-lieu-MidAir-Split](https://github.com/Ephemeral-sk1/Du-lieu-MidAir-Split)
- **Kết quả & trọng số mô hình PatchCore (4 cách chia CV):** [Ket-qua-PatchCore-CV](https://github.com/Ephemeral-sk1/Ket-qua-PatchCore-CV) *(repo này)*

## Cấu trúc thư mục

| Thư mục | Quỹ đạo sunny huấn luyện | Quỹ đạo sunny giữ lại | Nội dung |
|---|---|---|---|
| `midair_cv_A_67/v0/` | `sunny1, 2, 3, 4, 5` | `sunny6, 7` *(cách chia gốc)* | `images/` (1.100 ảnh) + `weights/lightning/model.ckpt` |
| `midair_cv_B_12/v0/` | `sunny3, 4, 5, 6, 7` | `sunny1, 2` | `images/` (1.100 ảnh) + `weights/lightning/model.ckpt` |
| `midair_cv_C_34/v0/` | `sunny1, 2, 5, 6, 7` | `sunny3, 4` | `images/` (1.100 ảnh) + `weights/lightning/model.ckpt` |
| `midair_cv_D_56/v0/` | `sunny1, 2, 3, 4, 7` | `sunny5, 6` | `images/` (1.100 ảnh) + `weights/lightning/model.ckpt` |

File trọng số `midair_cv_A_67/v0/weights/lightning/model.ckpt` được sử dụng trực tiếp cho thí nghiệm đối chứng bất thường nhân tạo (`doichung.py`, Mục 3.5) và phân tích theo patch (`anomaly_map.py`, Mục 3.6).
