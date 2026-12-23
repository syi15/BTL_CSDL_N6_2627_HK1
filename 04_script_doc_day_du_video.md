# KỊCH BẢN ĐỌC NGUYÊN VĂN (FULL SCRIPT) — VIDEO THUYẾT TRÌNH BTL (~15 PHÚT, 17 SLIDE CANVA)

> **Đề tài:** Thiết kế và Cài đặt Cơ sở dữ liệu Nền tảng Đặt đồ ăn — **Nhóm 06** (`TI3801` | `2627.K1.CSDL_05`)
> **Giảng viên hướng dẫn:** Cô Phạm Thị Kim Hoa
> **Tốc độ đọc khuyến nghị:** Đọc chậm, rõ chữ (~**145–155 tiếng/phút**, kèm dừng hình chuyển slide/zoom ERD & kết quả SQL). Chữ trong ngoặc vuông `[...]` là **chỉ dẫn thao tác / chuyển slide — KHÔNG đọc thành tiếng**.
> **Phân chia thời lượng (~2.130 tiếng đọc + nhịp chuyển slide ≈ 14–15 phút, khớp đúng 17 slide Canva):**
> - **Nguyễn Việt Cường** (`A52347`): `00:00 – 03:45` (**Slide 1 – 6**)
> - **Nguyễn Xuân Thành Trung** (`A52455`): `03:45 – 07:30` (**Slide 7 – 9**)
> - **Hoàng Gia Huy** (`A52542`): `07:30 – 11:30` (**Slide 10 – 13**)
> - **Tống Đức Nguyên** (`A53619`): `11:30 – 15:00` (**Slide 14 – 17**)

---

## PHẦN 1: NGUYỄN VIỆT CƯỜNG (`00:00 – 03:45`)

### Slide 1 — Bìa (`00:00 – 00:15`)
`[Hiển thị Slide 1: Bìa "CƠ SỞ DỮ LIỆU: NỀN TẢNG ĐẶT ĐỒ ĂN"]`

Em xin chào cô Phạm Thị Kim Hoa và các bạn. Em là **Nguyễn Việt Cường**, mã sinh viên A52347, đại diện Nhóm 06, lớp TI3801, trình bày Bài tập lớn môn Cơ sở dữ liệu với đề tài **Nền tảng đặt đồ ăn**. `[nghỉ ngắn]`

---

### Slide 2 — Nội dung thuyết trình (`00:15 – 00:40`)
`[Chuyển Slide 2 — trỏ lần lượt 4 thẻ màu]`

Video dài khoảng 15 phút, gồm bốn phần: Phần 1 từ 0 đến 3 phút 45 về bối cảnh, nguồn, quy tắc nghiệp vụ và ERD; Phần 2 đến 7 phút 30 về ánh xạ quan hệ và chuẩn hóa; Phần 3 đến 11 phút 30 về SQL, toàn vẹn, giao dịch và đại số quan hệ; Phần 4 đến 15 phút về chỉ mục, kho dữ liệu và NoSQL. `[nghỉ ngắn]`

---

### Slide 3 — Thành viên nhóm 06 & Phân công (`00:40 – 01:05`)
`[Chuyển Slide 3 — lướt qua 4 thẻ thành viên]`

Nhóm gồm bốn thành viên cùng đóng góp hai mươi lăm phần trăm: em phụ trách khung nhìn khách hàng và đánh giá; bạn Nguyễn Xuân Thành Trung phụ trách nhà hàng và thực đơn; bạn Hoàng Gia Huy phụ trách đơn hàng và giao vận; và bạn Tống Đức Nguyên phụ trách thanh toán và khuyến mãi. Em xin bắt đầu Phần 1.

---

### Slide 4 — 1. Bối cảnh, Phạm vi & 5 Nguồn (`01:05 – 01:50`)
`[Chuyển Slide 4 — trỏ chuột qua 2 thẻ trái và phải]`

Hệ thống kết nối bốn tác nhân chính là Khách hàng, Nhà hàng, Tài xế và Vận hành nền tảng qua năm khâu liên hoàn: đăng ký tài khoản, quản lý thực đơn, đặt đơn áp khuyến mãi, điều phối giao hàng, cuối cùng là thanh toán và đánh giá. `[nghỉ ngắn]`

Về ranh giới, cơ sở dữ liệu không lưu thẻ ngân hàng mà chỉ lưu mã giao dịch tham chiếu; không lưu tọa độ GPS từng giây; và chỉ lưu đường dẫn URL ảnh món ăn. `[nghỉ ngắn]`

