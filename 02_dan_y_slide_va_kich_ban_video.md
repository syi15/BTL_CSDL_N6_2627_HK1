# DÀN Ý SLIDE POWERPOINT & KỊCH BẢN VIDEO THUYẾT TRÌNH (~15 PHÚT)

> **Đề tài:** Thiết kế và Cài đặt Cơ sở dữ liệu Nền tảng Đặt đồ ăn (Nhóm 06 — Lớp hành chính `TI3801`, Lớp học phần `2627.K1.CSDL_05`)
> **Giảng viên hướng dẫn:** Cô Phạm Thị Kim Hoa
> **Mạch logic theo hướng dẫn:** Bối cảnh, Nguồn → Quy tắc nghiệp vụ → ERD khái niệm (Draw.io) → Ánh xạ quan hệ → Phụ thuộc hàm → Chuẩn hóa → Đại số quan hệ & SQL (pgAdmin 4 / PostgreSQL) → Toàn vẹn & Giao dịch → Thiết kế vật lý, Chỉ mục → Kho dữ liệu, OLAP → NoSQL, Big Data → Tự đánh giá, Phản biện.
> **Số liệu đã kiểm chứng thực tế trên PostgreSQL 19.0:** xem log tại `docs/pg_logs/` và báo cáo [F_Nhóm 6 (1)-Nền tảng đặt đồ ăn_.docx](F_Nh%C3%B3m%206%20(1)-N%E1%BB%81n%20t%E1%BA%A3ng%20%C4%91%E1%BA%B7t%20%C4%91%E1%BB%93%20%C4%83n_.docx).
> **Bản lời thoại đọc nguyên văn từng chữ khi quay video:** xem **[04_script_doc_day_du_video.md](04_script_doc_day_du_video.md)**.

---

## BẢNG PHÂN CÔNG THỜI LƯỢNG (ĐƯA LÊN SLIDE 1 — BÌA / MỤC LỤC)

| Phần | Thành viên (MSV — Lớp) | Slide phụ trách | Nội dung chính | Mốc thời gian | Thời lượng |
|---|---|---|---|---|---|
| **Phần 1** | **Nguyễn Việt Cường** (`A52347` — `TI3801`) | Slide 1 – 4 | Bối cảnh, 5 nguồn (N1–N5), 20 Quy tắc nghiệp vụ & ERD mức khái niệm (Draw.io) | **00:00 – 03:45** | 3 phút 45 giây |
| **Phần 2** | **Nguyễn Xuân Thành Trung** (`A52455` — `TI3801`) | Slide 5 – 7 | Ánh xạ ERD → 11 Quan hệ, Phụ thuộc hàm, Chuẩn hóa 3NF/BCNF & Phi chuẩn hóa | **03:45 – 07:30** | 3 phút 45 giây |
| **Phần 3** | **Hoàng Gia Huy** (`A52542` — `TI3801`) | Slide 8 – 11 | DDL 6 ràng buộc, 10/10 Test, Trigger/Partial Index, Giao dịch ACID, Đại số quan hệ & 19 SQL | **07:30 – 11:30** | 4 phút 00 giây |
| **Phần 4** | **Tống Đức Nguyên** (`A53619` — `TI3801`) | Slide 12 – 15 | Thiết kế vật lý, Benchmark 100k đơn (ms thật), Star Schema & 6 OLAP, NoSQL/Big Data, Tự đánh giá | **11:30 – 15:00** | 3 phút 30 giây |

> **Quy tắc quay video:** Mỗi bạn **tự giới thiệu họ tên** ngay khi bắt đầu phần của mình, bật con trỏ chuột/laser highlight đúng vị trí đang nói, đọc theo bản [04_script_doc_day_du_video.md](04_script_doc_day_du_video.md). Tổng mục tiêu ~**14:30 – 15:15** (cắt khoảng trống khi dựng video nếu dư).

---

## CẤU TRÚC CHI TIẾT 15 SLIDE

### PHẦN 1: NGUYỄN VIỆT CƯỜNG (`00:00 – 03:45`)

