# HỆ THỐNG HÓA KIẾN THỨC KỸ THUẬT CỐT LÕI (BẢO VỆ ĐATN PTIT)

> Tài liệu hệ thống hóa **6 mảng kỹ thuật lõi** theo đúng thứ tự ôn nhanh trước Hội đồng 10, gắn trực tiếp tới **file mã nguồn hiện tại** và **cách kiểm chứng trực quan** (`F12`, `pgweb :8081`, `RabbitMQ :15672`).

---

## 1. Cơ chế Bảo mật 5 lớp (Chữ ký, JWT Cookie, RBAC 3 vai trò, PII & Chống SQLi)

### Lớp 1 – Xác thực người dùng (`bcrypt` + Brute-force Redis + `JWT` Cookie `HttpOnly`)
* **Băm mật khẩu `bcrypt` & Chống dò tài khoản:** [`authController.js` (L14-L88)](../../ptit-gomdon-web/backend/src/controllers/authController.js#L14-L88).
  * `.env` chỉ lưu chuỗi băm `$2b$10$...` (cost factor = 10, tự trộn muối `salt`).
  * Dù sai `username`, hệ thống vẫn chạy `bcrypt.compare` với `DUMMY_BCRYPT_HASH` để giữ thời gian phản hồi đồng nhất (chống dò tên tài khoản), kết hợp Redis khóa **`429 Too Many Requests`** khi sai quá **5 lần / 60 giây**.
* **`JWT` trong Cookie `HttpOnly; SameSite=Strict`:** [`authMiddleware.js` (L1-L55)](../../ptit-gomdon-web/backend/src/middleware/authMiddleware.js#L1-L55).
  * Đăng nhập thành công -> BFF ký JWT `{ sub: username, role, display_name, exp: 12h }` bằng `JWT_SECRET` và đặt vào cookie **`gomdon_token`** (không dùng `localStorage`).
  * `httpOnly: true` -> JavaScript trình duyệt không đọc được (chống **XSS**); `sameSite: 'strict'` -> chặn gửi chéo trang (chống **CSRF**).
  * *Kiểm chứng nhanh:* `F12` -> **Application** -> **Cookies** -> kiểm tra `gomdon_token` có tích `HttpOnly` & `SameSite=Strict`.

### Lớp 2 – Phân quyền RBAC 3 vai trò (`admin` / `warehouse` / `staff`)
* **Mã nguồn:** `requireAuth`, `requireRoles`, `requireAdmin`, `requireWarehouseOrAdmin` trong [`authMiddleware.js` (L49-L77)](../../ptit-gomdon-web/backend/src/middleware/authMiddleware.js#L49-L77).
  * **`staff` (Nhân viên chốt đơn):** Hộp thư Chat, xem/lọc Đơn gom, chốt/hủy đơn nháp; **chặn `403`** ở Kho, Gom đợt, Hỏa tốc, CRUD Khuyến mãi, Thống kê định kỳ, DLQ.
  * **`warehouse` (Quản lý kho):** Tồn kho & Sổ cái, Phiếu đóng gói 5 kênh, In phiếu A4, **Gom đợt Cut-off & Đẩy Hỏa tốc**; **chặn `403`** ở Chat, CRUD Khuyến mãi, Thống kê định kỳ, DLQ.
  * **`admin` (Quản trị viên):** Toàn quyền cả 5 tab + Replay DLQ + Xuất CSV.

### Lớp 3 – Chữ ký `HMAC-SHA256` (5 cổng Webhook + Link tra đơn) & Khóa nội bộ `X-Internal-API-Key`
* **Xác thực Webhook/Callback 5 nguồn:** `verify_hmac_sha256()`, `verify_facebook_signature()`, `make_webhook_signature_verifier()` trong [`security.py` (L42-L103)](../../ptit-gomdon-middleware/middleware/app/core/security.py#L42-L103).
  * Đọc nguyên byte thô `await request.body()`, tự tính `HMAC-SHA256(secret, raw_body)` và so sánh thời gian hằng `hmac.compare_digest()` (chống timing attack); sai/thiếu chữ ký chặn ngay **`403 Forbidden`**:
    * Facebook Messenger: header **`X-Hub-Signature-256`** (`sha256=...`, khóa `FB_APP_SECRET`).
    * Zalo Bridge, Shopee, TikTok, VietShip callback: header **`X-Webhook-Signature`** (khóa riêng từng kênh trong `.env`).
* **Token tra cứu đơn 1 chạm (`HMAC-SHA256` 16 hex):** `compute_order_track_token()` / `verify_order_track_token()` trong [`security.py` (L139-L157)](../../ptit-gomdon-middleware/middleware/app/core/security.py#L139-L157) tạo chữ ký từ `order_code|phone` cho link `?track=...&token=...`.
* **Khóa nội bộ giữa BFF và Middleware (`X-Internal-API-Key`):** `require_internal_api_key()` trong [`security.py` (L68-L76)](../../ptit-gomdon-middleware/middleware/app/core/security.py#L68-L76) bảo vệ toàn bộ `/internal/*` và `/admin/*` trên `:8000`; gọi thẳng không có khóa bị chặn **`401 Unauthorized`**.

### Lớp 4 – Rate Limit, Chống trùng Website & Bảo vệ PII (`SHA-1` cô lập SĐT sàn + Che SĐT)
* **Rate Limit & Chống spam:** Đăng nhập (`5 lần/60s`), đặt hàng Storefront (`20 req/60s/IP` trong `enforce_landing_rate_limit()` [`security.py` L116-L128](../../ptit-gomdon-middleware/middleware/app/core/security.py#L116-L128)) + Redis `SETNX` chặn bấm đúp đặt hàng trong **30 giây**.
* **Cô lập SĐT sàn che `*` bằng `SHA-1`:** `normalize_or_isolate_phone()` trong [`phone_sku.py` (L17-L34)](../../ptit-gomdon-middleware/middleware/app/services/silver_service/phone_sku.py#L17-L34). *Lưu ý: `SHA-1` không dùng để băm mật khẩu hay ký bảo mật*, mà để băm `external_ref|full_name|raw_phone` tạo khóa `TT*777#A1B2C3D4E` (<= 20 ký tự) tránh gộp nhầm 2 khách sàn khác nhau dưới ràng buộc `customers.phone UNIQUE`.
* **Che PII & Tra cứu chống lộ thông tin:** Che SĐT danh sách dạng `0905***222` (`mask_phone` / `mask_phones_in_text`), chỉ hiện đủ trong chi tiết đơn sau đăng nhập; tra cứu đơn công khai bắt buộc khớp đồng thời **`Mã đơn + SĐT`** (hoặc token HMAC), sai trả `404` chung.

### Lớp 5 – Chống SQL Injection & Ép giá / Khuyến mãi 100% phía máy chủ
* **Chống SQLi:** Toàn bộ truy vấn dùng bind parameter (`%s` / `$1, $2...`); riêng cột sắp xếp `sortBy` chặn bằng **danh sách trắng `ORDER_SORT_COLUMNS`** trong [`orderQueryBuilder.js` (L3-L11)](../../ptit-gomdon-web/backend/src/controllers/orderController/orderQueryBuilder.js#L3-L11).
* **Chống sửa giá F12:** Cả Middleware và BFF bỏ qua `unit_price` từ client, tự tra giá chuẩn từ `inventory_items` và tính ưu đãi mua nhiều / voucher phía server kèm trần giảm 50% ([`promotion_service.py` L123-L268](../../ptit-gomdon-middleware/middleware/app/services/promotion_service.py#L123-L268)).

---

## 2. Cơ chế 3 loại Khóa đồng thời PostgreSQL (Chống bán âm, Deadlock & Đẩy trùng)

| Kiểu khóa PostgreSQL | Bản chất | Dùng ở đâu trong hệ thống? | File mã nguồn |
| :--- | :--- | :--- | :--- |
| **1. `pg_advisory_xact_lock(hashtext(key))`** | **Khóa CHỜ (blocking) mức giao dịch** – xếp hàng tuần tự, tự nhả khi `COMMIT`/`ROLLBACK` (không kẹt khóa kể cả khi sập app). | - **Khóa tồn kho theo từng `sku`** (cả Storefront & Web Hub).<br>- **Khóa hội thoại `conv:{channel}:{sender_id}`** (tin nhắn dồn dập chạy tuần tự).<br>- **Khóa callback VietShip `vs_track:{tracking_code}`**. | [`inventory_service.py` (L84-L148)](../../ptit-gomdon-middleware/middleware/app/services/inventory_service.py#L84-L148)<br>[`catalogService.js` (L127-L165)](../../ptit-gomdon-web/backend/src/services/catalogService.js#L127-L165)<br>[`facebook_handler.py` (L108)](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L108) |
| **2. `pg_try_advisory_lock(88002026)`** | **Khóa KHÔNG CHỜ (non-blocking) mức phiên** – luồng đầu nhận `True` chạy, các luồng sau nhận `False` bỏ qua ngay; mở bằng `pg_advisory_unlock` trong `finally`. | - **Lịch cắt đợt tự động Cut-off** (`11:30 / 16:30 / 21:00`): đảm bảo mở nhiều Worker song song cũng chỉ duy nhất 1 Worker thực thi gom đợt. | [`batch_scheduler.py` (L10-L41)](../../ptit-gomdon-middleware/middleware/app/workers/batch_scheduler.py#L10-L41) |
| **3. `SELECT ... FOR UPDATE SKIP LOCKED` + `dispatching`** | **Khóa dòng không chờ** – bỏ qua các dòng đang có luồng khác giữ khóa; đổi sang trạng thái trung gian `dispatching` rồi `COMMIT` nhả khóa DB **trước khi gọi HTTP**. | - **Gom đợt Cut-off vs Đẩy Hỏa tốc:** chống tạo 2 vận đơn trùng khi chạy đồng thời và tuyệt đối không ôm lock DB khi chờ mạng VietShip (nếu VietShip lỗi trả ngay về `processing`). | [`dispatch.py` (L112-L149, L188-L216)](../../ptit-gomdon-middleware/middleware/app/services/batch_dispatcher/dispatch.py#L112-L149) |

### 2 điểm ăn điểm khi Hội đồng hỏi sâu về Mục 2
1. **Chứng minh chống Deadlock (DAG):** Trước khi gọi `pg_advisory_xact_lock`, danh sách SKU luôn được **sắp xếp tăng dần (`sorted_skus`)**. Mọi cạnh trong đồ thị chờ chỉ đi theo 1 chiều `SKU_nhỏ -> SKU_lớn` (đồ thị có hướng không chu trình – **DAG**), nên 2 đơn mua chéo `[A, B]` và `[B, A]` không bao giờ khóa chết.
2. **Tồn khả dụng động + Hàng đợi FIFO thông báo:**
   * Tồn khả dụng = `inventory_items.base_stock - SUM(order_items có status NOT IN ('draft','cancelled','returned')) - SUM(đơn Storefront còn 'pending' ở raw_orders)` -> hủy (`cancelled`) hoặc hoàn hàng (`returned`) tự hồi tồn tức thì, không lo cộng/trừ trùng 2 lần.
   * Sau khi đẩy VietShip xong, tin báo mã vận đơn đẩy sang hàng đợi riêng `notifications.outbound.queue` (`prefetch_count=1`, nghỉ nhịp `NOTIFY_PACING_SECONDS`, khóa chống gửi trùng `NOTIFY_TRACK_<tracking_code>`) ở [`notification_service.py` (L34-L213)](../../ptit-gomdon-middleware/middleware/app/services/notification_service.py#L34-L213).

---

## 3. Cơ chế `Conflict` (Xung đột SĐT / Địa chỉ trên đơn nháp)

* **Nguyên tắc (Human-in-the-Loop):** Khách hay nhắn hộ SĐT người nhận giùm hoặc hỏi 2 địa chỉ khác nhau -> hệ thống **tuyệt đối không tự ghi đè âm thầm** thông tin đã chốt trên đơn nháp.
* **Luồng xử lý 3 bước:**
  1. **Lưu ngữ cảnh trên Redis:** Key `draft_ctx:<channel>:<sender_id>` (TTL 24h) tại [`storage.py` (L18-L38)](../../ptit-gomdon-middleware/middleware/app/services/draft_context_service/storage.py#L18-L38); chỉ ghi Redis **sau khi PostgreSQL đã `COMMIT`** ([`facebook_handler.py` L227-L229](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py#L227-L229)). Nếu Redis tắt, Worker tự fallback đọc 6 tin gần nhất trong PostgreSQL.
  2. **Phát hiện xung đột:** Khi khách nhắn SĐT hoặc địa chỉ mới **khác** giá trị hiện có, `merge_delta_into_context()` tại [`merger.py` (L52-L74)](../../ptit-gomdon-middleware/middleware/app/services/draft_context_service/merger.py#L52-L74) giữ nguyên giá trị cũ và đẩy bản ghi `{ field, current, incoming, incoming_city, message }` vào mảng `ctx["conflicts"]`.
  3. **Hiển thị & Xử lý 1-click:** Cột 3 Web Hub hiện banner vàng `ConflictBanner` ([`SlotContextView.tsx` L101-L160](../../ptit-gomdon-web/frontend/src/components/order-panel/SlotContextView.tsx#L101-L160)) với 2 nút:
     * **`[Bỏ qua]`:** Gọi `POST /api/orders/:orderId/apply-conflict` (`dismiss_only: true`) -> gỡ khỏi mảng `conflicts` trên Redis.
     * **`[Áp dụng]`:** Cập nhật `orders` & `customers` ([`orderMutationController.js` L60-L120](../../ptit-gomdon-web/backend/src/controllers/orderController/orderMutationController.js#L60-L120)); riêng đổi SĐT chạy `syncCustomerPhoneInTx()` ([`customerPhoneSync.js` L55-L155](../../ptit-gomdon-web/backend/src/services/customerPhoneSync.js#L55-L155)) xử lý đủ **3 nhánh** (gộp về hồ sơ cũ nếu SĐT B đã tồn tại, sửa thẳng nếu khách A chưa có đơn chốt, hoặc tạo hồ sơ mới bảo toàn lịch sử A).
* **Kiểm chứng nhanh:** Mở `F12` -> tab **Network** xem JSON `GET /api/orders/draft-context` (hoặc `docker exec -it gomdon_redis redis-cli -a RedisPass@2026 KEYS "draft_ctx:*"`).

---

## 4. `Gold Views` (4 SQL Views tầng Gold – Tổng hợp thế nào & nằm ở file nào)

* **Bản chất:** Bảng ảo (`CREATE OR REPLACE VIEW`) không nhân bản dữ liệu; mỗi khi mở trên **`pgweb` (`http://localhost:8081` -> mục Views)** hoặc Web Hub, PostgreSQL tính trực tiếp trên dữ liệu Silver mới nhất (đơn hoàn `returned` lập tức trừ doanh thu).
* **2 file định nghĩa & truy vấn:**
  * Tạo/cập nhật tự động khi khởi chạy Middleware: `ensure_schema_and_catalog()` trong **[`database.py` (L318-L409)](../../ptit-gomdon-middleware/middleware/app/core/database.py#L318-L409)**.
  * BFF đọc & tự khởi tạo dự phòng (khi gặp mã lỗi `42P01`): **[`orderAnalyticsController.js` (L12-L70, L145-L380)](../../ptit-gomdon-web/backend/src/controllers/orderController/orderAnalyticsController.js#L12-L70)**.

| Tên Gold View | Nguồn bảng Silver | Cách tổng hợp chính |
| :--- | :--- | :--- |
| **`v_orders_by_channel`** | `orders` (`GROUP BY source_channel`) | Đếm tổng đơn, tách 4 nhóm trạng thái (`draft`, `processing/dispatching`, `pushed..delivered`, `cancelled/returned`) và tính tổng doanh thu sạch `gross_revenue` (loại `cancelled`, `returned`) cho đủ **5 kênh**. |
| **`v_chat_conversion_rate`** | `conversations` `LEFT JOIN orders` (`GROUP BY channel`) | Tính tổng hội thoại, số hội thoại phát sinh ít nhất 1 đơn hợp lệ, tổng đơn từ chat và tỷ lệ chuyển đổi `%` cho **Facebook & Zalo**. |
| **`v_sync_audit_summary`** | `sync_audit_logs` (`GROUP BY action`) | Thống kê tổng lượt đồng bộ, số `success` / `failed` và tỷ lệ thành công `%` tách riêng từng chiều **`push_to_vietship`** (đẩy đi) và **`vietship_status_callback`** (nhận phản hồi về). |
| **`v_periodic_revenue`** | `orders` (`AT TIME ZONE 'Asia/Ho_Chi_Minh'`, `GROUP BY ngày/tuần/tháng/quý, source_channel`) | Tổng hợp đơn hợp lệ, đơn hủy/hoàn, doanh thu thuần `net_revenue` và tổng khuyến mãi `total_discount` phục vụ báo cáo **Tuần / Tháng / Quý**, so sánh `%` kỳ liền trước và xuất CSV. |

---

## 5. Cơ chế Retry, `DLQ` (Dead Letter Queue) & `Batch Replay`

* **Kiến trúc Topology:** 2 Topic Exchange (`orders.exchange`, `orders.dlx`) và 3 Queue bền vững (`orders.queue` gắn `x-dead-letter-exchange`, `notifications.outbound.queue`, `orders.dlq.queue`) khai báo tại [`rabbitmq_client.py` (L34-L88)](../../ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py#L34-L88).
* **Luồng chịu lỗi 4 bước ([`order_consumer.py` L52-L99](../../ptit-gomdon-middleware/middleware/app/workers/order_consumer.py#L52-L99)):**
  1. Worker tiêu thụ từng tin (`prefetch_count=1`) theo Registry 6 kênh (`CHANNEL_HANDLERS`).
  2. Nếu handler lỗi (mất DB, VietShip tắt, thiếu `sku_mappings`) -> thử lại **3 lần** theo hàm mũ **`1s -> 2s -> 4s`** bằng `_sleep_preserving_heartbeat()` để không mất nhịp tim RabbitMQ.
  3. Hết 4 lượt (1 lần đầu + 3 lần retry) vẫn lỗi -> ghi `raw_orders.process_status = 'failed'` kèm `error_message`, rồi gọi `basic_nack(requeue=False)` -> RabbitMQ tự chuyển sang **`orders.dlq.queue`** giữ nguyên payload và `routing_key` gốc trong header `x-death`.
  4. **Auto-reconnect:** Nếu RabbitMQ mất kết nối tạm thời, cả luồng Inbound lẫn Notify FIFO đều tự kết nối lại sau `3s` ([`order_consumer.py` L160-L199](../../ptit-gomdon-middleware/middleware/app/workers/order_consumer.py#L160-L199)).
* **Phát lại hàng loạt (`Batch Replay`):** Admin gọi `POST /admin/dlq/replay` (kèm `X-Internal-API-Key`) hoặc qua BFF `POST /api/admin/dlq/replay` -> `replay_dlq_messages()` ([`rabbitmq_client.py` L130-L186](../../ptit-gomdon-middleware/middleware/app/core/rabbitmq_client.py#L130-L186)) rút từng tin khỏi `DLQ`, đọc lại `routing_key` từ `x-death`, bắn ngược về `orders.exchange` và `basic_ack` xóa khỏi `DLQ`.
* **Kiểm chứng nhanh:** Mở RabbitMQ UI **`http://localhost:15672`** (`admin` / `RabbitAdmin@2026`) -> tab **Queues** xem 3 hàng đợi & bấm **Get Message(s)** trên `orders.dlq.queue`.

---

## 6. Bảng tra cứu tinh gọn Mã trạng thái HTTP (`Return Codes`)

| Mã HTTP | Ý nghĩa ngắn | Tình huống kích hoạt chính trong hệ thống |
| :---: | :--- | :--- |
| **`200`** | Thành công | Mọi API đọc/cập nhật thành công, xuất CSV, `/health` khỏe; **Webhook trùng (`DUPLICATE_SKIPPED`) hoặc trạng thái sàn bỏ qua (`IGNORED_STATUS`) vẫn trả `200`** để đối tác không retry dồn dập. |
| **`201`** | Tạo mới xong | Tạo khuyến mãi mới (`POST /api/promotions`); VietShip Mock (`:8001`) tạo vận đơn lẻ / lô. |
| **`302 / 307`** | Chuyển hướng | `GET /` -> `/static/landing_page.html`; BFF `GET /api-docs` -> `:8000/docs`. |
| **`400`** | Sai quy tắc nghiệp vụ | Thiếu SĐT / địa chỉ `"Chưa rõ"` khi chốt đơn; mã voucher không hợp lệ/chưa đủ tối thiểu; tham số nhập kho sai (`delta = 0`, cân nặng ngoài `1..50.000g`, giảm `% > 50%`). |
| **`401`** | Chưa xác thực (*Ai vậy?*) | Chưa đăng nhập hoặc Cookie JWT hết hạn (`requireAuth`); sai mật khẩu login; gọi `/internal/*` hoặc `/admin/*` thiếu/sai `X-Internal-API-Key`. |
| **`403`** | Cấm quyền / Sai chữ ký | **Sai quyền RBAC** (`staff` gọi Kho/Gom đợt/KM/Thống kê/DLQ; `warehouse` gọi Chat/KM/Thống kê/DLQ); **sai/thiếu chữ ký `HMAC-SHA256`** ở 5 cổng Webhook/Callback. |
| **`404`** | Không tìm thấy | Đơn/SKU/khuyến mãi không tồn tại; tra cứu đơn Storefront **sai mã đơn hoặc sai SĐT** (trả `404` chung chống lộ PII); route `/api/*` không tồn tại. |
| **`409`** | Xung đột trạng thái / DB | **Vượt tồn kho (`INSUFFICIENT_STOCK`)**; **hết lượt voucher (`PROMOTION_EXHAUSTED`)**; chốt lại đơn không còn `draft`; đẩy Hỏa tốc đơn đang `dispatching`; hủy đơn đã đẩy VietShip; sửa phiếu kho đã `handed_over`; xóa cứng voucher `used_count > 0`; giảm `base_stock < sold_qty`. |
| **`422`** | Sai kiểu Schema | FastAPI/Pydantic chặn thiếu trường bắt buộc, sai kiểu dữ liệu hoặc đặt hàng với SKU không tồn tại. |
| **`429`** | Quá tần suất | Sai mật khẩu quá **5 lần / 60s**; đặt Storefront quá **20 req / 60s / IP** hoặc bấm đặt trùng trong **30s** (`SETNX`). |
| **`500 / 503`** | Lỗi server / Hạ tầng | `500`: lỗi DB/RabbitMQ ngoài dự kiến (ẩn stacktrace & che SĐT trong log). `503`: PostgreSQL mất kết nối ở `/health`, hoặc BFF không gọi được Middleware `:8000`. |

> **3 mẹo phản xạ trong 10 giây khi Hội đồng hỏi xoáy:**
> 1. **`401` vs `403`:** `401` = chưa có danh tính hợp lệ (chưa login / sai pass / sai `X-Internal-API-Key`); `403` = có danh tính nhưng **thiếu quyền RBAC** hoặc **sai chữ ký `HMAC-SHA256`**.
> 2. **`422` vs `400` vs `409`:** `422` = sai cấu trúc JSON; `400` = sai điều kiện nhập liệu/mã giảm giá; `409` = **xung đột với trạng thái thật trong DB** (hết tồn, hết lượt mã, đang gom đợt, đã đẩy VietShip).
> 3. **Webhook trùng vẫn trả `200`:** Để Meta/Shopee/TikTok ngừng gửi lặp sau khi tầng Bronze đã khử trùng an toàn.

---

## 7. Phân biệt `worker/handlers/` và `services/` cùng tiền tố *(đi từ `workers/handlers/` sang)*

* **Quy tắc 1 câu:** **`handler` = người điều phối sự kiện** (chỉ do `order_consumer.py` gọi khi nhận message từ RabbitMQ, mở transaction và gọi nhiều service theo đúng thứ tự); còn **`service` = nơi làm nghiệp vụ cụ thể hoặc gọi API ngoài** (dùng lại được cho cả API FastAPI lẫn Worker).

| File trong `app/workers/handlers/` (ít hơn) | File cùng tiền tố bên `app/services/` | Khác biệt cốt lõi |
| :--- | :--- | :--- |
| **[`facebook_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/facebook_handler.py)** | **[`facebook_service.py`](../../ptit-gomdon-middleware/middleware/app/services/facebook_service.py)** | - **`handler`**: Điều phối toàn bộ luồng 1 tin nhắn FB/Zalo (`process_social_chat_message`: khóa `conv:`, gọi Graph API ngoài DB, chạy `chat_extractor` + `draft_context_service` có fallback 6 tin, ghi `silver_service`, lưu Redis sau `COMMIT`).<br>- **`service`**: Chỉ gọi **Meta Graph API** lấy tên/avatar người dùng (`fetch_facebook_user_profile`, fallback sang `/me/conversations` hoặc mock offline). |
| **[`vietship_status_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/vietship_status_handler.py)** | **[`vietship_status_service.py`](../../ptit-gomdon-middleware/middleware/app/services/vietship_status_service.py)**<br>*(và [`vietship_service.py`](../../ptit-gomdon-middleware/middleware/app/services/vietship_service.py))* | - **`handler`**: Vỏ mỏng 8 dòng nhận message callback từ RabbitMQ rồi chuyển thẳng sang service.<br>- **`vietship_status_service`**: **Chiều VỀ** – máy trạng thái 1 chiều (`pushed -> packed -> shipping -> delivered/returned`), khóa `vs_track:`, tự hoàn tồn khi `returned`, xếp hàng báo vận đơn.<br>- **`vietship_service`**: **Chiều ĐI** – gọi HTTP đẩy đơn lẻ/lô sang VietShip `:8001` và đánh dấu phiếu kho `handed_over`. |
| **[`zalo_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/zalo_handler.py)** | *Không có `zalo_service.py`* | Chỉ 6 dòng, tái sử dụng thẳng `process_social_chat_message(..., default_channel="zalo")` trong `facebook_handler.py`. |
| **[`landing_page_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/landing_page_handler.py)** | *Không có `landing_page_service.py`* | Xử lý đơn Storefront từ RabbitMQ trong transaction khóa `order:landing_page:*` -> gọi `silver_service` + `bronze_service` -> nếu giao Hỏa tốc (`instant`) thì gọi `vietship_service`. |
| **[`shopee_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/shopee_handler.py)** · **[`tiktok_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/tiktok_handler.py)** · **[`marketplace_handler.py`](../../ptit-gomdon-middleware/middleware/app/workers/handlers/marketplace_handler.py)** | *Không có service riêng* | `shopee_handler` & `tiktok_handler` chỉ validate schema rồi giao về `marketplace_handler` (`process_marketplace_order`) -> gọi chung `silver_service`, `vietship_service` và `bronze_service`. |

> **Mẹo nhớ 5 giây:** Ở tầng `services/` có thêm các service **không có handler riêng** vì được gọi chung bởi nhiều nơi (`bronze_service`, `silver_service`, `inventory_service`, `promotion_service`, `warehouse_service`, `batch_dispatcher`, `chat_extractor`, `draft_context_service`, `notification_service`). Vì vậy chỉ có **2 cặp trùng tiền tố thật** cần phân biệt khi Hội đồng hỏi: **`facebook_*`** và **`vietship_status_*`**.