Yêu cầu được tổng hợp từ năm nguồn N1 đến N5: luồng nghiệp vụ GrabFood và ShopeeFood, quy định đối tác quán và tài xế, khảo sát người dùng thực tế, quy chuẩn thanh toán – khuyến mãi, và đề cương học phần FIT1203.

---

### Slide 5 — 2. 20 Quy tắc nghiệp vụ & 3 Mâu thuẫn (`01:50 – 02:40`)
`[Chuyển Slide 5 — khoanh 4 nhóm quy tắc rồi trỏ sang thẻ vàng 3 mâu thuẫn]`

Từ năm nguồn trên, nhóm rút ra hai mươi quy tắc nghiệp vụ QT-01 đến QT-20, gồm bốn nhóm: tài khoản và vai trò, thực đơn phân cấp, đơn hàng và giao nhận, thanh toán và đánh giá. `[nghỉ ngắn]`

Khi tích hợp bốn khung nhìn của bốn thành viên, nhóm giải quyết ba mâu thuẫn lớn:
- Thứ nhất, khách muốn đặt nhiều quán nhưng cần một tài xế giao trọn đơn. Nhóm áp QT-09: mỗi đơn chỉ thuộc một nhà hàng.
- Thứ hai, giá món đổi theo thời điểm nhưng hóa đơn cũ không được sai. Nhóm áp QT-08: lưu cứng `don_gia_dat` tại chi tiết đơn.
- Thứ ba, một người có thể kiêm nhiều vai trò. Nhóm tách định danh chung về `NGUOI_DUNG`, còn dữ liệu riêng để ở các bảng vai trò.

---

### Slide 6 — 3. Sơ đồ ERD mức khái niệm (`02:40 – 03:45`)
`[Chuyển Slide 6 — zoom vào từng cụm trên ảnh erd_so_do_3_1.png]`

Đây là sơ đồ ERD mức khái niệm vẽ trên Draw.io theo ký pháp chân quạ, chưa chứa khóa ngoại. Sơ đồ gồm mười kiểu thực thể và một liên kết nhiều-nhiều tên `gồm` giữa `DON_HANG` và `MON_AN`, mang các thuộc tính số lượng, đơn giá đặt, ghi chú món và thành tiền dẫn xuất. `[nghỉ ngắn]`

Các quy tắc chính thể hiện ngay trên sơ đồ gồm:
- `NGUOI_DUNG` liên kết một – không hoặc một với `KHACH_HANG` và `TAI_XE`, và một – không hoặc nhiều với `NHA_HANG` cho phép một chủ quản lý nhiều quán theo QT-03.
- `DANH_MUC_MON` có liên kết đệ quy cha – con biểu diễn cây thực đơn theo QT-05.
- `NHA_HANG` gắn bắt buộc một – nhiều sang `DON_HANG` theo QT-09; `DON_HANG` gắn tùy chọn tới `KHUYEN_MAI` và `TAI_XE`.
- Phía dưới, `DON_HANG` nối một – một với `THANH_TOAN` theo QT-17 và một – không hoặc một với `DANH_GIA` theo QT-19, QT-20.

Em xin mời bạn **Nguyễn Xuân Thành Trung** trình bày Phần 2.

---

## PHẦN 2: NGUYỄN XUÂN THÀNH TRUNG (`03:45 – 07:30`)

### Slide 7 — 4. Ánh xạ ERD sang 11 quan hệ (`03:45 – 05:05`)
`[Chuyển Slide 7 — trỏ lần lượt qua 5 quy tắc ánh xạ và nhấn mạnh thẻ cam QT-19]`

Em xin chào cô và các bạn. Em là **Nguyễn Xuân Thành Trung**, mã sinh viên A52455. Em xin trình bày ánh xạ ERD, phụ thuộc hàm và chuẩn hóa. `[nghỉ ngắn]`

Áp dụng năm quy tắc ánh xạ chuẩn, nhóm thu được mười một quan hệ:
- Mười thực thể mạnh chuyển thành mười bảng giữ nguyên khóa chính.
- Các liên kết một – không hoặc một và một – một đặt khóa ngoại kèm `UNIQUE` và `ON DELETE CASCADE`.
- Các liên kết một – nhiều đặt khóa ngoại phía nhiều: lịch sử đơn và món đã bán dùng `RESTRICT` để chống mất dữ liệu; còn tài xế và khuyến mãi tùy chọn dùng `SET NULL`.
- Liên kết đệ quy của `DANH_MUC_MON` thành khóa ngoại tự tham chiếu `ma_danh_muc_cha`, dùng `ON DELETE SET NULL`.
- Liên kết nhiều-nhiều tách thành bảng `CHI_TIET_DON_HANG`, khóa chính phức hợp `ma_don_hang` và `ma_mon`.