#### Slide 1: Bìa & Phân công thời gian (`00:00 – 00:40`)
- **Hiển thị trên slide:**
  - Logo `docs/TLU.png`, `TRƯỜNG ĐẠI HỌC THĂNG LONG` / `KHOA CÔNG NGHỆ THÔNG TIN`.
  - Tiêu đề: **BÁO CÁO BÀI TẬP LỚN — CƠ SỞ DỮ LIỆU: NỀN TẢNG ĐẶT ĐỒ ĂN**.
  - GVHD: **Cô Phạm Thị Kim Hoa** | Nhóm **06** (`TI3801` — `2627.K1.CSDL_05`).
  - Bảng phân công 4 thành viên kèm **mốc thời gian** (`00:00–03:45`, `03:45–07:30`, `07:30–11:30`, `11:30–15:00`).
- **Tài nguyên:** `docs/TLU.png`.

#### Slide 2: Bối cảnh bài toán, Phạm vi, Ranh giới & 5 Nguồn N1–N5 (`00:40 – 01:30`)
- **Hiển thị trên slide:**
  - Sơ đồ luồng 4 tác nhân (`Khách hàng` ↔ `Nhà hàng` ↔ `Tài xế` ↔ `Vận hành nền tảng`) qua **5 khâu nghiệp vụ liên hoàn**.
  - **Ranh giới rõ ràng (Out of scope):** không lưu thẻ ngân hàng trực tiếp (chỉ lưu mã giao dịch tham chiếu); không lưu GPS từng giây; chỉ lưu URL ảnh.
  - **5 Nguồn yêu cầu:** `N1` (luồng GrabFood/ShopeeFood), `N2` (quy định đối tác quán & tài xế), `N3` (khảo sát khách hàng/chủ quán), `N4` (quy chuẩn thanh toán & khuyến mãi), `N5` (đề cương BTL `FIT1203`).

#### Slide 3: 20 Quy tắc nghiệp vụ (`QT-01..QT-20`) & Giải quyết 3 mâu thuẫn (`01:30 – 02:30`)
- **Hiển thị trên slide:**
  - 4 nhóm quy tắc:
    1. Tài khoản & Vai trò (`QT-01..04`)
    2. Thực đơn phân cấp đệ quy (`QT-05..08`)
    3. Đơn hàng, Khuyến mãi & Giao nhận (`QT-09..16`)
    4. Thanh toán & Đánh giá (`QT-17..20`)
  - Hộp nổi bật **3 mâu thuẫn đã giải quyết khi tích hợp 4 khung nhìn:**
    - Đặt nhiều quán vs. 1 tài xế giao → **1 đơn = 1 nhà hàng (`QT-09`)**.
    - Đổi giá món vs. hóa đơn lịch sử → **lưu cứng `don_gia_dat` (`QT-08`)**.
    - Một người kiêm nhiều vai trò → **tách bảng cha `NGUOI_DUNG` (`QT-01..04`)**.

#### Slide 4: Sơ đồ ERD mức khái niệm (`02:30 – 03:45`)
- **Hiển thị trên slide:**
  - Chèn ảnh nét **`erd_so_do_3_1.png`** toàn khung (có thể quay trực tiếp giao diện **Draw.io** `erd_so_do_3_1.drawio` rồi zoom vào từng cụm!).
  - 4 vòng khoanh chú thích:
    - `NGUOI_DUNG` (`1–0..1` `KHACH_HANG`, `1–0..1` `TAI_XE`, `1–0..N` `NHA_HANG`).
    - `DANH_MUC_MON` đệ quy `cha (0..1)` – `con (0..N)` (**QT-05**).
    - Liên kết M:N `gồm` giữa `DON_HANG (1..N)` – `MON_AN (0..N)` kèm `so_luong, don_gia_dat, ghi_chu_mon, /thanh_tien` (**QT-08, QT-10**).
    - `DON_HANG` (`1–1` `THANH_TOAN`, `1–0..1` `DANH_GIA`, `0..N–0..1` `KHUYEN_MAI`).
  - Nhắc rõ: *chưa chứa khóa ngoại (đúng chuẩn mức khái niệm)*.

---

