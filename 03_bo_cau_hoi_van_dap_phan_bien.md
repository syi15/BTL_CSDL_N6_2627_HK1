# BỘ CÂU HỎI VẤN ĐÁP & PHẢN BIỆN BẢO VỆ BTL (NHÓM 06)

> **Ngữ cảnh thi (theo `HƯỚNG DẪN CHUẨN BỊ VÀ BÁO CÁO BTL.docx`):** Nhóm có **15 phút chuẩn bị** (không mang điện thoại/balo) và mỗi sinh viên trả lời **3–4 phút** dạng vấn đáp/trắc nghiệm trực tiếp xoay quanh đề tài *Nền tảng đặt đồ ăn*.
> Bộ câu hỏi dưới đây bám sát đúng 11 bảng, 20 quy tắc (`QT-01..QT-20`), sơ đồ ERD (`erd_so_do_3_1.png`), tệp SQL (`01..06`) và báo cáo của Nhóm 06.

---

## PHẦN A. CÂU HỎI TRỌNG TÂM: NGHIỆP VỤ → ERD → ÁNH XẠ → CHUẨN HÓA

### Câu 1. Tại sao trong `DANH_GIA` lại có cả `ma_don_hang` và `ma_khach_hang`? Như vậy có bị dư thừa dữ liệu (vi phạm 3NF / phụ thuộc bắc cầu `ma_don_hang -> ma_khach_hang`) không?
- **Gợi ý trả lời chuẩn:**
  - Về lý thuyết phụ thuộc hàm thuần túy: vì `ma_don_hang -> ma_khach_hang` (trong `DON_HANG`) và trong `DANH_GIA` có `ma_don_hang` là khóa dự tuyển (`UNIQUE`), nên xét trên toàn hệ thống, `ma_khach_hang` có thể suy ra được từ `ma_don_hang` → có yếu tố bắc cầu qua `DON_HANG`.
  - **Lý do nhóm giữ lại và cách kiểm soát:** Nhóm cố tình giữ `ma_khach_hang` trong `DANH_GIA` kết hợp cặp `UNIQUE(ma_don_hang, ma_khach_hang)` trên `DON_HANG` và khóa ngoại phức hợp `FOREIGN KEY (ma_don_hang, ma_khach_hang) REFERENCES don_hang(ma_don_hang, ma_khach_hang)` để **ép cứng QT-19 ngay ở tầng DDL** (cấm tuyệt đối khách hàng B đánh giá đơn hàng của khách hàng A, mà không cần viết thêm trigger riêng chỉ để so khớp khách hàng). Nhờ khóa ngoại phức hợp này, không bao giờ xảy ra dị thường cập nhật hay sai lệch giữa `DANH_GIA.ma_khach_hang` và `DON_HANG.ma_khach_hang`.

### Câu 2. Tại sao không gộp `NGUOI_DUNG`, `KHACH_HANG`, `NHA_HANG`, `TAI_XE` thành 1 bảng duy nhất cho gọn, hoặc tách thẳng thành 3 bảng độc lập không cần `NGUOI_DUNG`?
- **Gợi ý trả lời chuẩn:**
  - Nếu **gộp 1 bảng**: sẽ phát sinh rất nhiều giá trị `NULL` (khách hàng không có `bien_so_xe`, `loai_xe`; tài xế không có `hang_thanh_vien`, `ten_nha_hang`) và khó quản lý nếu một người có thể mở quán hoặc chạy xe.
  - Nếu **tách 3 bảng độc lập**: trùng lặp thuộc tính đăng nhập (`ho_ten`, `email`, `so_dien_thoai`, `mat_khau_hash`) và khó kiểm soát tính duy nhất của `email`/`so_dien_thoai` trên toàn nền tảng (**QT-01**).
  - Mô hình **Supertype/Subtype** (`NGUOI_DUNG` là cha, `KHACH_HANG` & `TAI_XE` liên kết `1:0..1`, `NHA_HANG` liên kết `1:0..N`) vừa đạt **BCNF/3NF**, vừa cho phép **1 chủ nhà hàng quản lý nhiều quán** (`NHA_HANG` là `0..N`, minh họa ở Q15).