Đặc biệt, nhóm đặt `UNIQUE` cặp `ma_don_hang, ma_khach_hang` trên `DON_HANG` để `DANH_GIA` tham chiếu bằng khóa ngoại phức hợp, khóa cứng QT-19 chỉ đúng khách sở hữu đơn mới được đánh giá.

---

### Slide 8 — 5. Phụ thuộc hàm & Chuẩn hóa 3NF/BCNF (`05:05 – 06:25`)
`[Chuyển Slide 8 — chỉ lần lượt 4 thẻ 2×2]`

Nhóm xác định phụ thuộc hàm và khóa dự tuyển cho cả mười một quan hệ; trên slide là bốn bảng tiêu biểu. `[nghỉ ngắn]`

Với `NGUOI_DUNG`, ba khóa dự tuyển là `ma_nguoi_dung`, `email` và `so_dien_thoai` đều xác định toàn bộ bảng; mọi định thức không tầm thường đều là siêu khóa nên đạt Boyce-Codd và ba-NF. `[nghỉ ngắn]`

Với `CHI_TIET_DON_HANG`, số lượng, đơn giá đặt và ghi chú món đều phụ thuộc đầy đủ vào cặp khóa `ma_don_hang, ma_mon`, không có phụ thuộc bộ phận hay bắc cầu nên đạt hai-NF và ba-NF. `[nghỉ ngắn]`

Tương tự ở `DON_HANG` và `DANH_GIA`, cả mười một quan hệ đều đạt ba-NF, trong đó mười bảng đạt Boyce-Codd nội bộ. Vì đã tách sạch từ mô hình ERD nên nhóm không cần phép tách bổ sung nào.

---

### Slide 9 — 6. Giải trình 4 điểm phi chuẩn hóa có kiểm soát (`06:25 – 07:30`)
`[Chuyển Slide 9 — trỏ lần lượt 4 thẻ 1, 2, 3, 4]`

Nhóm giải trình bốn thuộc tính giữ lại có kiểm soát:
- Một, `don_gia_dat` là ảnh chụp giá tại thời điểm đặt theo QT-08, không phải dư thừa bắc cầu vì không phụ thuộc mỗi `ma_mon`.
- Hai, `thanh_tien` dùng cột sinh tự động `GENERATED ALWAYS AS so_luong * don_gia_dat STORED` nên luôn chính xác.
- Ba, `DON_HANG.tong_tien` tránh phải nối ba trăm nghìn dòng chi tiết khi đọc lịch sử một trăm nghìn đơn.
- Bốn, `DANH_GIA.ma_khach_hang` kết hợp khóa ngoại phức hợp để ép cứng QT-19 ở tầng DDL.

Em xin nhường lời cho bạn **Hoàng Gia Huy** trình bày Phần 3.

---

## PHẦN 3: HOÀNG GIA HUY (`07:30 – 11:30`)

### Slide 10 — 7. DDL 6 ràng buộc, Dữ liệu mẫu & 10/10 Test (`07:30 – 08:35`)
`[Chuyển Slide 10 — trỏ thẻ trái rồi sang thẻ xanh ngọc 10/10 PASS]`

Em xin chào cô và các bạn. Em là **Hoàng Gia Huy**, mã sinh viên A52542. Em xin trình bày phần cài đặt PostgreSQL, toàn vẹn, giao dịch và SQL gắn với Đại số quan hệ. `[nghỉ ngắn]`

