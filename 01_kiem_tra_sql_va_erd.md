# BÁO CÁO KIỂM TRA SQL & ĐỐI CHIẾU TÍNH NHẤT QUÁN VỚI ERD

> **Phạm vi kiểm tra:** 6 tệp trong thư mục `sql/` (`01_ddl.sql` → `06_star_schema_dw.sql`), sơ đồ `erd_so_do_3_1.drawio` / `erd_so_do_3_1.png`, và đối chiếu với tài liệu báo cáo (`docs/F_Nhóm 6 (1)-Nền tảng đặt đồ ăn_.docx`).
> **Môi trường thực thi kiểm chứng:** Toàn bộ 6 tệp SQL đã được **chạy trực tiếp thành công 100% (`EXIT 0`) trên PostgreSQL 19.0** (`127.0.0.1:5433`, cụm thử nghiệm tạm độc lập, đã dọn dẹp sau khi chạy — không đụng đến dịch vụ `postgresql-x64-19` có mật khẩu trên cổng 5432). Log kết quả thật lưu tại thư mục [`docs/pg_logs/`](pg_logs/).

---

## 1. Đối chiếu ERD (`erd_so_do_3_1.drawio` / `.png`) với `sql/01_ddl.sql`

### 1.1. Bảng đối chiếu thực thể, thuộc tính và bản số liên kết

| STT | Thực thể trên ERD | Quan hệ trong `01_ddl.sql` | Khớp thuộc tính & khóa | Khớp bản số / Liên kết | Ghi chú |
|---|---|---|---|---|---|
| 1 | `NGUOI_DUNG` | `nguoi_dung` | Khớp 100% (`PK ma_nguoi_dung`, `UQ email, so_dien_thoai`, `ho_ten`, `mat_khau_hash`, `vai_tro`, `ngay_tao`) | 1–(0..1) `KHACH_HANG`, 1–(0..N) `NHA_HANG`, 1–(0..1) `TAI_XE` | Khớp hoàn toàn |
| 2 | `KHACH_HANG` | `khach_hang` | Khớp (`PK ma_khach_hang`, `dia_chi_mac_dinh`, `hang_thanh_vien` + `FK, UQ ma_nguoi_dung`) | `1`–`0..N` `DON_HANG`, `1`–`0..N` `DANH_GIA` | `ON DELETE CASCADE` với `nguoi_dung` |
| 3 | `NHA_HANG` | `nha_hang` | Khớp (`PK ma_nha_hang`, `ten_nha_hang`, `dia_chi`, `so_dien_thoai`, `trang_thai`, `gio_mo_cua`, `gio_dong_cua` + `FK ma_nguoi_dung`) | `1`–`0..N` `MON_AN`, `1`–`0..N` `DON_HANG` | `ON DELETE RESTRICT` với `nguoi_dung` |
| 4 | `TAI_XE` | `tai_xe` | Khớp (`PK ma_tai_xe`, `UQ bien_so_xe`, `loai_xe`, `trang_thai_san_sang` + `FK, UQ ma_nguoi_dung`) | `0..1`–`0..N` `DON_HANG` | `ON DELETE CASCADE` với `nguoi_dung` |
| 5 | `DANH_MUC_MON` | `danh_muc_mon` | Khớp (`PK ma_danh_muc`, `ten_danh_muc`, `mo_ta` + `FK tự tham chiếu ma_danh_muc_cha`) | Đệ quy `cha (0..1)` – `con (0..N)`, `1`–`0..N` `MON_AN` | Có `CHECK (ma_danh_muc_cha IS NULL OR ma_danh_muc_cha <> ma_danh_muc)` |
| 6 | `MON_AN` | `mon_an` | Khớp (`PK ma_mon`, `ten_mon`, `don_gia`, `mo_ta`, `hinh_anh_url`, `trang_thai_phuc_vu` + `FK ma_nha_hang, ma_danh_muc`) | `0..N`–`1..N` `DON_HANG` (M:N) | `ON DELETE CASCADE` với `nha_hang`, `RESTRICT` với `danh_muc_mon` |
| 7 | `KHUYEN_MAI` | `khuyen_mai` | Khớp 100% (`PK ma_khuyen_mai`, `UQ ma_code`, `loai_giam`, `gia_tri_giam`, `don_toi_thieu`, `ngay_bat_dau`, `ngay_ket_thuc`, `so_luot_toi_da`, `so_luot_da_dung`) | `0..1`–`0..N` `DON_HANG` | Có `CHECK` ngày, lượt và phần trăm (`<= 100`) |
| 8 | `DON_HANG` | `don_hang` | Khớp (`PK ma_don_hang`, `dia_chi_giao`, `thoi_gian_dat`, `phi_giao_hang`, `/tong_tien`, `trang_thai_don`, `ly_do_huy` + 4 FK) | Có `UQ(ma_don_hang, ma_khach_hang)` để hỗ trợ FK phức hợp từ `DANH_GIA` | Khớp hoàn toàn |
| 9 | Thuộc tính M:N `gồm` | `chi_tiet_don_hang` | Khớp (`PK(ma_don_hang, ma_mon)`, `so_luong`, `don_gia_dat`, `ghi_chu_mon`, `thanh_tien GENERATED`) | Bảng trung gian tách liên kết M:N | Khớp hoàn toàn |
| 10 | `THANH_TOAN` | `thanh_toan` | Khớp (`PK ma_thanh_toan`, `phuong_thuc`, `so_tien`, `trang_thai_tt`, `thoi_gian_tt`, `UQ ma_giao_dich_tham_chieu` + `FK, UQ ma_don_hang`) | `1`–`1` `DON_HANG` | Có `chk_tt_online_ref` cho thanh toán online |
| 11 | `DANH_GIA` | `danh_gia` | Khớp (`PK ma_danh_gia`, `so_sao (1..5)`, `nhan_xet`, `thoi_gian_dg` + `FK, UQ ma_don_hang`, `FK ma_khach_hang`) | `0..1`–`1` `DON_HANG`, `0..N`–`1` `KHACH_HANG` | Dùng FK phức hợp `(ma_don_hang, ma_khach_hang)` |