### Câu 3. Quy tắc nào trên ERD mức khái niệm (`erd_so_do_3_1.png`) KHÔNG thể hiện hết được chỉ bằng bản số `1`, `0..1`, `0..N` mà phải xuống DDL / Trigger mới ép được?
- **Gợi ý trả lời chuẩn (lấy 4 ví dụ đắt giá nhất):**
  1. **QT-09** (*Mỗi đơn hàng chỉ gồm các món của đúng 1 nhà hàng*): Trên ERD có cạnh `NHA_HANG 1–0..N DON_HANG` và `NHA_HANG 1–0..N MON_AN`, nhưng bản số không ngăn được việc chèn `ma_mon` của quán B vào `don_hang` của quán A → phải dùng trigger `trg_ctdh_kiem_tra_nha_hang`.
  2. **QT-15** (*Tại một thời điểm, 1 tài xế chỉ giao tối đa 1 đơn `DangGiao`*): Bản số `TAI_XE 0..1–0..N DON_HANG` cho phép tài xế có nhiều đơn trong lịch sử (`HoanThanh`), không chặn được việc cùng lúc nhận 2 đơn `DangGiao` → phải dùng **Partial Unique Index** `uq_tai_xe_dang_giao` (`WHERE trang_thai_don = 'DangGiao'`).
  3. **QT-13 & QT-14** (*Vòng đời trạng thái đơn hàng & điều kiện gán tài xế từ `DangChuanBi`*): ERD chỉ có thuộc tính `trang_thai_don` → phải dùng `CHECK` + trigger `trg_dh_kiem_tra_trang_thai`.
  4. **QT-19** (*Chỉ đơn `HoanThanh` mới được đánh giá*): ERD thể hiện `0..1`, nhưng điều kiện trạng thái phải dùng trigger `trg_dg_kiem_tra_hoan_thanh`.

### Câu 4. Tại sao `CHI_TIET_DON_HANG` lại có thuộc tính `don_gia_dat` khi `MON_AN` đã có `don_gia`? Quan hệ `CHI_TIET_DON_HANG` đạt dạng chuẩn mấy?
- **Gợi ý trả lời chuẩn:**
  - `don_gia_dat` không phải dư thừa bắc cầu vì **không tồn tại phụ thuộc hàm `ma_mon -> don_gia_dat`** (`don_gia` trong `MON_AN` là giá hiện tại có thể thay đổi theo thời gian, còn `don_gia_dat` phụ thuộc vào **cả `(ma_don_hang, ma_mon)`** — tức giá tại thời điểm đặt hàng theo **QT-08**).
  - Trong `CHI_TIET_DON_HANG`, khóa chính là `(ma_don_hang, ma_mon)`, mọi thuộc tính (`so_luong`, `don_gia_dat`, `ghi_chu_mon`) đều phụ thuộc hàm đầy đủ vào cả hai thành phần khóa (không có phụ thuộc bộ phận vào riêng `ma_don_hang` hay riêng `ma_mon` → đạt **2NF**; không có phụ thuộc bắc cầu giữa các thuộc tính không khóa → đạt **3NF**). Riêng `thanh_tien` là cột dẫn xuất `GENERATED ALWAYS AS (so_luong * don_gia_dat) STORED` để hỗ trợ tính toán nhanh mà vẫn nhất quán 100%.

