# KỊCH BẢN BẢO VỆ HỘI ĐỒNG 10 – PHẦN CHUNG & PHẦN RIÊNG CỦA VŨ MẠNH HÙNG (BẢN SAU PHẢN BIỆN 21/12)

> **Đề tài:** Xây dựng Nền tảng Data Lakehouse gom đơn đa nền tảng
> **Lịch bảo vệ chính thức:** Thứ 6, ngày **25/12/2026** (Hội đồng 10 – `10p` Slide Hùng + `5p` Demo Hùng/Tùng + **`3p` hỏi đáp mỗi SV ~ 5 câu hỏi ngắn gọn 25–35s/câu**).
> **Nhóm thực hiện (sau khi chia lại việc):** Vũ Mạnh Hùng (`B22DCCN372`) – Lê Thanh Tùng (`B22DCCN766`). *(Bạn Lê Đình Tuấn đã rút khỏi nhóm; phần Bảo mật 5 lớp & Bộ kiểm thử do Hùng nhận lại.)*
> **Quy ước đọc nhanh khi ôn & khi lên bục:**
> - **`[Trả lời miệng – ~30s]`**: Câu lý thuyết/nghiệp vụ chỉ cần trả lời trực diện, không cần mở code.
> - **`(Show code nếu TS. Đặng Ngọc Hùng hỏi: ...)`**: Đặt ngay dưới câu trả lời – mở đúng tab VS Code + chỉ tay vào đúng số dòng nếu thầy Hùng yêu cầu kiểm chứng mã nguồn.
> - **Tài liệu liên kết:** [07_Kịch bản Demo 5 phút bảo vệ hội đồng.md](<./07_Kịch bản Demo 5 phút bảo vệ hội đồng.md>) · [04_Phần của Hùng - Cây mã nguồn Middleware.md](<./04_Phần của Hùng - Cây mã nguồn Middleware.md>) · [04_2_Phần của Hùng - Cây mã nguồn Web Hub.md](<./04_2_Phần của Hùng - Cây mã nguồn Web Hub.md>) · [05_Bản đồ hệ thống, mã nguồn và chia việc.md](<./05_Bản đồ hệ thống, mã nguồn và chia việc.md>)

---

## PHẦN 1. CHÂN DUNG HỘI ĐỒNG 10 (SAU PHẢN BIỆN 21/12) & 5 FILE MỞ SẴN TRÊN IDE

| Giảng viên | Vai trò | Trọng tâm hỏi sau buổi phản biện 21/12 | Cách ứng phó trong 3 phút |
| :--- | :--- | :--- | :--- |
| **GVC.TS. Vũ Văn Thỏa** (`thoavv@ptit.edu.vn`) | **Chủ tịch HĐ & GV Phản biện** | Kiểm tra xem nhóm đã **khép kín vòng đời** theo góp ý 21/12 chưa (Storefront, KM, Kho DB, Thống kê định kỳ), **làm rõ quy trình gom đơn**, khóa chống Deadlock (DAG), phân biệt 3 loại khóa DB và đóng góp thật của từng bạn. | Trả lời thẳng vào ý chính trong 30 giây; nhấn mạnh mọi góp ý 21/12 đã cài chạy thật và đo bằng `50/50` ca test + Hold-out. |
| **TS. Đặng Ngọc Hùng** (`hungdn@ptit.edu.vn`) | **Ủy viên** *(Bộ môn CNPM)* | **Rất hay yêu cầu mở code trực tiếp** để kiểm chứng cơ chế lõi (chống sửa giá, khóa tồn kho, gom kiện, khuyến mãi, chống SQLi, tính nhất quán ERD – code) xem có đúng là sinh viên tự làm hay không. | Luôn mở sẵn **5 tab code trọng điểm** dưới đây; nghe tên cơ chế là bấm tab chỉ đúng tên hàm & số dòng trong 3 giây. |
| **TS. Đỗ Tiến Dũng** (`dungdt@ptit.edu.vn`) | **Ủy viên thư ký & GV Hướng dẫn** | Đặt câu hỏi mở đường cho nhóm chốt giá trị thực tế (Lakehouse 3 tầng, gom kiện xuyên 3 kênh, xử lý xung đột hội thoại, định hướng Hybrid). | Tận dụng trả lời gọn, sắc nét và chốt về giá trị vận hành SME. |