Tệp `01_ddl.sql` tạo sạch mười một bảng từ cơ sở dữ liệu trống với đủ sáu loại ràng buộc: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` và `DEFAULT`. `[nghỉ ngắn]`

Tệp `02_seed_data.sql` nạp vượt mức ba mươi dòng ở các bảng chính: 35 người dùng, 36 món ăn, 32 đơn hàng, 55 chi tiết và 32 thanh toán. Cả 32 đơn đều khớp tuyệt đối công thức `tong_tien` và số lượt mã `VIP50K` khớp đúng ba đơn. `[nghỉ ngắn]`

Khi chạy `03_constraint_tests.sql` trên PostgreSQL, cả **mười trên mười ca kiểm thử** đều vượt qua, chặn đúng mã lỗi: `23505` cho trùng khóa và QT-15, `23503` cho khóa ngoại, `23502` cho `NOT NULL`, `23514` cho `CHECK`, Test 6 kiểm tra `DEFAULT` bằng subtransaction rollback, và `P0001` từ trigger.

---

### Slide 11 — 8. Toàn vẹn liên bảng & Giao dịch ACID (`08:35 – 09:30`)
`[Chuyển Slide 11 — chỉ thẻ cam Partial Index/Trigger và thẻ xanh khối Q19]`

Với các quy tắc liên bảng, nhóm dùng chỉ mục duy nhất bộ phận `uq_tai_xe_dang_giao` lọc `trang_thai_don = DangGiao` để ép QT-15: một tài xế chỉ giao tối đa một đơn tại cùng thời điểm. Kèm theo là ba trigger PL/pgSQL: chặn món khác nhà hàng ở QT-09; kiểm tra vòng đời trạng thái và buộc tài xế đang `SanSang` khi gán đơn `DangChuanBi` ở QT-13, QT-14; và chỉ cho đánh giá đơn `HoanThanh` ở QT-19. `[nghỉ ngắn]`

Về giao dịch, câu **Q19** bọc cả quy trình đặt đơn trong khối `BEGIN` đến `ROLLBACK`: tạo đơn, chèn chi tiết, trừ lượt khuyến mãi có kiểm tra `ROW_COUNT` — hết lượt sẽ hủy toàn bộ — rồi tạo thanh toán, đảm bảo tính nguyên tử ACID.

---

### Slide 12 — 9. Đại số quan hệ & SQL cơ bản (`09:30 – 10:30`)
`[Chuyển Slide 12 — trỏ lần lượt 3 thẻ Q1, Q4, Q6]`

Nhóm cài đặt **mười chín truy vấn** trong `04_queries.sql`, mỗi câu đều đối chiếu trực tiếp với Đại số quan hệ: `[nghỉ ngắn]`

- **Q1** tra cứu lịch sử đơn của khách mã 1 mới nhất: là phép chọn xích-ma theo mã khách hàng và phép chiếu pi năm cột, trả về 3 dòng.
- **Q4** thống kê doanh thu nhà hàng hoàn thành từ hai trăm nghìn trở lên: chọn đơn `HoanThanh`, nối tự nhiên với `NHA_HANG`, gộp nhóm gam-ma tính số đơn và tổng tiền rồi lọc `HAVING`, ra 8 quán, dẫn đầu là Pizza 4Ps Mini 880 nghìn đồng.
- **Q6** tính điểm đánh giá trung bình bằng phép nối ngoài trái với `DANH_GIA`, giữ cả Bánh Mì Hội An Phố có 0 đánh giá, ra 9 dòng.

---

### Slide 13 — 10. Đại số quan hệ & SQL nâng cao (`10:30 – 11:30`)
`[Chuyển Slide 13 — trỏ lần lượt 4 thẻ Q8, Q18, Q3, Q5]`

Ở nhóm nâng cao:
- **Q8** tìm tài xế `SanSang` chưa có đơn `DangGiao` chính là **phép hiệu**, cài bằng `NOT EXISTS`, trả về 4 tài xế rảnh.
- **Q18** giải bài toán *"tất cả"*: tìm nhà hàng đang mở cửa mà mọi món đều còn món. Đây là **phép chia quan hệ**, cài bằng phủ định kép `NOT EXISTS`, ra 7 quán.
- **Q3** dùng `WITH RECURSIVE` duyệt cây danh mục ba cấp của QT-05, ra 12 dòng kèm đường dẫn.
- **Q5** dùng truy vấn con và `DENSE_RANK` xếp hạng top 5 món bán chạy, dẫn đầu là Mì cay hải sản cấp độ 2 với 5 phần.

Em xin nhường phần cuối cho bạn **Tống Đức Nguyên**.

---

## PHẦN 4: TỐNG ĐỨC NGUYÊN (`11:30 – 15:00`)

### Slide 14 — 11. Thiết kế vật lý, Chỉ mục & Số đo thật (`11:30 – 12:35`)
`[Chuyển Slide 14 — trỏ thẻ trái 4 chỉ mục và thẻ phải bảng số đo trước/sau]`

Em xin chào cô và các bạn. Em là **Tống Đức Nguyên**, mã sinh viên A53619. Em xin trình bày Phần 4: thiết kế vật lý, kho dữ liệu, đánh giá NoSQL và tổng kết. `[nghỉ ngắn]`

Trên tập thử tải **một trăm nghìn đơn** và **ba trăm nghìn chi tiết**, nhóm đặt bốn chỉ mục B-Tree ghép, tiêu biểu là `ma_khach_hang, thoi_gian_dat DESC` theo quy tắc tiền tố bên trái để bỏ bước sắp xếp tốn bộ nhớ. `[nghỉ ngắn]`

Đo thật bằng `EXPLAIN ANALYZE` trên PostgreSQL 19.0:
- Tra cứu lịch sử đơn giảm từ **1,823 xuống 0,084 mili giây**, nhanh gấp **21,7 lần**, giảm từ 288 xuống 13 buffers.
- Lọc món ăn giảm từ **0,964 xuống 0,039 mili giây**, nhanh gấp **24,7 lần**.
- Cả hai đều thấp hơn rất xa ngưỡng 50 mili giây; lệnh `INSERT` và `UPDATE` đạt 0,14 đến 0,33 mili giây khi đã cache plan trigger.

Về sao lưu, nhóm kết hợp `pg_dump` hàng ngày với `pg_basebackup` và WAL để phục hồi theo thời điểm PITR.

---

### Slide 15 — 12. Lược đồ sao & 6 OLAP (`12:35 – 13:30`)
`[Chuyển Slide 15 — trỏ thẻ trái Star Schema và thẻ phải kết quả 6 OLAP]`

Để phân tích mà không ảnh hưởng OLTP, nhóm thiết kế kho dữ liệu schema `dw` dạng **Lược đồ sao**: bảng sự kiện `FACT_CHI_TIET_DAT_MON` ở độ mịn từng dòng món, nối sáu bảng chiều khóa thay thế `sk`. Cây danh mục được làm phẳng vào `DIM_MON_AN` thay vì mô hình Bông tuyết để giảm phép nối. `[nghỉ ngắn]`

Sáu câu OLAP khai thác đủ cả sáu bảng chiều: `ROLLUP` năm – quý – tháng ghi nhận 25 đơn hoàn thành, **2.952.400 đồng doanh thu thuần** sau khi trừ 406.600 đồng khuyến mãi; `CUBE` tách đúng **sáu quận Hà Nội**; cùng xếp hạng nhà hàng theo hạng thành viên, so sánh **17 đơn có mã với 8 đơn không mã**, ngày thường với cuối tuần, và hiệu suất tài xế theo loại xe.

---

### Slide 16 — 13. Đánh giá 7 tiêu chí, NoSQL & Big Data (`13:30 – 14:20`)
`[Chuyển Slide 16 — trỏ thẻ trái PostgreSQL và thẻ phải MongoDB]`

Theo bảy tiêu chí, nhóm chọn **PostgreSQL** vì lược đồ ổn định, đọc chiếm tám mươi phần trăm và bắt buộc ACID cho thanh toán, khuyến mãi, gán tài xế. Nhóm cũng thiết kế thử document MongoDB nhúng chi tiết đơn: đọc nhanh không cần nối nhưng khó ràng buộc liên bảng, khó đồng bộ khi đổi giá hay tên quán. `[nghỉ ngắn]`

Cái giá phải trả là khi lên hàng chục triệu đơn mỗi ngày, một server PostgreSQL sẽ quá tải ghi; khi đó cần phân vùng bảng, đẩy phân tích sang ClickHouse hoặc Data Lake, và tách log GPS sang NoSQL hoặc Redis.

---

### Slide 17 — 14. Tự đánh giá & Lời cảm ơn (`14:20 – 15:00`)
`[Chuyển Slide 17 — giữ màn hình đến hết câu cảm ơn]`

Tóm lại, Nhóm 06 đã hoàn thành bốn mục tiêu: 20 quy tắc sang ERD 11 bảng chuẩn ba-NF và Boyce-Codd; DDL 6 ràng buộc với 10 trên 10 test đạt chuẩn; 19 truy vấn SQL gắn đại số quan hệ; thử tải 100 nghìn đơn đạt dưới 0,1 mili giây sau chỉ mục; và kho dữ liệu sao kèm so sánh NoSQL. Hạn chế còn lại là chưa tích hợp cổng thanh toán thật, GPS thời gian thực và giao diện ứng dụng.

Em xin cảm ơn cô Phạm Thị Kim Hoa và các bạn đã lắng nghe!