**Kết luận mục 1:** Mô hình ERD mức khái niệm (`erd_so_do_3_1.drawio`) và `01_ddl.sql` **nhất quán 100%** về số lượng thực thể/quan hệ (10 thực thể + 1 liên kết M:N = 11 bảng), tên thuộc tính, khóa chính, thuộc tính duy nhất, thuộc tính dẫn xuất và bản số liên kết.

### 1.2. Điểm mạnh kỹ thuật trong `01_ddl.sql`
- Đủ 6 loại ràng buộc: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.
- Thực thi được nhiều quy tắc nghiệp vụ liên bảng ở tầng CSDL:
  - `uq_tai_xe_dang_giao` (Partial Unique Index) cho **QT-15**.
  - `fk_dg_don_khach` (Composite FK) + `trg_dg_kiem_tra_hoan_thanh` cho **QT-19**.
  - `trg_ctdh_kiem_tra_nha_hang` cho **QT-09**.
  - `trg_dh_kiem_tra_trang_thai` cho **QT-13, QT-14, QT-16**.

---

## 2. Kết quả kiểm tra từng tệp SQL (`02` → `06`) & Các lỗi/điểm lệch phát hiện

### 2.1. `sql/02_seed_data.sql` (Dữ liệu mẫu) — **ĐÃ SỬA TOÀN BỘ**
Kết quả kiểm tra tự động toàn bộ bản ghi sau khi cập nhật:
- **Số dòng thực tế:** `nguoi_dung` (35), `khach_hang` (20), `nha_hang` (10), `tai_xe` (7), `danh_muc_mon` (12), `mon_an` (36), `khuyen_mai` (8), `don_hang` (32), `chi_tiet_don_hang` (**55 dòng**), `thanh_toan` (32), `danh_gia` (15). Comment dòng 183 đã sửa từ `64` về **`55 dòng`**.
- **Toàn vẹn tham chiếu & Trigger:**
  - 100% dòng `chi_tiet_don_hang` khớp đúng `ma_nha_hang` của `don_hang` (đạt **QT-09**).
  - 100% dòng `don_hang` tuân thủ điều kiện tài xế (`DangChuanBi` chỉ gán tài xế `SanSang`) và chỉ 2 tài xế (`2` và `4`) có 1 đơn `DangGiao` (đạt **QT-14, QT-15**).
  - 100% dòng `thanh_toan.so_tien` khớp `don_hang.tong_tien`.
  - 100% dòng `danh_gia` chỉ gắn với đơn `HoanThanh` và đúng `ma_khach_hang` sở hữu (đạt **QT-19, QT-20**).
- **✅ ĐÃ SỬA LỖI LOGIC DỮ LIỆU:**
  - Đã sửa `tong_tien` và `thanh_toan.so_tien` cho cả 10 đơn bị lệch (Đơn **1**: `105.000`, **4**: `87.000`, **5**: `140.400`, **8**: `280.000`, **9 & 21**: `148.000`, **11**: `103.000`, **18**: `300.000`, **27**: `120.000`, **29**: `118.000`). **Kết quả kiểm tra lại: `0/32` đơn bị lệch.**
  - Đã sửa `khuyen_mai.so_luot_da_dung` của mã **`VIP50K`** từ `2` → **`3`** (khớp 3 đơn 8, 15, 18 đang dùng mã này).