### Câu 5. Tại sao trong `01_ddl.sql`, có bảng dùng `ON DELETE CASCADE`, bảng lại dùng `ON DELETE RESTRICT` hoặc `ON DELETE SET NULL`?
- **Gợi ý trả lời chuẩn:**
  - **`ON DELETE CASCADE`**: Dùng cho thành phần phụ thuộc hoàn toàn vòng đời vào cha, ví dụ `KHACH_HANG` / `TAI_XE` theo `NGUOI_DUNG`, `MON_AN` theo `NHA_HANG`, `CHI_TIET_DON_HANG` / `THANH_TOAN` / `DANH_GIA` theo `DON_HANG`.
  - **`ON DELETE RESTRICT`**: Dùng để **bảo vệ dữ liệu lịch sử tài chính/đơn hàng** — không cho phép xóa `KHACH_HANG`, `NHA_HANG` khi đã phát sinh `DON_HANG`; không cho xóa `MON_AN` khi đã nằm trong `CHI_TIET_DON_HANG`; không cho xóa `DANH_MUC_MON` khi còn món bên dưới.
  - **`ON DELETE SET NULL`**: Dùng cho quan hệ tùy chọn mà khi bản ghi cha bị xóa thì bản ghi con vẫn cần tồn tại: ví dụ xóa danh mục cha ở `DANH_MUC_MON` (`ma_danh_muc_cha` về `NULL`), hoặc xóa khuyến mãi/tài xế thử nghiệm thì lịch sử `DON_HANG` không bị mất.

### Câu 6. Nếu cho phép xóa `NHA_HANG` thì có `CASCADE` xuống `MON_AN`, nhưng `MON_AN` lại bị `CHI_TIET_DON_HANG` giữ `RESTRICT`. Thiết kế này xử lý sao khi quán ngừng bán?
- **Gợi ý trả lời chuẩn:**
  - Đây là thiết kế **chủ đích bảo toàn lịch sử kế toán**: quán đã từng có đơn hàng thì không được phép `DELETE` vật lý (nhờ `RESTRICT` ở `DON_HANG` và `CHI_TIET_DON_HANG`), mà phải cập nhật **xóa mềm** qua `nha_hang.trang_thai = 'NgungHopTac'` (**QT-03**) và `mon_an.trang_thai_phuc_vu = 'HetMon'` (**QT-07**). Chỉ các quán/món tạo nhầm chưa từng có đơn mới xóa vật lý được.

---

## PHẦN B. CÂU HỎI VỀ SQL, TOÀN VẸN, GIAO DỊCH & ĐẠI SỐ QUAN HỆ

### Câu 7. Hãy chỉ ra trong `01_ddl.sql` đủ 6 loại ràng buộc và cho biết mã lỗi SQLSTATE khi vi phạm (trong `03_constraint_tests.sql`)?
- **Gợi ý trả lời chuẩn:**
  1. `PRIMARY KEY` (ví dụ `ma_don_hang`, `(ma_don_hang, ma_mon)`): vi phạm trả về **`23505`** (`unique_violation`).
  2. `FOREIGN KEY` (ví dụ `mon_an.ma_nha_hang`): vi phạm trả về **`23503`** (`foreign_key_violation`).
  3. `UNIQUE` (ví dụ `email`, `so_dien_thoai`, `bien_so_xe`, `ma_code`): vi phạm trả về **`23505`** (`unique_violation`).
  4. `NOT NULL` (ví dụ `nguoi_dung.ho_ten`): vi phạm trả về **`23502`** (`not_null_violation`).
  5. `CHECK` (ví dụ `don_gia > 0`, `so_sao BETWEEN 1 AND 5`, `chk_dh_ly_do_huy`): vi phạm trả về **`23514`** (`check_violation`).
  6. `DEFAULT` (ví dụ `trang_thai_phuc_vu DEFAULT 'ConMon'`, `phi_giao_hang DEFAULT 15000`): tự gán giá trị mặc định khi `INSERT` bỏ qua cột.
  *(Ngoài ra, trigger nghiệp vụ `QT-09`, `QT-13`, `QT-14`, `QT-19` `RAISE EXCEPTION` dùng mã **`P0001`**, tổng cộng **10/10 ca kiểm thử** trong `03_constraint_tests.sql` — trong đó Test 6 dùng subtransaction rollback `P9999` an toàn trên mọi client).*