### PHẦN 2: NGUYỄN XUÂN THÀNH TRUNG (`03:45 – 07:30`)

#### Slide 5: Ánh xạ ERD sang Lược đồ quan hệ (11 bảng) (`03:45 – 05:05`)
- **Hiển thị trên slide:**
  - 5 quy tắc ánh xạ + hành vi `ON DELETE`:
    - Thực thể mạnh → **10 quan hệ** giữ nguyên PK.
    - `1:0..1` & `1:1` → đặt FK + `UNIQUE` (`CASCADE`).
    - `1:0..N` → FK phía `N` (`RESTRICT` bảo vệ lịch sử đơn/món, `CASCADE` cho `MON_AN` theo `NHA_HANG`, `SET NULL` cho `ma_tai_xe`/`ma_khuyen_mai`).
    - Đệ quy `DANH_MUC_MON` → `ma_danh_muc_cha` tự tham chiếu (`ON DELETE SET NULL`).
    - M:N `DON_HANG–MON_AN` → `CHI_TIET_DON_HANG(PK: ma_don_hang, ma_mon)`.
  - **Điểm nhấn:** `UNIQUE(ma_don_hang, ma_khach_hang)` trên `DON_HANG` + FK phức hợp trên `DANH_GIA` khóa cứng **QT-19**.

#### Slide 6: Phụ thuộc hàm (FDs), Khóa dự tuyển & Chuẩn hóa 3NF/BCNF (`05:05 – 06:25`)
- **Hiển thị trên slide:**
  - Bảng rút gọn 4 quan hệ tiêu biểu (đại diện cho cả 11 quan hệ):
    - `NGUOI_DUNG`: 3 khóa dự tuyển (`ma_nguoi_dung`, `email`, `so_dien_thoai`) → **BCNF/3NF**.
    - `CHI_TIET_DON_HANG`: `(ma_don_hang, ma_mon) -> so_luong, don_gia_dat, ghi_chu_mon, thanh_tien` → đạt **2NF & 3NF** (không phụ thuộc bộ phận hay bắc cầu).
    - `DON_HANG`: `ma_don_hang -> ...` → **3NF**.
    - `DANH_GIA`: `ma_danh_gia`, `ma_don_hang` → **BCNF/3NF** nội bộ bảng.
  - Kết luận: **11/11 bảng đạt 3NF** (10/11 đạt BCNF xét nội bộ), **không cần phép tách bổ sung**.

#### Slide 7: Giải trình 4 điểm lưu vết & Phi chuẩn hóa có kiểm soát (`06:25 – 07:30`)
- **Hiển thị trên slide:**
  1. `CHI_TIET_DON_HANG.don_gia_dat`: Ảnh chụp giá tại thời điểm đặt (**QT-08**), không phụ thuộc mỗi `ma_mon`.
  2. `CHI_TIET_DON_HANG.thanh_tien`: `GENERATED ALWAYS AS (so_luong * don_gia_dat) STORED` → luôn nhất quán 100%.
  3. `DON_HANG.tong_tien`: Phi chuẩn hóa có kiểm soát giúp tra cứu 100.000 đơn không phải `JOIN` 300.000 dòng chi tiết.
  4. `DANH_GIA.ma_khach_hang`: Kết hợp FK phức hợp để ép cứng **QT-19** ở tầng DDL.

---

### PHẦN 3: HOÀNG GIA HUY (`07:30 – 11:30`) — *TRỌNG TÂM*

#### Slide 8: Cài đặt DDL (`01_ddl.sql`), Dữ liệu mẫu (`02_seed_data.sql`) & 10/10 Test ràng buộc (`07:30 – 08:35`)
- **Hiển thị trên slide:**
  - Trích đoạn `CREATE TABLE don_hang` minh họa đủ **6 loại ràng buộc**: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.
  - Dữ liệu mẫu (`02_seed_data.sql`): `DON_HANG` (**32**), `MON_AN` (**36**), `CHI_TIET_DON_HANG` (**55**), `THANH_TOAN` (**32**), `NGUOI_DUNG` (**35**) — **32/32 đơn khớp tuyệt đối `tong_tien`** và `VIP50K = 3`.
  - Ảnh/log **`docs/pg_logs/03_constraint_tests.txt`**: **10/10 ca kiểm thử PASS** (`23505`, `23503`, `23502`, `23514`, `DF` subtransaction `P9999`, `P0001` từ trigger).