### 2.2. `sql/03_constraint_tests.sql` (Kiểm thử 6 ràng buộc & quy tắc liên bảng) — **ĐÃ SỬA (10/10 ca)**
- Test 1 (`PK - 23505`), Test 2 (`FK - 23503`), Test 3 (`UQ - 23505`), Test 4 (`NN - 23502`), Test 5 (`CK - 23514`), Test 7 (`QT-09 - P0001`), Test 8 (`QT-15 - 23505`), Test 9 (`QT-19 - P0001`): **Chính xác, bẫy đúng SQLSTATE.**
- **✅ ĐÃ SỬA Test 6 (`DF`):** Thay `ROLLBACK;` bên trong `DO $$` bằng ngoại lệ subtransaction `ERRCODE = 'P9999'` để tự hoàn tác an toàn cả trong pgAdmin lẫn khi bọc transaction.
- **✅ BỔ SUNG Test 10 (`QT-14 - P0001`):** Kiểm thử chặn gán tài xế đang `NgoaiTuyen` (tài xế 6) cho đơn `DangChuanBi` (khớp trigger đã bổ sung trong `01_ddl.sql`).

### 2.3. `sql/04_queries.sql` (19 truy vấn nghiệp vụ) — **ĐÃ ĐỒNG BỘ VỚI BẢNG 5.1 (WORD)**
Kết quả mô phỏng toàn bộ Q1–Q18 trên dữ liệu mẫu `02_seed_data.sql` (mốc `2026-12-23`):

| Câu | Mô tả trong `04_queries.sql` | Số dòng kết quả | Đối chiếu Bảng 5.1 (`F_Nhóm 6..._.docx`) |
|---|---|---|---|
| **Q1** | Đơn hàng của khách hàng 1 mới nhất | **3** | Khớp (`3`) |
| **Q2** | Món đang phục vụ có `don_gia >= 50000` | **17** | Khớp (`17`) |
| **Q3** | Cây phân cấp danh mục `WITH RECURSIVE` | **12** | Khớp (`12`) |
| **Q4** | Doanh thu nhà hàng hoàn thành `>= 200.000` | **8** | Khớp (`8`) |
| **Q5** | Top 5 món bán chạy (`DENSE_RANK`) | **5** | Khớp (`5`) |
| **Q6** | Điểm TB & số đánh giá từng nhà hàng | **9** | Khớp (`9`) |
| **Q7** | Mã KM còn hiệu lực & lượt cho đơn 120k | **5** | Khớp (`5`) — *dùng `CURRENT_TIMESTAMP`, đúng trong tháng 12/2026* |
| **Q8** | Tài xế `SanSang` chưa có đơn `DangGiao` | **4** | Khớp (`4`) |
| **Q9** | Thống kê thanh toán theo phương thức | **3** | Khớp (`3`) |
| **Q10** | Đơn có `don_gia_dat <> don_gia` hiện tại | **2** | Khớp (`2`) |
| **Q11** | Tỷ trọng doanh thu từng khách hàng | **20** | Khớp (`20`) |
| **Q12** | Đơn `HoanThanh` chưa có đánh giá | **10** | Khớp (`10`) |
| **Q13** | Hiệu suất đơn & phí ship theo tài xế | **7** | Khớp (`7`) |
| **Q14** | Đơn `DaHuy` kèm lý do & thanh toán | **2** | Khớp (`2`) |
| **Q15** | Chủ quán quản lý `>= 2` nhà hàng | **2** | Khớp (`2`) |
| **Q16** | Khách hàng có `>= 2` đơn `HoanThanh` | **3** | Khớp (`3`) |
| **Q17** | Đơn `HoanThanh` > TB toàn hệ thống | **8** | Khớp (`8`) |
| **Q18** | Nhà hàng mở cửa mà **TẤT CẢ** món đều `ConMon` (Phép chia) | **7** | Khớp (`7`) |
| **Q19** | Giao dịch (`BEGIN ... DO $$ ... ROLLBACK`) tạo đơn mới | **1 đơn (rollback)** | Khớp (`Q19`) — **đã bổ sung kiểm tra `GET DIAGNOSTICS v_so_dong_km = ROW_COUNT`** |

### 2.4. `sql/05_indexes_benchmark.sql` (Sinh dữ liệu thử tải & Đo chỉ mục) — **ĐÃ BỔ SUNG ĐO `UPDATE`**
- Logic sinh dữ liệu: 12.500 người dùng (`10.000 KH + 500 Chủ NH + 2.000 Tài xế`), 500 nhà hàng, 15.000 món ăn (30 món/quán), 100.000 đơn hàng (`HoanThanh`), 300.000 chi tiết đơn hàng (3 món/đơn khớp nhà hàng).
- Tắt tạm 2 trigger trước khi bulk insert rồi bật lại + `VACUUM ANALYZE` là chuẩn thực hành PostgreSQL.
- **✅ ĐÃ BỔ SUNG:** Lệnh `EXPLAIN (ANALYZE, BUFFERS) UPDATE don_hang SET trang_thai_don = 'DangChuanBi'` ở cả Phần B (trước index, đơn `100001`) và Phần D (sau index, đơn `100002`) để điền đủ 4 dòng của **Bảng 6.1**.
- **Lưu ý khi chạy:** Chạy trên **CSDL benchmark riêng** (`food_platform_bench`) do có lệnh `TRUNCATE ... CASCADE`.