### Câu 8. Giải thích cách cài đặt QT-15 (*1 tài xế chỉ giao tối đa 1 đơn `DangGiao`*). Tại sao không dùng `UNIQUE(ma_tai_xe)` trên bảng `DON_HANG`?
- **Gợi ý trả lời chuẩn:**
  - Nếu dùng `UNIQUE(ma_tai_xe)` toàn bảng thì suốt đời mỗi tài xế chỉ giao được **đúng 1 đơn hàng duy nhất** (vô lý vì các đơn `HoanThanh` vẫn giữ `ma_tai_xe`).
  - Dùng **Partial Unique Index**:
    ```sql
    CREATE UNIQUE INDEX uq_tai_xe_dang_giao ON don_hang(ma_tai_xe)
    WHERE trang_thai_don = 'DangGiao' AND ma_tai_xe IS NOT NULL;
    ```
    Chỉ ép duy nhất đối với các dòng có `trang_thai_don = 'DangGiao'`. Tài xế có thể có hàng nghìn đơn `HoanThanh`, nhưng tại một thời điểm chỉ có tối đa 1 dòng `DangGiao`. Nếu gán đơn thứ 2 sang `DangGiao`, PostgreSQL chặn ngay với mã `23505`.

### Câu 9. Nêu biểu thức Đại số quan hệ tương ứng cho 3 truy vấn SQL: một câu lọc/nối (`Q4`), một câu "chưa có" (`Q8` hoặc `Q12`), và một câu "tất cả" (`Q18`).
- **Gợi ý trả lời chuẩn:**
  - **Q4** (Thống kê doanh thu nhà hàng hoàn thành ≥ 200.000đ):
    $$\sigma_{\text{tong\_doanh\_thu} \ge 200000}\Big(\gamma_{\text{ma\_nha\_hang, ten\_nha\_hang};\; \text{COUNT}(\text{ma\_don\_hang}) \to \text{so\_don}, \;\text{SUM}(\text{tong\_tien}) \to \text{tong\_doanh\_thu}}\big(\text{NHA\_HANG} \bowtie \sigma_{\text{trang\_thai\_don}='HoanThanh'}(\text{DON\_HANG})\big)\Big)$$
  - **Q8** (Tài xế `SanSang` nhưng chưa giao đơn nào — Phép hiệu):
    $$\pi_{\text{ma\_tai\_xe}}(\sigma_{\text{trang\_thai\_san\_sang}='SanSang'}(\text{TAI\_XE})) - \pi_{\text{ma\_tai\_xe}}(\sigma_{\text{trang\_thai\_don}='DangGiao'}(\text{DON\_HANG}))$$
    *(Trong SQL viết bằng `NOT EXISTS`, hoặc Q12 viết bằng `LEFT JOIN ... WHERE dg.ma_danh_gia IS NULL`).*
  - **Q18** (Nhà hàng mở cửa mà **tất cả** món đều `ConMon` — Phép chia $\div$):
    - Ý tưởng đại số quan hệ: tìm các `ma_nha_hang` (thuộc $\sigma_{\text{trang\_thai}='DangMoCua'}(\text{NHA\_HANG})$ và có món ăn) sao cho tập món của quán đó **không tồn tại** món nào có `trang_thai_phuc_vu <> 'ConMon'`.
    - Cài đặt trong SQL bằng **phủ định kép `NOT EXISTS`** (vì SQL không có từ khóa phép chia trực tiếp).