### 5 tab VS Code mở sẵn trước khi lên bục *(phục vụ TS. Đặng Ngọc Hùng hỏi đột xuất)*
1. [`inventory_service.py`](../../ptit-gomdon-middleware/middleware/app/services/inventory_service.py) *(khóa `pg_advisory_xact_lock` + `sorted_skus` chống Deadlock)*
2. [`dispatch.py`](../../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py) *(gom kiện 3 kênh, `FOR UPDATE SKIP LOCKED`, `dispatching`)*
3. [`facebook_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py) *(lõi chat FB/Zalo, khóa `conv:`, fallback DB, ghi Redis sau COMMIT)*
4. [`promotion_service.py`](../../ptit-gomdon-middleware/middleware/app/services/promotion_service.py) *(tính KM server-side, trần 50%, tăng nguyên tử `used_count`)*
5. [`database.py`](../../ptit-gomdon-middleware/middleware/app/core/database.py) *(Pool Singleton, `db_transaction` lồng nhau, 14 bảng & 4 Gold SQL Views)*

---

## PHẦN 2. BỘ 5 CÂU HỎI CHUNG TRỌNG TÂM (`C1–C5` – XÁC SUẤT RA CAO NHẤT)

### C1. Hôm phản biện 21/12 thầy góp ý hệ thống chưa khép kín (chưa có web mua hàng, giỏ hàng, khuyến mãi, kho DB, thống kê định kỳ và chưa rõ quy trình gom đơn) – đến hôm nay nhóm đã hoàn thiện cụ thể những gì?
- **`[Trả lời miệng – ~35s]`** *(Ưu tiên nói mượt câu này – đây là câu chốt điểm với Thầy Thỏa)*
  > *"Thưa thầy, tiếp thu đủ 5 góp ý ngày 21/12, nhóm đã khép kín trọn vẹn vòng đời 6 bước trên sản phẩm chạy thật:*
  > 1. *Nâng cấp thành **AW Storefront (`:8000/`)** có tìm kiếm/lọc 58 mẫu (290 SKU tồn live PostgreSQL), **Giỏ hàng**, chọn giao **Tiêu chuẩn gom đợt** hoặc **Hỏa tốc**, biên nhận và **Tra cứu đơn 6 bước** (`Mã đơn + SĐT`).*
  > 2. *Xây dựng **Động cơ Khuyến mãi (`promotions`)** tự giảm mua nhiều (`BULK1` 10%, `BULK2` 18%) và mã voucher (`AW50`, `XMAS15`) tính 100% server-side kèm tab quản trị.*
  > 3. *Chuyển tồn kho từ file tĩnh sang **PostgreSQL thật (`inventory_items`, sổ cái `stock_movements`, phiếu đóng gói 5 kênh `warehouse_fulfillments`)** có nhập kho và in phiếu A4 1 trang.*
  > 4. *Bổ sung **Gold View thứ 4 (`v_periodic_revenue`)** và tab **Thống kê định kỳ (Tuần/Tháng/Quý)** có so sánh `%` kỳ liền trước, biểu đồ Donut 5 kênh và **xuất CSV (Excel)**.*
  > 5. *Phân rõ quy trình gom đơn và trách nhiệm 3 vai trò: **`staff`** trực chat & chốt đơn nháp -> **`warehouse`** soạn/đóng gói 5 kênh và **gom kiện xuyên 3 kênh tự chủ (`Storefront + FB + Zalo`)** đúng 3 mốc Cut-off khớp ca lấy hàng VietShip (`11:30 / 16:30 / 21:00`), còn Shopee/TikTok tách đơn lẻ -> **`admin`** quản trị tổng hợp và DLQ."*
- *(Chỉ cần trả lời miệng kết hợp chỉ trên màn hình Web Hub; không cần show code.)*

---

### C2. Tên đề tài là *"Data Lakehouse"* nhưng dùng PostgreSQL chứ không dùng Spark, Delta Lake hay MinIO – có bị "gắn mác" không?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, nhóm không làm cụm Big Data phân tán mà áp dụng **kiến trúc Lakehouse gọn nhẹ (Lightweight Lakehouse)** theo chuẩn **Medallion 3 tầng (Bronze – Silver – Gold)** trên PostgreSQL + `JSONB`, phù hợp bài toán xử lý đơn hàng thời gian thực quy mô SME:*
  > - ***Bronze (`raw_orders`):** Lưu nguyên vẹn tải trọng `JSONB` bán cấu trúc từ 5 kênh và callback VietShip để truy vết và tái xử lý.*
  > - ***Silver (13 bảng quan hệ):** Dữ liệu đã làm sạch, chuẩn hóa 290 SKU, khử trùng, áp giao dịch ACID, khóa tồn kho thực, sổ cái kho, phiếu đóng gói và khuyến mãi.*
  > - ***Gold (4 SQL Views `v_orders_by_channel`, `v_chat_conversion_rate`, `v_sync_audit_summary`, `v_periodic_revenue`):** Tổng hợp KPI thời gian thực và thống kê định kỳ.*
  > *Chọn PostgreSQL giúp giữ độ trễ tiếp nhận Webhook `< 100 ms` và khóa tồn kho chặt; sau này dữ liệu lên hàng chục triệu dòng chỉ cần tách tầng Bronze sang Object Storage/Iceberg mà không đổi luồng nghiệp vụ."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: Mở [`database.py` (L178-L409)](../../ptit-gomdon-middleware/middleware/app/core/database.py#L178-L409) chỉ phần tạo 4 bảng mở rộng + 4 `CREATE OR REPLACE VIEW v_*`, hoặc bật `pgweb :8081` chỉ trực tiếp mục Tables & Views.

---

### C3. So với Sapo / Haravan / Pancake hay một web bán hàng CRUD thông thường, hệ thống của nhóm có hàm lượng kỹ thuật và điểm khác biệt gì?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, khác với web CRUD lưu form đồng bộ, hệ thống giải quyết trực tiếp **5 bài toán kỹ thuật hệ thống phân tán và toàn vẹn dữ liệu**:*
  > 1. *Tiếp nhận **Event-Driven `< 100 ms`**, chịu lỗi bằng **RabbitMQ Retry (`1s -> 2s -> 4s`) + DLQ Replay** đảm bảo 0% mất đơn.*
  > 2. ***Khử trùng 3 lớp*** *(Bronze `UNIQUE` – Silver `UNIQUE`/advisory lock – VietShip `X-Idempotency-Key`) và cô lập SĐT sàn bị che `*` bằng `SHA-1`.*
  > 3. ***Bóc tách hội thoại tiếng Việt đa lượt*** *(Regex Delta `0,27 ms/tin` + Redis TTL 24h + fallback PostgreSQL + cảnh báo xung đột không ghi đè).*
  > 4. ***Kiểm soát tranh chấp đồng thời bằng 3 kiểu khóa PostgreSQL*** *(`pg_advisory_xact_lock` chống Deadlock, `pg_try_advisory_lock`, `FOR UPDATE SKIP LOCKED`).*
  > 5. ***Tự chủ dữ liệu 100% theo mô hình Lakehouse 3 tầng*** *và hỗ trợ **gom kiện xuyên 3 kênh tự chủ (`Storefront + FB + Zalo`)** giúp giảm phí ship mà vẫn giữ doanh thu tách bạch từng kênh."*
- *(Chỉ cần trả lời miệng.)*

---

### C4. Tại sao phải tách thành 2 Backend là FastAPI (Python `:8000`) và Web Hub BFF (Node.js `:4000`) thay vì viết gộp vào 1 máy chủ?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy, nhóm áp dụng mẫu **Backend-for-Frontend (BFF)** để tách tải và tách ranh giới bảo mật:*
  > - ***Middleware Python (`:8000`):** Chuyên thu thập Webhook 5 kênh, bóc tách tiếng Việt, chạy Worker RabbitMQ, gom đợt và đồng bộ VietShip – tận dụng hệ sinh thái Python cho xử lý ngôn ngữ.*
  > - ***Web Hub BFF Node.js (`:4000`):** Phục vụ riêng giao diện vận hành (JWT Cookie `HttpOnly`, RBAC 3 vai trò, phân trang, che PII, xuất CSV) và giao tiếp tác vụ nhạy cảm sang `:8000` qua khóa `X-Internal-API-Key`.*
  > *Nhờ tách lớp, khi Webhook sàn đổ dồn về `:8000` sẽ không làm chậm thao tác chốt đơn của nhân viên trên `:4000`, đồng thời cả 2 API vẫn được gom chung trên 1 trang Swagger UI duy nhất tại `:8000/docs`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: Mở [`openapi_builder.py`](../../ptit-gomdon-middleware/middleware/app/core/openapi_builder.py) (ghép spec `:4000` vào `:8000/docs`) và [`ptit-gomdon-web/backend/src/app.js`](../../ptit-gomdon-web/backend/src/app.js) (phân lớp middleware auth + mount route BFF).

---

### C5. Nhóm có 2 thành viên nhưng Hùng thuyết trình chính 10 phút – vậy 2 bạn phân chia đóng góp cụ thể thế nào?
- **`[Trả lời miệng – ~30s]`** *(Khớp bảng 15 đầu mục ở [05_Bản đồ hệ thống, mã nguồn và chia việc.md](<./05_Bản đồ hệ thống, mã nguồn và chia việc.md>))*
  > *"Thưa thầy, nhóm phân công theo 2 trụ cột độc lập rõ ràng:*
  > - ***Em (Vũ Mạnh Hùng):*** *Thiết kế CSDL Lakehouse 3 tầng & 4 Gold Views, AW Storefront, tích hợp Facebook/Zalo Bridge, bộ bóc tách tiếng Việt + Redis, khóa tồn kho chống Deadlock, thuật toán gom đợt Cut-off, động cơ Khuyến mãi, giao diện Web Hub (Hộp thư, Đơn gom, Khuyến mãi, Thống kê), cùng **Bảo mật 5 lớp** và **bộ kiểm thử tự động `50/50` ca + Hold-out**.*
  > - ***Bạn Lê Thanh Tùng:*** *Phụ trách 2 sàn **Shopee & TikTok Shop** (cô lập SĐT `SHA-1`, ánh xạ `sku_mappings`), toàn bộ **hạ tầng RabbitMQ + Retry + DLQ Replay**, **tích hợp 2 chiều VietShip** (Mock `:8001` & máy trạng thái callback 1 chiều), và **module Quản lý Kho 290 SKU, Sổ cái & Phiếu đóng gói 5 kênh**."*
- *(Chỉ cần trả lời miệng; nếu thầy hỏi sâu phần Kho / VietShip / DLQ thì chủ động chuyển mic cho Tùng.)*

---

## PHẦN 2B. CÂU HỎI CHUNG MỞ RỘNG SAU KHI CHIA LẠI VIỆC (`C6–C12` – VOUCHER, THỐNG KÊ, BẢO MẬT, KIỂM THỬ)

> *Nhóm câu hỏi Hội đồng dễ "xoáy" vào khi thấy danh sách thành viên thay đổi và các phân hệ mới bổ sung sau 21/12. Mỗi câu 25–35 giây, trả lời trực diện, sẵn tab code để chứng minh tự làm.*

---

### C6. Danh sách đăng ký ban đầu có 3 thành viên, nay chỉ còn 2 – phần việc của bạn Tuấn được xử lý thế nào và làm sao chứng minh phần đó do nhóm tự làm?
- **`[Trả lời miệng – ~30s]`** *(Trung thực, không đổ lỗi, chốt về sản phẩm)*
  > *"Thưa thầy, bạn Tuấn đã rút khỏi nhóm trước khi hoàn thiện. Hai mảng bạn đảm nhận ban đầu là **Bảo mật 5 lớp** và **Bộ kiểm thử tự động** em đã nhận lại và hoàn thiện toàn bộ; bạn Tùng nhận thêm trọn mảng **Quản lý Kho & Phiếu đóng gói**. Để kiểm chứng, em có thể chạy trực tiếp 2 lệnh kiểm thử ngay tại chỗ (`50/50` ca PASS) và giải thích từng lớp bảo mật trên code, ví dụ đăng nhập tài khoản `staff` rồi gọi API Thống kê sẽ bị chặn `403`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: Chạy `python other/tests/run_full_test_report.py` (Middleware) và `npm test` (thư mục `ptit-gomdon-web/backend`), mở [`authMiddleware.js` (L49-L77)](../../ptit-gomdon-web/backend/src/middleware/authMiddleware.js#L49-L77).

---

### C7. Khi khách vừa mua nhiều món (được `BULK`) vừa nhập voucher (`AW50` / `XMAS15`) thì hệ thống cộng dồn khuyến mãi thế nào? Có nguy cơ giảm quá tay không?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, `calculate_order_pricing()` tính theo đúng 3 bước cố định phía server:*
  > 1. *Chọn **1 bậc mua nhiều tốt nhất** (không cộng 2 bậc): từ 2 món giảm 10% tối đa 150.000đ (`BULK1`), từ 4 món giảm 18% tối đa 400.000đ (`BULK2`).*
  > 2. *Voucher được tính **trên số tiền còn lại sau BULK** và phải thỏa đơn tối thiểu: `AW50` giảm 50.000đ cho đơn từ 400.000đ, `XMAS15` giảm 15% tối đa 200.000đ cho đơn từ 300.000đ.*
  > 3. *Tổng giảm luôn bị **chặn trần 50% tiền hàng**, nên dù cấu hình sai cũng không bao giờ bán lỗ quá nửa giá trị đơn. Ví dụ 4 áo 300.000đ = 1.200.000đ: BULK2 giảm 216.000đ, còn 984.000đ, XMAS15 giảm thêm 147.600đ, tổng giảm 363.600đ vẫn dưới trần 600.000đ."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`promotion_service.py` (L123-L245)](../../ptit-gomdon-middleware/middleware/app/services/promotion_service.py#L123-L245): chỉ chọn `best_bulk` (`L156-L170`), `after_bulk` (`L196-L197`) và trần `subtotal * 0.5` (`L201-L205`).

---

### C8. Quản trị viên quản lý vòng đời voucher ra sao? Khi nào được xóa, khi nào chỉ được tạm dừng, và voucher hết hạn / hết lượt thì xử lý thế nào?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, tab Khuyến mãi chỉ dành cho `admin`, hỗ trợ đủ Tạo – Sửa – Tạm dừng/Kích hoạt – Xóa:*
  > - ***Xóa cứng*** *chỉ cho phép khi mã **chưa từng được dùng** (`used_count = 0`); mã đã phát sinh đơn bị chặn `409` và chỉ được **Tạm dừng** để giữ đối soát doanh thu và lịch sử đơn.*
  > - ***Hết hạn:*** *mỗi mã có `starts_at / ends_at`; ngoài khung thời gian thì máy chủ tự loại khỏi danh sách áp dụng, không cần ai tắt tay.*
  > - ***Hết lượt:*** *lượt dùng chỉ tăng bằng câu lệnh nguyên tử `UPDATE ... SET used_count = used_count + 1 WHERE used_count < usage_limit` trong cùng giao dịch chốt đơn, nên 2 khách cùng dùng lượt cuối thì chỉ 1 người thành công, người còn lại nhận `409 PROMOTION_EXHAUSTED`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`promotionController.js` (L155-L176)](../../ptit-gomdon-web/backend/src/controllers/promotionController.js#L155-L176) (chặn xóa `409`) và [`promotion_service.py` (L43-L50, L247-L268)](../../ptit-gomdon-middleware/middleware/app/services/promotion_service.py#L43-L50) (lịch hiệu lực & tăng lượt nguyên tử).

---

### C9. Tab Thống kê chọn Theo Tuần / Tháng / Quý thì kỳ được tính từ ngày nào đến ngày nào? Badge `%` so với kỳ trước so với khoảng nào?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, máy chủ BFF tự căn biên trọn kỳ trước khi truy vấn, không phụ thuộc ngày người dùng chọn lẻ:*
  > - ***Tuần:*** *từ **Thứ 2 đến Chủ nhật**, giới hạn tối đa 12 tuần gần nhất vì đây là so sánh ngắn hạn; trục hoành hiện dạng `20-26/10`.*
  > - ***Tháng:*** *từ ngày **01 đến ngày cuối tháng** (28/29/30/31 đúng lịch); trục hoành hiện `10, 11, 12`.*
  > - ***Quý:*** *từ ngày đầu quý đến **31/03, 30/06, 30/09, 31/12**; trục hoành hiện `Quý 1..4`.*
  > *Kỳ so sánh là **kỳ liền trước có cùng số tuần/tháng/quý** (ví dụ chọn 6 tháng 7–12 thì so với 6 tháng 1–6), công thức `(hiện tại - kỳ trước) / kỳ trước × 100%`; nếu kỳ trước bằng 0 thì hiện nhãn `Kỳ mới` thay vì chia cho 0. Các mốc không có đơn vẫn được điền 0 để biểu đồ liên tục."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`orderAnalyticsController.js`](../../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js): chỉ `alignRangeToPeriod()`, `computePreviousRange()`, `buildCompleteSeries()` và `calcDeltaPct()`.

---

### C10. Các chỉ số trên thẻ KPI như Doanh thu thuần, AOV, Kiện gộp tiết kiệm và Tỷ lệ chuyển đổi chat được tính thế nào? Đơn hủy, đơn hoàn, đơn nháp có bị tính vào không?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, toàn bộ tính trên tầng Gold và **loại hẳn đơn `cancelled` / `returned`**, riêng Top SKU loại thêm đơn nháp `draft`:*
  > - ***Doanh thu thuần*** *= tổng `total_amount` của đơn hợp lệ, tức đã trừ khuyến mãi; dòng "Ưu đãi KM" hiện riêng tổng tiền đã giảm.*
  > - ***AOV (giá trị đơn trung bình)*** *= Doanh thu thuần / Số đơn hợp lệ, dùng để đo hiệu quả chương trình mua nhiều.*
  > - ***Kiện gộp tiết kiệm*** *= số đơn có vận đơn - số mã vận đơn khác nhau; ví dụ 2 đơn Storefront + Zalo chung 1 mã vận đơn thì tiết kiệm 1 kiện.*
  > - ***Tỷ lệ chuyển đổi chat*** *= số hội thoại FB/Zalo phát sinh ít nhất 1 đơn hợp lệ / tổng hội thoại.*
  > *Vì dùng SQL View nên khi VietShip báo hoàn hàng, doanh thu kỳ tương ứng tự giảm ngay mà không cần chạy lại báo cáo."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`database.py` (L318-L409)](../../ptit-gomdon-middleware/middleware/app/core/database.py#L318-L409) (4 Gold Views) và `fetchPeriodicDataset()` trong [`orderAnalyticsController.js`](../../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js).

---

### C11. Bộ kiểm thử `50/50` ca và tập Hold-out 50 kịch bản được xây dựng thế nào? Có phải chỉ viết test cho "đẹp số" không?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, 2 bộ có mục đích khác nhau:*
  > - ***Bộ `50/50` ca*** *(24 Python + 26 Node.js BFF) là kiểm thử chức năng, ánh xạ 1–1 với `FR-01..FR-21` và 4 nhóm NFR: tiếp nhận 5 kênh, khử trùng, khóa tồn kho đồng thời, khuyến mãi, gom kiện, callback VietShip, RBAC 3 vai trò, HMAC sai chữ ký trả `403` và DLQ. Hạ tầng ngoài như DB, RabbitMQ được giả lập nên chạy offline chỉ khoảng 6 giây.*
  > - ***Hold-out 50 kịch bản*** *đo độ chính xác bộ bóc tách tiếng Việt, viết mới hoàn toàn và **không sửa luật theo tập đo**. Nhóm công bố cả kết quả xấu: 10 ca khó ngoài biên Regex đạt 0/10 khớp trọn vẹn, chính là cơ sở cho hướng Hybrid Regex + LLM."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: Mở `other/tests/run_full_test_report.py`, `other/tests/eval_extractor_holdout.py` và `ptit-gomdon-web/backend/tests/run_all.js`, chạy trực tiếp trước Hội đồng.

---

### C12. Với 3 vai trò `staff / warehouse / admin`, mỗi vai trò bị chặn những gì? Nếu nhân viên tự gõ URL hoặc gọi thẳng API Middleware `:8000` thì sao?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy, phân quyền được kiểm tra **ở máy chủ BFF**, giao diện chỉ ẩn tab cho gọn:*
  > - ***`staff`*** *chỉ dùng Hộp thư chat và Đơn gom (chốt/hủy đơn nháp, áp voucher); gọi API Kho, Gom đợt, Khuyến mãi, Thống kê, DLQ đều bị `403`.*
  > - ***`warehouse`*** *dùng Tồn kho, Sổ cái, Phiếu đóng gói, Gom đợt và Hỏa tốc; bị `403` ở Chat, quản trị Khuyến mãi, Thống kê và DLQ.*
  > - ***`admin`*** *toàn quyền cả 5 tab, Replay DLQ và xuất CSV.*
  > *Nếu gọi thẳng `/internal/*` hay `/admin/*` trên cổng `:8000` mà không có khóa `X-Internal-API-Key` thì bị chặn `401`; phiên đăng nhập nằm trong Cookie `HttpOnly; SameSite=Strict` nên JavaScript không đọc được token, và sai mật khẩu quá 5 lần / 60 giây bị khóa `429`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`authMiddleware.js` (L49-L77)](../../ptit-gomdon-web/backend/src/middleware/authMiddleware.js#L49-L77) (`requireRoles`, `requireAdmin`, `requireWarehouseOrAdmin`) và [`security.py` (L68-L76)](../../ptit-gomdon-middleware/middleware/app/core/security.py#L68-L76) (`require_internal_api_key`).

---

## PHẦN 3. BỘ 5 CÂU HỎI RIÊNG XÁC SUẤT CAO NHẤT CHO HÙNG (`R1–R5` – TRỌN 3 PHÚT)

> *Đây là **5 câu xương sống bắt buộc thuộc lòng** (mỗi câu 30–35 giây = vừa khít 3 phút hỏi đáp cá nhân), bao phủ toàn bộ lõi kỹ thuật khó nhất trong phần của Hùng.*

---

### R1. *(Mục 6 – Tồn kho & Concurrency)* Khi khách trên Storefront và nhân viên chốt đơn Zalo mua cùng 1 SKU còn 1 cái cuối, hệ thống chống bán âm kho và chống Deadlock thế nào?
- **`[Trả lời miệng – ~35s]`**
  > *"Thưa thầy, cả hai cửa vào (`Middleware` khi đặt Storefront và `BFF` khi nhân viên chốt đơn chat) đều mở PostgreSQL Transaction và dùng cùng 1 cơ chế:*
  > 1. ***Chống bán vượt tồn (Overselling):*** *Lấy khóa nguyên tử `pg_advisory_xact_lock(hashtext(sku))` cho từng SKU, rồi tính tồn khả dụng động bằng `inventory_items.base_stock - SUM(order_items có trạng thái NOT IN ('draft','cancelled','returned'))` (riêng phía Storefront còn trừ luôn số lượng đơn đang ở `raw_orders(pending)` chưa qua Worker). Ai vào sau phải chờ giao dịch trước `COMMIT`, đọc lại thấy thiếu sẽ lập tức `ROLLBACK` và trả `409 INSUFFICIENT_STOCK`.*
  > 2. ***Chống Deadlock (Chứng minh DAG):*** *Trước khi gọi khóa, danh sách SKU bắt buộc được **sắp xếp tăng dần (`sorted_skus`)**. Nhờ đó mọi cạnh trong đồ thị chờ (Wait-for Graph) chỉ đi một chiều từ mã nhỏ đến mã lớn, tạo thành **đồ thị có hướng không chu trình (DAG)** nên triệt tiêu 100% Deadlock kể cả khi 2 đơn đặt chéo `[A, B]` và `[B, A]`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**:
  - Mở [`inventory_service.py` (L84-L148)](../../ptit-gomdon-middleware/middleware/app/services/inventory_service.py#L84-L148): chỉ thẳng `L90` (`sorted_skus = sorted(requested.keys())`), `L91-L92` (`pg_advisory_xact_lock(hashtext(%s))`), `L96-L103` (đọc `inventory_items.base_stock`), `L106-L135` (trừ `sold_qty` + `raw_orders pending`).
  - Mở đối chứng bên BFF tại [`catalogService.js` (L127-L165)](../../ptit-gomdon-web/backend/src/services/catalogService.js#L127-L165): chỉ `sortedSkus = Object.keys(qtyBySku).sort()` và vòng lặp `pg_advisory_xact_lock`.

---

### R2. *(Mục 7 – Gom đợt Cut-off & 3 kiểu khóa DB)* Tại sao chỉ gom kiện cho 3 kênh (`Storefront + FB + Zalo`) mà không gom Shopee/TikTok? Làm sao chống đẩy trùng khi Cron Cut-off và Hỏa tốc chạy cùng lúc, và doanh thu 5 kênh có bị lệch không?
- **`[Trả lời miệng – ~35s]`**
  > *"Thưa thầy, có 4 điểm rõ ràng:*
  > 1. ***Phạm vi gom kiện:*** *Chỉ gom 3 kênh shop tự chủ (`Storefront tiêu chuẩn + Facebook + Zalo`) vì cùng có SĐT thật và cùng giao qua VietShip; còn **Shopee và TikTok tuyệt đối khóa đơn lẻ** do sàn tự cấp tem vận đơn riêng và che SĐT bằng dấu `*`.*
  > 2. ***Tiêu chí gom & doanh thu:*** *Gom theo khóa `(customer_id, địa chỉ đã bỏ dấu/cắt trùng tên tỉnh, city)`; nếu cùng khách nhưng khác địa chỉ thì tự tách 2 kiện và hiện cảnh báo vàng. Khi gom 2 đơn thành 1 kiện, cả 2 dòng `orders` chỉ **dùng chung `tracking_code`**, còn `source_channel` và `total_amount` giữ nguyên nên doanh thu từng kênh ở tầng Gold tuyệt đối không lệch.*
  > 3. ***3 kiểu khóa chống tranh chấp:*** *Lịch tự động Cut-off (`11:30 / 16:30 / 21:00`) dùng **`pg_try_advisory_lock(88002026)`** để nhiều Worker không chạy lặp đợt; lúc lấy đơn dùng **`FOR UPDATE SKIP LOCKED`** rồi chuyển sang trạng thái trung gian **`dispatching`** và `COMMIT` nhả khóa DB trước khi gọi HTTP VietShip. Nếu lúc đó bấm Hỏa tốc cùng đơn sẽ nhận `409 Conflict`.*
  > 4. ***An toàn khi VietShip lỗi `503`:*** *Hệ thống lập tức hoàn trạng thái từ `dispatching` về lại `processing` và ghi `sync_audit_logs('failed')` để đẩy lại, không bao giờ kẹt đơn."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**:
  - Mở [`grouping.py` (L9, L25-L31, L76-L98)](../../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/grouping.py#L9-L98): chỉ `MARKETPLACE_CHANNELS = ("shopee", "tiktok")`, `normalize_address_key()` và khóa `("group", ...)`.
  - Mở [`dispatch.py` (L112-L149, L188-L216)](../../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L112-L149): chỉ `FOR UPDATE SKIP LOCKED`, đổi `dispatching`, hoàn về `processing` khi lỗi (`L143-L149`) và chặn `409` ở `express_push_order()`.
  - Mở [`batch_scheduler.py` (L31-L41)](../../ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py#L31-L41): chỉ `pg_try_advisory_lock(88002026)`.

---

### R3. *(Mục 5 – Bóc tách tiếng Việt, Redis & Xung đột)* Tại sao dùng Regex + Redis thay vì gọi AI/LLM bóc tách tin nhắn? Nếu khách nhắn dồn dập, Redis sập, hoặc nhắn SĐT/địa chỉ mâu thuẫn với đơn nháp thì xử lý ra sao?
- **`[Trả lời miệng – ~35s]`**
  > *"Thưa thầy, trên danh mục đóng 290 SKU, nhóm chọn **Regex Delta + Redis Slot-Filling** vì kết quả tất định (không ảo giác mã áo), tốc độ thực đo **`0,27 ms/tin`**, chi phí `0đ`, không đẩy PII ra ngoài và đạt **Micro-Precision `96,89%`, Micro-F1 `92,18%`** trên tập Hold-out 50 kịch bản (10/10 câu hỏi tư vấn không sinh đơn rác).*
  > - ***Nhắn dồn dập & chống lệch Redis–DB:*** *Mọi xử lý 1 tin nhắn nằm trong `db_transaction(advisory_lock_key=f"conv:{channel}:{sender_id}")` nên tin đến sát nhau chạy tuần tự; lệnh `save_draft_context()` lên Redis luôn đặt **sau khi PostgreSQL đã `COMMIT`**.*
  > - ***Khi Redis sập:*** *`_hydrate_context()` tự động **fallback đọc lại 6 tin nhắn gần nhất trong PostgreSQL** (từ mốc đơn đóng gần nhất) để tái dựng ngữ cảnh.*
  > - ***Khi khách nhắn SĐT/địa chỉ mâu thuẫn:*** *Không tự ghi đè âm thầm mà đẩy vào mảng `conflicts` hiện nút `[Áp dụng]` / `[Bỏ qua]` trên Web Hub; khi nhân viên áp dụng SĐT mới, `syncCustomerPhoneInTx()` xử lý đủ 3 nhánh (gộp hồ sơ nếu SĐT đã tồn tại, sửa thẳng nếu khách mới, hoặc tạo hồ sơ mới nếu khách cũ đã có lịch sử đơn)."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**:
  - Mở [`facebook_handler.py` (L43-L75, L108, L226-L230)](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L43-L108): chỉ fallback 6 tin DB (`L64-L68`), khóa `conv:{channel}:{sender_id}` (`L108`) và `save_draft_context()` nằm ngoài `with db_transaction` (`L227-L229`).
  - Mở [`merger.py` (L52-L74)](../../ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py#L52-L74) (mảng `conflicts`) và [`customerPhoneSync.js` (L55-L155)](../../ptit-gomdon-web/backend/src/services/customerPhoneSync.js#L55-L155) (3 nhánh hợp nhất SĐT).

---

### R4. *(Mục 1 & 10 – Storefront, Khuyến mãi & Chống lộ PII)* Làm sao chống khách mở F12 sửa giá hoặc sửa số tiền giảm giá, chống vượt lượt dùng voucher (`usage_limit`), và chống lộ PII khi tra cứu đơn không cần đăng nhập?
- **`[Trả lời miệng – ~35s]`**
  > *"Thưa thầy, nhóm chặn từ gốc ở tầng máy chủ:*
  > 1. ***Chống sửa giá & sửa khuyến mãi F12:*** *Cả API Storefront và BFF **bỏ qua toàn bộ đơn giá và tiền giảm từ trình duyệt gửi lên**; server chỉ nhận `(sku, quantity, promotion_code)`, tra đơn giá chuẩn từ bảng `inventory_items`, tính lại ưu đãi mua nhiều (`BULK1`/`BULK2`) + voucher trong `promotion_service` kèm **trần giảm tối đa 50%**.*
  > 2. ***Chống vượt lượt dùng voucher khi nhiều người đặt cùng lúc:*** *Trong cùng transaction khóa tồn kho, chạy câu lệnh nguyên tử `UPDATE promotions SET used_count = used_count + 1 WHERE used_count < usage_limit RETURNING ...`; nếu hết lượt lập tức ném lỗi và `ROLLBACK` toàn bộ đơn. Ngoài ra mã đã phát sinh `used_count > 0` bị chặn xóa cứng (`409`), chỉ cho Tạm dừng để bảo toàn đối soát.*
  > 3. ***Tra cứu đơn không cần đăng nhập vẫn bảo mật PII:*** *Bắt buộc khớp đồng thời **Mã đơn (hoặc mã vận đơn) + SĐT đặt hàng** (sai 1 trong 2 trả `404` chung), hoặc đi qua **link 1 chạm ký `HMAC-SHA256`** (`?track=...&token=...`), và dữ liệu trả về tự động che bớt SĐT/địa chỉ."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**:
  - Mở [`promotion_service.py` (L123-L268)](../../ptit-gomdon-middleware/middleware/app/services/promotion_service.py#L123-L268): chỉ `calculate_order_pricing()` (trần 50% tại `L203-L205`) và `consume_promotion_usage_in_cur()` (`L247-L268`).
  - Mở [`promotionController.js` (L155-L176)](../../ptit-gomdon-web/backend/src/controllers/promotionController.js#L155-L176): chỉ chặn xóa cứng `409` khi `used > 0`.
  - Mở [`landing_page.py` (L253-L320)](../../ptit-gomdon-middleware/middleware/app/api/landing_page.py#L253-L320): chỉ `track_landing_order()` bắt khớp `matched_phone` hoặc `matched_token` (`verify_order_track_token`).

---

### R5. *(Mục 12 & 14 – Lakehouse 4 Gold Views, Thống kê kỳ trước & Chống SQLi)* Giải thích 4 Gold Views (và badge `%` tăng/giảm kỳ trước ở tab Thống kê), tại sao dùng SQL View thay vì bảng vật lý? Tìm kiếm ngày giờ VN và sắp xếp `sortBy` chống SQL Injection thế nào?
- **`[Trả lời miệng – ~35s]`**
  > *"Thưa thầy:*
  > 1. ***4 Gold SQL Views:*** *`v_orders_by_channel` (sản lượng & doanh thu sạch 5 kênh, đã loại đơn hủy/hoàn), `v_chat_conversion_rate` (tỷ lệ chuyển đổi chat FB/Zalo), `v_sync_audit_summary` (tỷ lệ thành công 2 chiều đẩy đi và callback VietShip) và `v_periodic_revenue` (gom theo ngày/tuần/tháng/quý). Dùng SQL View ở quy mô SME giúp **không nhân bản dữ liệu và không bị trễ số** (đơn hoàn `returned` lập tức trừ doanh thu); khi dữ liệu lớn chỉ cần đổi sang `MATERIALIZED VIEW`.*
  > 2. ***Badge `%` tăng/giảm trên thẻ KPI Thống kê:*** *So sánh kỳ đang lọc (đã căn trọn tuần/tháng/quý) với **kỳ liền trước có cùng số tuần/tháng/quý** trên cùng bộ lọc kênh (`(hiện tại - kỳ trước) / kỳ trước * 100%`).*
  > 3. ***Tìm kiếm giờ VN & Chống SQLi ở `sortBy`:*** *Ép múi giờ tường minh `AT TIME ZONE 'Asia/Ho_Chi_Minh'` + tham số hóa `$1, $2...`; riêng cột sắp xếp `sortBy` không bind parameter được nên chặn cứng bằng **danh sách trắng `ORDER_SORT_COLUMNS`** – mọi chuỗi lạ tự fallback về `created_at`."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**:
  - Mở [`database.py` (L18-L71, L318-L409)](../../ptit-gomdon-middleware/middleware/app/core/database.py#L318-L409): chỉ 4 `CREATE OR REPLACE VIEW v_*` *(nếu thầy hỏi thêm `get_db_pool` / `db_transaction`: giải thích Double-Checked Locking Singleton ở `L18-L33` và giao dịch lồng nhau bằng `ContextVar _active_tx_cur` ở `L36-L70` để tránh cạn pool 20 kết nối và không commit sớm)*.
  - Mở [`orderAnalyticsController.js`](../../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js): chỉ `computePreviousRange()` và `calcDeltaPct()` *(kỳ trước nay tính theo cùng số tuần/tháng/quý, xem C9)*.
  - Mở [`orderQueryBuilder.js` (L3-L60)](../../ptit-gomdon-web/backend/src/controllers/orderController/orderQueryBuilder.js#L3-L60): chỉ `ORDER_SORT_COLUMNS` và `AT TIME ZONE 'Asia/Ho_Chi_Minh'`.

---

## PHẦN 4. BỘ 7 CÂU DỰ PHÒNG NHANH PHẦN CỦA HÙNG (`P1–P7` – CÁC MỤC CÒN LẠI & 3 VÙNG MÌN)

### P1. *(Mục 2 – Facebook Async)* Tại sao route `POST /inbound/facebook/webhook` dùng `async def` + `run_in_threadpool`, còn gọi Graph API lại đặt ngoài `db_transaction`?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy, bọc I/O đồng bộ (`save_to_bronze`, `publish_order_event`) trong `run_in_threadpool` giúp không block event loop của Uvicorn khi nhiều Webhook Meta đổ về cùng lúc. Còn việc đưa `fetch_facebook_user_profile()` ra ngoài `db_transaction` để tuyệt đối không giữ kết nối pool và khóa `pg_advisory_xact_lock` trong lúc chờ mạng gọi `graph.facebook.com` (có thể tốn tới 4s timeout)."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`api/social/facebook.py` (L41-L115)](../../ptit-gomdon-middleware/middleware/app/api/social/facebook.py#L41-L115) & [`facebook_handler.py` (L96-L108)](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L96-L108).

---

### P2. *(Mục 3 – Zalo Bridge)* Tại sao Zalo dùng cầu nối `zca-js` Bridge (`:5000`)? Chặn lặp self-echo và demo offline thế nào?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy, Zalo OA chính thức cần giấy phép doanh nghiệp và gói trả phí để mở Webhook 2 chiều, nên nhóm tách 1 cầu nối `zalo-bridge` (`:5000`) dùng `zca-js` đăng nhập QR, đồng thời `api/social/zalo.py` hỗ trợ sẵn cả định dạng Zalo OA chuẩn để sau này nâng cấp không sửa lõi. Chặn lặp self-echo 3 lớp (`selfListen: false` + `msg.isSelf` + lọc `is_self`/`oa_send` trên FastAPI), và có sẵn `POST :5000/zalo/simulate` tự ký `HMAC-SHA256` để demo 100% offline."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`zalo-bridge/index.js` (L123-L215)](../../ptit-gomdon-middleware/zalo-bridge/index.js#L123-L215) & [`api/social/zalo.py` (L20-L35)](../../ptit-gomdon-middleware/middleware/app/api/social/zalo.py#L20-L35).

---

### P3. *(Mục 7 & 14 – FIFO Notify & Hủy đơn nháp sạch)* Tại sao báo mã vận đơn qua hàng đợi FIFO riêng (`0,25s`)? Và vì sao hủy đơn nháp (`draft`) thì xóa cứng còn hủy đơn chờ gom (`processing`) lại giữ trạng thái `cancelled`?
- **`[Trả lời miệng – ~30s]`**
  > *"Thưa thầy:*
  > 1. *Tách hàng đợi `notifications.outbound.queue` với nhịp `0,25s` (Bulkhead Pattern) để đẩy lô 50 kiện không treo giao diện và tránh Rate Limit 429 của Meta/Zalo; mỗi kiện gộp chỉ nhắn 1 tin tổng hợp gắn khóa `UNIQUE` `NOTIFY_TRACK_{tracking_code}` chống nhắn trùng kể cả khi Replay.*
  > 2. *Với hủy đơn: đơn `draft` chưa chốt, chưa giữ kho và chưa phát sinh phiếu kho nên **`DELETE` thẳng khỏi `orders`** để không tạo rác trong Đơn gom hay làm sai tỷ lệ hủy ở Thống kê (log gốc vẫn còn nguyên ở Bronze `raw_orders`); còn đơn `processing` đã giữ kho và có phiếu kho nên **giữ trạng thái `cancelled`** làm vết kiểm toán, đồng thời xóa phiếu kho đang chờ soạn và ghi sổ cái `cancel_restore` hoàn tồn."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`notification_service.py` (L142-L213)](../../ptit-gomdon-middleware/middleware/app/services/notification_service.py#L142-L213) & [`orderMutationController.js` (L378-L433)](../../ptit-gomdon-web/backend/src/controllers/orderController/orderMutationController.js#L378-L433).

---

### P4. *(Mục 14 – Ảnh offline, 3 vai trò & Polling 5s)* Tại sao tải 220 ảnh về local, tại sao dùng Polling 5s thay vì WebSocket, và tại sao không làm đăng ký nhiều kho lấy hàng?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy: (1) Lưu 220 ảnh nén nội bộ (`~12,8 MB`) bảo đảm Storefront và bảng Kho chạy mượt **100% offline** không vỡ ảnh khi mạng phòng bảo vệ chập chờn; (2) Với đội trực 2–10 nhân viên SME, Polling 5s nhẹ, tự hồi phục tốt khi mất mạng hơn WebSocket stateful và có thể đổi sang SSE/WebSocket khi mở rộng; (3) Trọng tâm đề tài là gom đơn đa kênh và đồng bộ tồn kho chính xác giữa 5 nguồn nên nhóm cố định 1 kho trung tâm (`WH-HN-01`) trên phiếu đóng gói và xếp đa kho / đa cửa hàng vào hướng phát triển."*
- *(Chỉ cần trả lời miệng.)*

---

### P5 *(VÙNG MÌN #1)*. Báo cáo (`Hình 2.3`, `Bảng 2.5`) có nhắc tự ẩn bình luận Facebook chứa SĐT – trong code đã cài chưa?
- **`[Trả lời miệng – ~30s]`** *(Trung thực 100%, tuyệt đối không vòng vo)*
  > *"Thưa thầy, em xin báo cáo thẳng thắn: phần ẩn bình luận công khai nhóm đặt ở nhánh mở rộng tùy chọn (`opt`/`<<Extend>>`) trong pha phân tích Chương 2. Khi tích hợp thật trên Meta Developers bằng tài khoản sinh viên, Meta chỉ mở quyền `pages_messaging` cho Messenger 2 chiều; còn để nhận sự kiện `feed` bình luận và gọi `POST /{comment_id}?is_hidden=true`, Meta bắt buộc quyền **`pages_manage_engagement`** qua Business App Review có xác minh doanh nghiệp. Vì vậy bản chạy thật hoàn thiện 100% luồng Messenger, còn hàm bắt SĐT (`extract_phone`) đã sẵn sàng gắn thêm nhánh `entry.changes` khi có quyền doanh nghiệp ạ."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: Mở [`api/social/facebook.py` (L52-L67)](../../ptit-gomdon-middleware/middleware/app/api/social/facebook.py#L52-L67) chỉ rõ đang đọc `entry.messaging + entry.standby`, và nói rõ chỉ cần thêm `entry.changes` ở `schemas/facebook.py` + gọi Graph API `is_hidden=True` ở `facebook_service.py`.

---

### P6 *(VÙNG MÌN #2)*. Trên ERD, tại sao 2 bảng `sku_mappings` và `channel_configs` đứng độc lập không có khóa ngoại nối bảng khác?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy: `sku_mappings` là bảng từ điển ánh xạ mã sàn (`3.190` dòng) chỉ dùng lúc Worker chuyển đổi – không nối FK từ `order_items` để nếu sau này sàn đổi mã hoặc xóa dòng mapping thì lịch sử đơn đã bán vẫn bất biến. Còn `channel_configs` là bảng thiết kế sẵn cho hướng mở rộng đa cửa hàng (Multi-tenant), hiện ở phạm vi 1 cửa hàng nhóm nạp khóa bí mật từ `.env` qua `config.py` để tách thông tin nhạy cảm khỏi DB."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`init_db.sql` (L98-L114)](../../ptit-gomdon-middleware/middleware/init_db.sql#L98-L114).

---

### P7 *(VÙNG MÌN #3)*. Tại sao khi đẩy lô VietShip bị lỗi `503` không đẩy vào DLQ như nhánh vẽ gộp trên `Hình 2.7`? Và sao bản demo có 3 vai trò + Thống kê Theo Quý hơi khác tờ Word tóm tắt?
- **`[Trả lời miệng – ~25s]`**
  > *"Thưa thầy: (1) Vì thao tác gom đợt có thể bấm đồng bộ từ giao diện nên khi VietShip trả lỗi `503`, `dispatch.py` hoàn ngay đơn từ `dispatching` về lại `processing` và ghi `sync_audit_logs('failed')` (đúng `Bảng 2.9 Ngoại lệ 4`) để quản lý kho thấy ngay đơn quay lại hàng chờ bấm đẩy lại; còn `orders.dlq.queue` đảm nhiệm lưu lỗi cho toàn bộ tiến trình bất đồng bộ chạy ngầm trong Worker. (2) Sau khi gửi tờ tóm tắt Word hôm 22/12, nhóm tiếp tục hoàn thiện sâu thêm trong 2 ngày cuối nên tách thêm riêng vai trò **`warehouse`** (thành 3 vai trò) và nâng cấp Thống kê lên **`Tuần / Tháng / Quý`** có so sánh `%` kỳ trước ạ."*
- **`(Show code nếu TS. Đặng Ngọc Hùng hỏi)`**: [`dispatch.py` (L143-L149)](../../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L143-L149) & [`authController.js` (L16-L36)](../../ptit-gomdon-web/backend/src/controllers/authController.js#L16-L36).