#### Slide 9: Toàn vẹn liên bảng (Partial Index & 3 Trigger) & Giao dịch ACID (Q19) (`08:35 – 09:30`)
- **Hiển thị trên slide:**
  - `uq_tai_xe_dang_giao`: Partial Unique Index `WHERE trang_thai_don = 'DangGiao'` (**QT-15**).
  - 3 Trigger PL/pgSQL: `trg_ctdh_kiem_tra_nha_hang` (**QT-09**), `trg_dh_kiem_tra_trang_thai` (**QT-13, QT-14** — kiểm tra cả `SanSang`), `trg_dg_kiem_tra_hoan_thanh` (**QT-19**).
  - Sơ đồ **Giao dịch ACID `Q19`**: `BEGIN` → `DO $$` → `INSERT don_hang` → `INSERT chi_tiet_don_hang` → `UPDATE khuyen_mai` + kiểm tra `GET DIAGNOSTICS ROW_COUNT` → `INSERT thanh_toan` → `COMMIT / ROLLBACK`.

#### Slide 10: Đại số quan hệ & SQL — Nhóm cơ bản (Q1, Q4, Q6) (`09:30 – 10:30`)
- **Hiển thị trên slide:** 3 cặp **SQL ↔ Đại số quan hệ** + số dòng thật từ `docs/pg_logs/04_queries.txt`:
  - **Q1 (Chọn `σ` + Chiếu `π`):** đơn hàng của khách 1, mới nhất → **3 dòng**.
  - **Q4 (Nối `⋈` + Gộp nhóm `γ` + `HAVING`):** doanh thu nhà hàng `HoanThanh >= 200.000đ` → **8 dòng** (dẫn đầu: Pizza 4Ps Mini `880.000đ`).
  - **Q6 (Nối ngoài trái `⟕`):** điểm TB & lượt đánh giá từng quán (giữ cả Bánh Mì Hội An Phố có 0 đánh giá) → **9 dòng**.

#### Slide 11: Đại số quan hệ & SQL — Nhóm nâng cao (Q8, Q18, Q3, Q5) (`10:30 – 11:30`)
- **Hiển thị trên slide:**
  - **Q8 (Phép hiệu `−` / `NOT EXISTS`):** tài xế `SanSang` chưa có đơn `DangGiao` → **4 dòng**.
  - **Q18 (Phép chia `÷` / phủ định kép `NOT EXISTS`):** nhà hàng mở cửa mà **tất cả** món đều `ConMon` → **7 dòng**.
  - **Q3 (Đệ quy `WITH RECURSIVE`):** duyệt cây `DANH_MUC_MON` 3 cấp → **12 dòng**.
  - **Q5 (Subquery + `DENSE_RANK()`):** top 5 món bán chạy → **5 dòng** (top 1: Mì cay hải sản cấp độ 2 — 5 phần).
  - *(Nhắc ngắn: tổng bộ `04_queries.sql` gồm **19 câu** Q1–Q19, vượt yêu cầu tối thiểu 15 câu).*

---

### PHẦN 4: TỐNG ĐỨC NGUYÊN (`11:30 – 15:00`)

#### Slide 12: Thiết kế vật lý, Chỉ mục B-Tree (100k đơn — Số đo thật) & Sao lưu (`11:30 – 12:35`)
- **Hiển thị trên slide:**
  - 4 chỉ mục B-Tree trong `05_indexes_benchmark.sql`: `idx_don_hang_khach_tg`, `idx_don_hang_nha_hang_tt`, `idx_mon_an_nh_dm_tt`, `idx_ctdh_ma_mon`.
  - **Bảng 6.1 (số đo thực tế PostgreSQL 19.0, 100.000 đơn & 300.000 chi tiết):**
    - Đọc 1 (lịch sử đơn khách 2500): `1,823 ms` (`288 buffers`) → **`0,084 ms`** (`13 buffers`) — **nhanh gấp 21,7×**.
    - Đọc 2 (lọc món quán 120, danh mục 5): `0,964 ms` (`133 buffers`) → **`0,039 ms`** (`3 buffers`) — **nhanh gấp 24,7×**.
    - Ghi `INSERT`: `1,701 ms` (chưa cache trigger) → `0,334 ms` (đã cache plan trigger).
    - Ghi `UPDATE`: `0,390 ms` (`82 buffers`) → `0,139 ms` (`18 buffers`).
  - Sao lưu & phục hồi: `pg_dump` hàng ngày + `pg_basebackup` & WAL Archiving (PITR).