### Câu 10. Trong giao dịch Q19 (`BEGIN ... INSERT don_hang ... UPDATE khuyen_mai ... INSERT thanh_toan`), điều gì xảy ra nếu `khuyen_mai` đã hết lượt (`so_luot_da_dung = so_luot_toi_da`) hoặc trigger QT-09 báo lỗi?
- **Gợi ý trả lời chuẩn:**
  - Nếu trigger QT-09 báo lỗi khi chèn `chi_tiet_don_hang` (chọn món khác nhà hàng): toàn bộ giao dịch bị chuyển sang trạng thái lỗi (`aborted`) và phải `ROLLBACK` — **không có đơn hàng mồ côi** nào được lưu (đảm bảo tính **Atomicity**).
  - Nếu `UPDATE khuyen_mai SET so_luot_da_dung = so_luot_da_dung + 1 WHERE ma_khuyen_mai = 1 AND so_luot_da_dung < so_luot_toi_da` ảnh hưởng 0 dòng (do hết lượt hoặc tranh chấp đồng thời): cần kiểm tra `ROW_COUNT` ở tầng ứng dụng/PLpgSQL để `ROLLBACK`; còn nếu bỏ qua `WHERE < so_luot_toi_da`, ràng buộc `CHECK (so_luot_da_dung <= so_luot_toi_da)` của PostgreSQL sẽ ném lỗi `23514` và buộc rollback toàn bộ giao dịch.

### Câu 11. Làm thế nào đảm bảo `DON_HANG.tong_tien` không bao giờ lệch so với `CHI_TIET_DON_HANG`, phí ship và khuyến mãi?
- **Gợi ý trả lời chuẩn:**
  - Trong bộ dữ liệu mẫu `02_seed_data.sql`, nhóm đã rà soát và đồng bộ **32/32 đơn hàng** khớp chính xác công thức `tong_tien = SUM(so_luong * don_gia_dat) + phi_giao_hang - giam_gia` (và khớp `thanh_toan.so_tien`, đồng thời `VIP50K.so_luot_da_dung = 3` khớp đúng 3 đơn dùng mã).
  - Trong thực tế vận hành, để không bao giờ bị lệch khi thêm/sửa/xóa món hoặc đổi voucher, hệ thống cần **hàm/trigger tính `tong_tien` tự động** sau khi thay đổi `chi_tiet_don_hang` và `khuyen_mai`, hoặc tính toán trọn gói trong Stored Procedure / Transaction đặt đơn.

---

## PHẦN C. CÂU HỎI VỀ CHỈ MỤC, KHO DỮ LIỆU (STAR SCHEMA) & NOSQL

### Câu 12. Tại sao chọn 4 chỉ mục B-Tree trong `05_indexes_benchmark.sql`? Thứ tự cột trong Composite Index `(ma_khach_hang, thoi_gian_dat DESC)` có quan trọng không?
- **Gợi ý trả lời chuẩn:**
  - **Rất quan trọng** theo quy tắc *tiền tố bên trái (Leftmost Prefix)* của B-Tree:
    - Truy vấn lịch sử đơn hàng luôn lọc theo `ma_khach_hang = ?` trước rồi mới sắp xếp `ORDER BY thoi_gian_dat DESC LIMIT 20`. Đặt `ma_khach_hang` đứng đầu và `thoi_gian_dat DESC` đứng sau giúp PostgreSQL vừa tìm đúng khách hàng vừa đọc luôn 20 dòng đầu theo thứ tự giảm dần (`Index Scan`), **không cần bước `Sort` tốn RAM**.
    - Nếu đảo ngược `(thoi_gian_dat DESC, ma_khach_hang)`, truy vấn lọc `WHERE ma_khach_hang = 2500` sẽ khó dùng chỉ mục hiệu quả.
  - **Đánh đổi (Trade-off):** Chỉ mục giúp đọc trên 100.000 đơn đạt **≤ 50 ms**, nhưng mỗi lệnh `INSERT` / `UPDATE` cột có index sẽ chậm hơn một chút vì PostgreSQL phải cập nhật thêm 4 cây B-Tree và tốn thêm dung lượng lưu trữ (~12 MB riêng cho index của `DON_HANG`).