### 2.5. `sql/06_star_schema_dw.sql` (Kho dữ liệu Star Schema & OLAP) — **ĐÃ SỬA TOÀN BỘ**
- Cấu trúc Star Schema (`schema dw`): 1 bảng `fact_chi_tiet_dat_mon` + 6 bảng chiều (`dim_thoi_gian`, `dim_khach_hang`, `dim_nha_hang`, `dim_mon_an`, `dim_tai_xe`, `dim_khuyen_mai`).
- **✅ ĐÃ SỬA 3 ĐIỂM:**
  1. **Tách đúng Quận/Huyện** (`array_length(...) - 1` + `trim(...)`): `dim_nha_hang` ra 6 quận Hà Nội (`Cầu Giấy`, `Hai Bà Trưng`, `Hoàn Kiếm`, `Hoàng Mai`, `Thanh Xuân`, `Đống Đa`), `dim_khach_hang` ra 10 quận.
  2. **Thêm `tien_giam_phan_bo` và tính đúng `doanh_thu_thuan`** (`GREATEST(thanh_tien - tien_giam_phan_bo, 0)`).
  3. **Mở rộng từ 4 lên 6 câu OLAP** khai thác đủ cả 6 bảng chiều (bổ sung **OLAP 4** dùng `dim_khuyen_mai` và **OLAP 6** dùng `dim_tai_xe`).

---

## 3. Kết quả chạy thực tế trên PostgreSQL 19.0 (`docs/pg_logs/`)

| Tệp SQL | CSDL | Kết quả thực thi | Log |
|---|---|---|---|
| `01_ddl.sql` | `food_platform` | `EXIT 0` — tạo sạch 11 bảng, index bộ phận, 3 trigger | `docs/pg_logs/01_ddl.txt` |
| `02_seed_data.sql` | `food_platform` | `EXIT 0` — 0/32 đơn lệch `tong_tien`, `VIP50K = 3` | `docs/pg_logs/02_seed_data.txt` |
| `03_constraint_tests.sql` | `food_platform` | `EXIT 0` — **10/10 PASS** (`23505`, `23503`, `23502`, `23514`, `DF`, `P0001`) | `docs/pg_logs/03_constraint_tests.txt` |
| `04_queries.sql` | `food_platform` | `EXIT 0` — khớp 100% số dòng Bảng 5.1 (Q1–Q18) & Q19 rollback sạch | `docs/pg_logs/04_queries.txt` |
| `06_star_schema_dw.sql` | `food_platform` | `EXIT 0` — 6 quận Hà Nội, doanh thu thuần `2.952.400đ`, đủ 6 OLAP | `docs/pg_logs/06_star_schema_dw.txt` |
| `05_indexes_benchmark.sql` | `food_platform_bench` | `EXIT 0` — 100.000 đơn, 300.000 chi tiết (`don_hang` 19 MB, `chi_tiet` 27 MB) | `docs/pg_logs/05_indexes_benchmark.txt` |

### Số đo `EXPLAIN (ANALYZE, BUFFERS)` thực tế đã điền vào Bảng 6.1
- **Đọc 1 (`ma_khach_hang = 2500, LIMIT 20`):** `1,823 ms` (`288 buffers`, `Index Scan uq_don_hang_khach + Sort`) → **`0,084 ms`** (`13 buffers`, `Bitmap Index Scan idx_don_hang_khach_tg`) — **nhanh gấp 21,7×**.
- **Đọc 2 (`ma_nha_hang = 120, ma_danh_muc = 5`):** `0,964 ms` (`133 buffers`, `Seq Scan mon_an`) → **`0,039 ms`** (`3 buffers`, `Index Scan idx_mon_an_nh_dm_tt`) — **nhanh gấp 24,7×**.
- **Ghi `INSERT` (1 dòng `don_hang`):** `1,701 ms` (lần chạy đầu, trigger PL/pgSQL chưa cache: `0,416 ms`) → `0,334 ms` (đã cache plan trigger: `0,015 ms`).
- **Ghi `UPDATE` (`trang_thai_don = 'DangChuanBi'`):** `0,390 ms` (`82 buffers`, trigger lần đầu `0,210 ms`) → `0,139 ms` (`18 buffers`, trigger đã cache `0,020 ms`).