#### Slide 13: Kho dữ liệu Lược đồ sao (`dw`) & 6 truy vấn OLAP (`12:35 – 13:30`)
- **Hiển thị trên slide:**
  - `Sơ đồ 7.1`: `FACT_CHI_TIET_DAT_MON` (độ mịn: từng dòng chi tiết món; measures: `so_luong, don_gia_dat, doanh_thu_mon, phi_giao_phan_bo, tien_giam_phan_bo, doanh_thu_thuan`) + **6 bảng chiều**.
  - Chọn **Star Schema** thay vì Snowflake (làm phẳng danh mục cha–con vào `DIM_MON_AN`).
  - **Kết quả thực tế 6 câu OLAP (`06_star_schema_dw.sql`):**
    - `OLAP 1` (`ROLLUP`): 25 đơn, `3.359.000đ` gộp − `406.600đ` giảm = **`2.952.400đ` thuần**.
    - `OLAP 2` (`CUBE`): **6 quận Hà Nội** × danh mục cha (23 dòng).
    - `OLAP 3` (`GROUPING SETS + RANK()`), `OLAP 4` (`17` đơn có mã vs `8` đơn không mã — dùng `dim_khuyen_mai`), `OLAP 5` (ngày thường/cuối tuần), `OLAP 6` (hiệu suất tài xế theo loại xe — dùng `dim_tai_xe`).

#### Slide 14: So sánh 7 tiêu chí, NoSQL (MongoDB) & Big Data (`13:30 – 14:20`)
- **Hiển thị trên slide:**
  - Tóm tắt 7 tiêu chí → chọn **PostgreSQL** vì cấu trúc chặt chẽ, bắt buộc **ACID** (thanh toán, trừ lượt KM, khóa 1 tài xế/1 đơn), quy mô thử tải (~108 MB ước lượng đầy đủ / ~53 MB bản sinh gọn chưa có thanh toán & đánh giá) chạy mượt trên 1 server, 0đ bản quyền.
  - Mẫu document MongoDB `orders` (nhúng `chi_tiet_mon`, `thanh_toan`): đọc nhanh 1 đơn không cần `JOIN` nhưng khó ràng buộc liên bảng & đồng bộ giá/tên quán.
  - **Trade-off & Big Data:** lên hàng chục triệu đơn/ngày → cần Partitioning theo tháng, Sharding hoặc đẩy dữ liệu phân tích sang Data Lake / ClickHouse / BigQuery, và tách log GPS/giỏ hàng tạm sang NoSQL/Redis.

#### Slide 15: Tự đánh giá, Phản biện & Lời cảm ơn (`14:20 – 15:00`)
- **Hiển thị trên slide:**
  - **Đạt được (M1–M4):** 20 QT → ERD 11 bảng 3NF/BCNF; DDL 6 ràng buộc + **10/10 test PASS**; **19 truy vấn SQL**; Benchmark **100k đơn (0,084 ms & 0,039 ms)**; Star Schema + **6 OLAP** + so sánh MongoDB.
  - **Hạn chế & Hướng mở rộng:** chưa tích hợp API cổng thanh toán thật & GPS real-time; khi đưa vào sản xuất sẽ bổ sung trigger tự động tính lại `tong_tien` và giao diện Web/Mobile.
  - Công cụ hỗ trợ: PostgreSQL 19, pgAdmin 4, Draw.io, Microsoft Word, Python/AI hỗ trợ rà soát.