### Câu 13. Tại sao kho dữ liệu `dw` chọn **Lược đồ sao (Star Schema)** thay vì **Bông tuyết (Snowflake)**, và tại sao chọn độ mịn (Grain) là từng dòng chi tiết món ăn?
- **Gợi ý trả lời chuẩn:**
  - **Chọn độ mịn chi tiết từng món (`FACT_CHI_TIET_DAT_MON`):** Vì đây là mức mịn nhất có thể phân tích được theo cả **món ăn & danh mục** (mặt hàng nào bán chạy) lẫn **nhà hàng, khách hàng, tài xế, khuyến mãi, thời gian**. Nếu lấy grain là cấp *Đơn hàng* thì không phân tích được doanh thu theo từng món hay nhóm danh mục. Lưu ý: khi cần đếm số đơn từ bảng fact chi tiết, phải dùng `COUNT(DISTINCT ma_don_hang)` và phí ship phải chia phân bổ (`phi_giao_phan_bo`) để tránh cộng trùng khi `SUM`.
  - **Chọn Star Schema thay vì Snowflake:** Cây đệ quy `DANH_MUC_MON` của OLTP được **làm phẳng** thành 2 cột `ten_danh_muc_cha`, `ten_danh_muc_con` ngay trong `DIM_MON_AN`. Chấp nhận dư thừa nhỏ ở bảng chiều (kích thước nhỏ) để truy vấn OLAP (`ROLLUP`, `CUBE`, `GROUPING SETS`) giảm số lần `JOIN` và chạy nhanh hơn.

### Câu 14. Cách tách `dim_nha_hang.khu_vuc_quan` và tính `doanh_thu_thuan` trong `06_star_schema_dw.sql` hoạt động thế nào?
- **Gợi ý trả lời chuẩn:**
  - Trong `06_star_schema_dw.sql`, hàm ETL dùng `trim(split_part(dia_chi, ',', array_length(string_to_array(dia_chi, ','), 1) - 1))` (có `CASE` phòng trường hợp địa chỉ ngắn hơn 2 phần) để tách đúng **Quận/Huyện** (`Hoàn Kiếm`, `Thanh Xuân`, `Cầu Giấy`, `Hoàng Mai`, `Đống Đa`, `Hai Bà Trưng`) thay vì lấy thành phố `Hà Nội`. Nhờ vậy **OLAP 2 (`CUBE`)** phân tích đa chiều được theo từng quận.
  - Bảng sự kiện bổ sung cột `tien_giam_phan_bo` (phân bổ tiền giảm giá khuyến mãi theo tỷ trọng từng dòng món) và tính **`doanh_thu_thuan = GREATEST(thanh_tien - tien_giam_phan_bo, 0)`**, giúp phân biệt chính xác doanh thu gộp và doanh thu thuần sau khuyến mãi.

### Câu 15. Khi nào hệ thống này nên chuyển hoặc kết hợp sang **NoSQL (MongoDB)** hay **Big Data**?
- **Gợi ý trả lời chuẩn:**
  - Hiện tại với quy mô thử tải 100.000 đơn (~108 MB) đến vài triệu đơn, và yêu cầu **ACID nghiêm ngặt** cho thanh toán, trừ lượt khuyến mãi và điều phối 1 tài xế/1 đơn, **PostgreSQL (RDBMS) là lựa chọn tối ưu** (cài đặt trực tiếp được 6 ràng buộc + trigger, 0đ bản quyền).
  - Nên **kết hợp NoSQL / Big Data** khi:
    1. Lưu **log tọa độ GPS thời gian thực** của hàng chục nghìn tài xế (ghi cực lớn, time-series → phù hợp Cassandra/InfluxDB/Redis) hoặc lưu **giỏ hàng tạm / phiên tìm kiếm** (MongoDB/Redis).
    2. Quy mô vượt hàng chục triệu đơn/ngày khiến 1 node PostgreSQL quá tải ghi → cần **Partitioning theo tháng** trên PostgreSQL, hoặc đẩy dữ liệu phân tích sang Data Lake / ClickHouse / BigQuery thay vì chạy `ROLLUP/CUBE` trực tiếp trên cùng máy chủ giao dịch.

---

## PHẦN D. GỢI Ý CÂU HỎI RIÊNG CHO TỪNG THÀNH VIÊN (ÔN THEO KHUNG NHÌN PHỤ TRÁCH)

1. **Nguyễn Việt Cường (Khách hàng & Đánh giá):**
   - Giải thích mối quan hệ `NGUOI_DUNG – KHACH_HANG` (`1:0..1`) và cách xử lý khi 1 người vừa mua hàng vừa làm tài xế.
   - Giải thích cơ chế ép **QT-19** & **QT-20** trên bảng `DANH_GIA` (FK phức hợp `(ma_don_hang, ma_khach_hang)` + `UNIQUE(ma_don_hang)` + trigger kiểm tra `HoanThanh` + `CHECK(so_sao BETWEEN 1 AND 5)`).
   - Giải thích truy vấn **Q11** (tỷ trọng đóng góp khách hàng dùng `CTE + SUM() OVER ()`) và **Q12** (tìm đơn hoàn thành chưa đánh giá dùng `LEFT JOIN ... IS NULL`).

2. **Nguyễn Xuân Thành Trung (Nhà hàng & Thực đơn):**
   - Giải thích liên kết đệ quy `DANH_MUC_MON` (`ma_danh_muc_cha`, `ON DELETE SET NULL`, `CHECK(cha <> con)`) và truy vấn đệ quy **Q3 (`WITH RECURSIVE`)**.
   - Giải thích tại sao `NGUOI_DUNG – NHA_HANG` là `1:0..N` (1 chủ quản lý nhiều quán — **Q15**) và quy tắc **QT-08** (`don_gia_dat` tách khỏi `MON_AN.don_gia`, đối chiếu bằng **Q10**).
   - Giải thích phép chia quan hệ trong **Q18** (*nhà hàng có TẤT CẢ món đều `ConMon`*).

3. **Hoàng Gia Huy (Đơn hàng & Giao vận):**
   - Giải thích lý do giải quyết mâu thuẫn 1 đơn = 1 nhà hàng (**QT-09**) và cách chặn bằng trigger `trg_ctdh_kiem_tra_nha_hang`.
   - Giải thích vòng đời 5 trạng thái đơn hàng (`ChoXacNhan → DangChuanBi → DangGiao → HoanThanh / DaHuy`), `chk_dh_ly_do_huy` (**QT-16**) và trigger `trg_dh_kiem_tra_trang_thai` (**QT-13, QT-14**).
   - Giải thích **Partial Unique Index** `uq_tai_xe_dang_giao` (**QT-15**) và truy vấn **Q8** (phép hiệu `NOT EXISTS` tìm tài xế rảnh).

4. **Tống Đức Nguyên (Thanh toán & Khuyến mãi + Kho dữ liệu):**
   - Giải thích ràng buộc miền và kiểm tra chéo của `KHUYEN_MAI` (`chk_km_ngay`, `chk_km_luot`, `chk_km_phan_tram` ≤ 100%) và `THANH_TOAN` (`1:1` với `DON_HANG`, `chk_tt_online_ref` bắt buộc có `ma_giao_dich_tham_chieu` khi không trả tiền mặt).
   - Giải thích giao dịch ACID **Q19** (tạo đơn + chi tiết + trừ lượt khuyến mãi + tạo thanh toán).
   - Giải thích lý do chọn **Star Schema** (`FACT_CHI_TIET_DAT_MON` + 6 bảng chiều) và so sánh 7 tiêu chí với **MongoDB**.
