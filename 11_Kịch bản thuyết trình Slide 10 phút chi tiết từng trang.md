# KỊCH BẢN THUYẾT TRÌNH SLIDE 10 PHÚT (BẢN TINH GỌN CHỐT CUỐI)

> **Đề tài:** Xây dựng Data Lakehouse gom đơn đa nền tảng (**GOMDON HUB**)
> **Đội hình bảo vệ:** **Vũ Mạnh Hùng** (`B22DCCN372` – Thuyết trình 10 phút) · **Lê Thanh Tùng** (`B22DCCN766` – Chuyển slide & vận hành Demo 5 phút).
> **Tổng thời lượng:** **600 giây = 10 phút 00 giây** *(Hết Slide 21 chuyển sang [07_Kịch bản Demo 5 phút bảo vệ hội đồng.md](<./07_Kịch bản Demo 5 phút bảo vệ hội đồng.md>); xong Demo bật Slide 22 Cảm ơn để vào Q&A theo [02_Kịch bản phản biện hội đồng.md](<./02_Kịch bản phản biện hội đồng.md>))*.

---

## LỘ TRÌNH 22 SLIDES CHÍNH + 2 BACKUP (ĐỒNG HỒ 10:00)

| Trang PDF | Tiêu đề Slide | Thời lượng | Mốc giờ | Ý trọng tâm cần chốt |
| :---: | :--- | :---: | :---: | :--- |
| **01** | Trang bìa | `20s` | `0:00–0:20` | Chào Hội đồng 10, tên đề tài, 2 SV, GVHD TS. Đỗ Tiến Dũng |
| **02** | Nội dung trình bày (6 phần) | `15s` | `0:20–0:35` | 6 phần mạch lạc từ đặt vấn đề đến kết quả & Demo sống |
| **03** | Đặt vấn đề – Lý do chọn đề tài | `30s` | `0:35–1:05` | 5 kênh rời rạc -> 5 hệ lụy vận hành thực tế |
| **04** | Mục tiêu và phạm vi đề tài | `35s` | `1:05–1:40` | Tách rõ **Mục đích** vs **Cách thức** · 5 nguồn · 3 tầng · 3 kênh gom |
| **05** | Khảo sát các hệ thống tương tự | `30s` | `1:40–2:10` | Sapo/Haravan/KiotViet/Pancake vs ChatbotX -> định vị GOMDON HUB |
| **06** | 6 nhóm chức năng & 4 nhóm NFR | `30s` | `2:10–2:40` | Đủ `21 FR` (FR-01..21) & 4 nhóm phi chức năng định lượng |
| **07** | Biểu đồ Use Case tổng quan | `30s` | `2:40–3:10` | 4 tác nhân người (`Staff / Warehouse / Admin / Khách`) · 18 biểu đồ |
| **08** | Kiến trúc tổng thể Event-Driven | `35s` | `3:10–3:45` | Tách FastAPI `:8000` (Webhook/Worker) & Node BFF `:4000` (Web Hub) |
| **09** | Kiến trúc Lightweight Data Lakehouse | `30s` | `3:45–4:15` | Medallion 3 tầng trên PostgreSQL 16 (`14 bảng · 4 Gold Views`) |
| **10** | Lược đồ Cơ sở dữ liệu (ERD) | `35s` | `4:15–4:50` | Hợp nhất khách (`customers` + `customer_identities`), tách `warehouse_fulfillments` |
| **11** | Tiếp nhận dữ liệu và chống trùng | `30s` | `4:50–5:20` | 2 nhánh có cấu trúc/hội thoại · Chống trùng 3 lớp (`SETNX` / `UNIQUE` / `Idempotency`) |
| **12** | Bóc tách hội thoại tiếng Việt đa lượt | `35s` | `5:20–5:55` | Ví dụ `Skyline Hoodie / Size L -> AW-HOOD-WOWSH-L` · `0,27 ms/tin` · Human-in-the-Loop |
| **13** | Kiểm soát tồn kho khi xử lý đồng thời | `35s` | `5:55–6:30` | `pg_advisory_xact_lock` + sắp xếp SKU tăng dần (DAG chống Deadlock) |
| **14** | Quy trình vận hành gom đơn (Ai làm gì?) | `25s` | `6:30–6:55` | Swimlane phân vai rạch ròi: `Staff` -> `Warehouse` -> `Admin` |
| **15** | Gom kiện xuyên kênh theo Cut-off | `35s` | `6:55–7:30` | `11:30 · 16:30 · 21:00` · Storefront `#001` + Zalo `#002` -> 1 kiện `900.000đ` |
| **16** | Khép kín vòng đời vận hành | `35s` | `7:30–8:05` | 4 trụ cột sau 21/12: Storefront · Khuyến mãi · Kho 5 kênh · Thống kê định kỳ |
| **17** | Đồng bộ vận chuyển và phục hồi lỗi | `25s` | `8:05–8:30` | Retry `1s->2s->4s` + `DLQ Replay` · Callback HMAC 1 chiều & tự hoàn tồn |
| **18** | Công nghệ và môi trường triển khai | `20s` | `8:30–8:50` | `06` thành phần ứng dụng · `04` container hạ tầng · `21/21 FR` |
| **19** | Kiểm thử và đánh giá hệ thống | `25s` | `8:50–9:15` | 6 nhóm kiểm thử · **`50/50 ca tự động ĐẠT 100%`** (`24 Py + 26 BFF`) |
| **20** | Kết luận và hướng phát triển | `25s` | `9:15–9:40` | Chốt kết quả, thừa nhận rõ hạn chế mô phỏng & hướng Hybrid Regex + LLM |
| **21** | Demo hệ thống GOMDON HUB | `15s` | `9:40–9:55` | Điểm nhanh 6 chặng Demo khép kín -> chuyển cửa sổ Demo sống 5 phút |
| **22** | Cảm ơn *(bật sau khi Demo xong)* | `5s` | `9:55–10:00` | Cảm ơn Hội đồng & mời đặt câu hỏi phản biện |
| **24 (B1)** | *Backup 1:* Hold-out 50 kịch bản | *Q&A* | *Khi hỏi* | Chỉ mở khi hỏi độ chính xác Regex / "Không dùng AI" *(lưu ý trang 23 trống)* |
| **25 (B2)** | *Backup 2:* Bảo mật 5 lớp & 3 khóa DB | *Q&A* | *Khi hỏi* | Chỉ mở khi hỏi sâu RBAC 3 vai trò / phân biệt 3 kiểu khóa PostgreSQL |

---

## LỜI THUYẾT TRÌNH CHI TIẾT TỪNG TRANG

### SLIDE 01 (`0:00 – 0:20` | 20s) – TRANG BÌA
> *"Kính thưa Chủ tịch Hội đồng và quý thầy cô trong Hội đồng 10. Em là Vũ Mạnh Hùng, đại diện cùng bạn Lê Thanh Tùng xin phép trình bày đồ án tốt nghiệp: **Xây dựng Data Lakehouse gom đơn đa nền tảng – GOMDON HUB**, dưới sự hướng dẫn của thầy **TS. Đỗ Tiến Dũng**."*
* **`[Tùng bấm -> Slide 02]`**

### SLIDE 02 (`0:20 – 0:35` | 15s) – NỘI DUNG TRÌNH BÀY
> *"Bài trình bày trong 10 phút gồm 6 phần: Tổng quan đề tài, Phân tích yêu cầu, Kiến trúc và thiết kế hệ thống, Các giải pháp kỹ thuật cốt lõi – bao gồm các phân hệ khép kín vòng đời nhóm hoàn thiện sau góp ý ngày 21/12 – Kết quả đánh giá thực đo và Kết luận, trước khi chuyển sang 5 phút Demo trực tiếp."*
* **`[Tùng bấm -> Slide 03]`**

### SLIDE 03 (`0:35 – 1:05` | 30s) – ĐẶT VẤN ĐỀ & LÝ DO CHỌN ĐỀ TÀI
> *"Thực tế hiện nay, các cửa hàng bán lẻ vừa và nhỏ phải vận hành đồng thời 5 kênh: Website riêng, Facebook Messenger, Zalo, Shopee và TikTok Shop. Việc xử lý rời rạc từng màn hình buộc nhân viên chép tay thông tin từ tin nhắn, kéo theo 5 hệ lụy: dữ liệu phân tán, dễ sai sót nhập liệu, nguy cơ trùng đơn và bán vượt tồn kho, phát sinh nhiều kiện ship dư thừa cho cùng một khách hàng và thiếu số liệu tổng hợp kinh doanh kịp thời."*
* **`[Tùng bấm -> Slide 04]`**

### SLIDE 04 (`1:05 – 1:40` | 35s) – MỤC TIÊU VÀ PHẠM VI ĐỀ TÀI
> *"Từ thực trạng đó, **mục đích** của đồ án là giải quyết phân mảnh đa kênh, giảm nhập tay, chống trùng đơn và bán âm kho, tối ưu phí vận chuyển nhờ gom kiện và khép kín vòng đời bán lẻ SME.*
> *Về **cách thức**, nhóm triển khai nền tảng trung gian hướng sự kiện kết hợp mô hình Lightweight Data Lakehouse 3 tầng trên PostgreSQL, thu thập chuẩn hóa **5 nguồn bán hàng**, hỗ trợ gom kiện xuyên **3 kênh tự chủ** là AW Storefront, Facebook và Zalo, đồng thời tích hợp trọn vẹn Kho, Khuyến mãi và Thống kê định kỳ."*
* **`[Tùng bấm -> Slide 05]`**

### SLIDE 05 (`1:40 – 2:10` | 30s) – KHẢO SÁT CÁC HỆ THỐNG TƯƠNG TỰ
> *"Nhóm khảo sát các giải pháp phổ biến gồm Sapo, Haravan, KiotViet, Pancake và mã nguồn mở ChatbotX. Nhóm phần mềm thương mại mạnh về nghiệp vụ nhưng phụ thuộc chi phí thuê bao và khó tùy biến sâu cơ chế gom kiện xuyên kênh; ngược lại, ChatbotX hỗ trợ hội thoại nhưng thiếu lõi quản lý đơn, kho bãi và gom kiện.*
> *Do đó GOMDON HUB định hướng tự chủ hoàn toàn dữ liệu theo Lakehouse 3 tầng, khép kín từ Storefront, hội thoại, kho, khuyến mãi đến thống kê và bảo toàn doanh thu từng kênh gốc khi gom kiện."*
* **`[Tùng bấm -> Slide 06]`**

### SLIDE 06 (`2:10 – 2:40` | 30s) – 6 NHÓM CHỨC NĂNG & 4 NHÓM PHI CHỨC NĂNG
> *"Hệ thống đặc tả đầy đủ **21 yêu cầu chức năng (FR-01 đến FR-21)** gom thành 6 nhóm xuyên suốt: AW Storefront và Khuyến mãi; tiếp nhận 5 kênh có HMAC và khử trùng 3 lớp; hộp thư chat đa lượt; quản lý Kho – đóng gói 5 kênh; gom kiện Cut-off kết nối VietShip 2 chiều; cùng Thống kê định kỳ, phân quyền 3 vai trò và phục hồi DLQ.*
> *Đi kèm là **4 nhóm yêu cầu phi chức năng định lượng**: Webhook dưới 100 mili-giây, bóc tách dưới 1 mili-giây mỗi tin, 0% trùng đơn – 0 bán âm kho – 0 Deadlock, Retry 1–2–4 giây kèm DLQ và bảo mật 5 lớp."*
* **`[Tùng bấm -> Slide 07]`**

### SLIDE 07 (`2:40 – 3:10` | 30s) – BIỂU ĐỒ USE CASE TỔNG QUAN
> *"Trên biểu đồ Use Case tổng quan, hệ thống phân tách rõ **4 tác nhân người** gồm Khách hàng, Nhân viên chat (`Staff`), **Quản lý kho (`Warehouse`)** và Quản trị viên (`Admin`), kết nối 5 nền tảng bán hàng và đối tác VietShip Mock.*
> *Hồ sơ phân tích thiết kế trong báo cáo gồm **18 biểu đồ** (9 biểu đồ Use Case phân rã, 1 biểu đồ lớp, 7 biểu đồ tuần tự trọng tâm và 1 lược đồ ERD chuẩn hóa)."*
* **`[Tùng bấm -> Slide 08]`**

### SLIDE 08 (`3:10 – 3:45` | 35s) – KIẾN TRÚC TỔNG THỂ HỆ THỐNG (EVENT-DRIVEN)
> *"Hệ thống xây dựng theo kiến trúc **Event-Driven** và tách đôi 2 tầng máy chủ: **FastAPI Middleware (`:8000`)** chuyên hứng Webhook tốc độ cao dưới 100 mili-giây, ghi ngay payload thô vào tầng Bronze và đẩy sang **RabbitMQ** cho Python Worker xử lý bất đồng bộ; còn **Node.js BFF (`:4000`)** phục vụ riêng Web Hub React, quản lý phiên JWT Cookie, phân quyền và phân trang.*
> *Cách tách này giúp tải Webhook tăng đột biến không bao giờ làm chậm thao tác chốt đơn của nhân viên, kết hợp Redis giữ ngữ cảnh chat, Zalo Bridge `zca-js` và VietShip Mock."*
* **`[Tùng bấm -> Slide 09]`**

### SLIDE 09 (`3:45 – 4:15` | 30s) – KIẾN TRÚC LIGHTWEIGHT DATA LAKEHOUSE
> *"Để phù hợp quy mô vận hành thời gian thực của SME, nhóm áp dụng **Lightweight Data Lakehouse** theo mô hình Medallion 3 tầng ngay trên **PostgreSQL 16** với **14 bảng vật lý và 4 Gold SQL Views**:*
> *Tầng **Bronze** (`raw_orders`) lưu nguyên bản JSONB bất biến để truy vết; tầng **Silver** (13 bảng) chuẩn hóa đơn hàng, hội thoại, tồn kho thực, sổ cái, phiếu đóng gói và khuyến mãi dưới ràng buộc ACID; tầng **Gold** (4 SQL Views) tổng hợp tức thì doanh thu 5 kênh, chuyển đổi chat, đồng bộ VietShip và báo cáo định kỳ."*
* **`[Tùng bấm -> Slide 10]`**

### SLIDE 10 (`4:15 – 4:50` | 35s) – LƯỢC ĐỒ CƠ SỞ DỮ LIỆU (ERD)
> *"Điểm cốt lõi trên lược đồ ERD 14 bảng này là khả năng **hợp nhất khách hàng xuyên kênh**: bảng `customers` định danh duy nhất theo SĐT chuẩn hóa, nối qua `customer_identities` để gom mọi tài khoản Facebook, Zalo hay Web về chung một `customer_id`.*
> *Đồng thời, nhóm tách riêng bảng `warehouse_fulfillments` quan hệ 1–1 với `orders` để theo dõi trạng thái đóng gói 5 kênh mà không xung đột trạng thái vận đơn VietShip, đi kèm bảng tồn kho `inventory_items`, sổ cái `stock_movements` và `promotions`."*
* **`[Tùng bấm -> Slide 11]`**

### SLIDE 11 (`4:50 – 5:20` | 30s) – TIẾP NHẬN DỮ LIỆU VÀ CHỐNG TRÙNG
> *"Bước sang phần 4 – Các giải pháp kỹ thuật cốt lõi. Dữ liệu đi theo 2 nhánh (có cấu trúc từ Storefront/sàn TMĐT và hội thoại từ Facebook/Zalo) cùng chảy qua ống dẫn: Tiếp nhận -> Kiểm tra HMAC -> Ghi Bronze -> RabbitMQ -> Worker -> Chuẩn hóa Silver.*
> *Cơ chế **chống trùng 3 lớp** gồm: Redis `SETNX` chặn bấm đúp đặt hàng Website trong 30 giây; khóa `UNIQUE(source_channel, source_order_id)` ở cả Bronze/Silver kèm khóa duy nhất theo mã tin nhắn ngoài chặn webhook gửi lặp; và `X-Idempotency-Key` khi đẩy sang VietShip. Riêng SĐT che dấu sao từ Shopee/TikTok được cô lập bằng băm `SHA-1` để tránh gộp nhầm khách."*
* **`[Tùng bấm -> Slide 12]`**

### SLIDE 12 (`5:20 – 5:55` | 35s) – BÓC TÁCH HỘI THOẠI TIẾNG VIỆT ĐA LƯỢT
> *"Thứ hai là bộ **bóc tách hội thoại tiếng Việt đa lượt**. Như ví dụ trên slide, khách nhắn rời 4 lượt: 'Cho mình 1 áo Skyline Hoodie nhé', rồi mới báo 'Size L', SĐT `0912345678` và địa chỉ `10 Trần Phú Hà Đông, Hà Nội`. Bộ **Regex Delta kết hợp Stateful Slot-Filling trên Redis** tự cộng dồn 4 khe thông tin và ánh xạ ra đúng mã **`AW-HOOD-WOWSH-L`** chỉ mất **0,27 mili-giây mỗi tin**, chi phí 0 đồng và không đẩy PII ra API ngoài.*
> *Đơn chat luôn dừng ở **Phiếu đơn nháp** để nhân viên duyệt (**Human-in-the-Loop**), có cảnh báo xung đột SĐT/địa chỉ không tự ghi đè và tự fallback đọc PostgreSQL nếu Redis tạm gián đoạn."*
* **`[Tùng bấm -> Slide 13]`**

### SLIDE 13 (`5:55 – 6:30` | 35s) – KIỂM SOÁT TỒN KHO KHI XỬ LÝ ĐỒNG THỜI
> *"Thứ ba là bài toán **chống bán vượt tồn và chống Deadlock** khi tồn kho chỉ còn 1 nhưng khách trên Website và nhân viên trên Hub chốt cùng lúc. Cả hai giao dịch đều đọc tồn thực từ `inventory_items` (loại đơn `draft`, `cancelled`, `returned`) và xin khóa mức giao dịch **`pg_advisory_xact_lock`** theo từng SKU – giao dịch đến sau phải đợi, thấy thiếu sẽ `ROLLBACK` và báo hết hàng.*
> *Đặc biệt, trước khi khóa, danh sách SKU luôn được **sắp xếp tăng dần**, tạo thành đồ thị chờ không chu trình (**DAG**) nên triệt tiêu 100% Deadlock kể cả khi hai đơn đặt chéo nhiều sản phẩm."*
* **`[Tùng bấm -> Slide 14]`**

### SLIDE 14 (`6:30 – 6:55` | 25s) – QUY TRÌNH VẬN HÀNH GOM ĐƠN ĐA KÊNH (AI LÀM GÌ?)
> *"Để làm rõ câu hỏi về **quy trình gom đơn và phân vai vận hành**, sơ đồ Swimlane tách rạch ròi 3 vai trò: Nhân viên chat (`Staff`) chỉ trực hội thoại, kiểm duyệt đơn nháp, áp voucher và chốt đơn vào hàng chờ; Quản lý kho (`Warehouse`) tiếp nhận phiếu soạn đóng gói cho đủ 5 kênh, in phiếu A4 và kích hoạt gom kiện theo khung giờ Cut-off đẩy VietShip; còn Quản trị viên (`Admin`) quản lý Khuyến mãi, Thống kê 4 Gold Views và phục hồi hàng đợi lỗi DLQ."*
* **`[Tùng bấm -> Slide 15]`**

### SLIDE 15 (`6:55 – 7:30` | 35s) – GOM KIỆN XUYÊN KÊNH THEO CUT-OFF
> *"Lõi nghiệp vụ nổi bật nhất là **gom kiện xuyên 3 kênh tự chủ** gồm AW Storefront giao tiêu chuẩn, Facebook và Zalo theo 3 khung giờ Cut-off `11:30`, `16:30` và `21:00` khớp 3 ca lấy hàng của VietShip. Như minh họa, **Đơn #001 từ AW Storefront (450.000đ)** và **Đơn #002 từ Zalo (450.000đ)** cùng khách và cùng địa chỉ chuẩn hóa sẽ gộp thành **1 kiện hàng duy nhất, 1 mã vận đơn, tổng 900.000đ**, vừa giảm phí ship vừa bảo toàn doanh thu riêng từng kênh gốc.*
> *Đơn Shopee/TikTok vẫn tách đơn lẻ theo tem sàn, còn Storefront hỗ trợ thêm Giao Hỏa tốc đẩy ngay. Hệ thống dùng `pg_try_advisory_lock` chống chạy trùng lịch và `FOR UPDATE SKIP LOCKED` kèm trạng thái `dispatching` chống đẩy lặp."*
* **`[Tùng bấm -> Slide 16]`**

### SLIDE 16 (`7:30 – 8:05` | 35s) – KHÉP KÍN VÒNG ĐỜI VẬN HÀNH
> *"Tiếp thu góp ý buổi phản biện ngày 21/12, nhóm đã hoàn thiện trọn vẹn 4 trụ cột để khép kín vòng đời bán lẻ:*
> *Thứ nhất là **AW Storefront** hiển thị tồn kho live từ DB, giỏ hàng, chọn giao tiêu chuẩn/hỏa tốc và tra cứu vận đơn chống lộ PII. Thứ hai là **Động cơ Khuyến mãi** tự giảm mua nhiều (`BULK1 -10%`, `BULK2 -18%`) kết hợp voucher giới hạn lượt (`AW50`, `XMAS15`), tính 100% phía server với trần giảm 50%. Thứ ba là **Quản lý Kho & Đóng gói 5 kênh** (thử nghiệm trên 58 mẫu / 290 SKU, kho `WH-HN-01`) với sổ cái bất biến và in phiếu đóng gói. Cuối cùng là **Thống kê định kỳ Tuần/Tháng/Quý**, biểu đồ Cột/Đường, Donut 5 kênh, xuất CSV và phân quyền 3 vai trò."*
* **`[Tùng bấm -> Slide 17]`**

### SLIDE 17 (`8:05 – 8:30` | 25s) – ĐỒNG BỘ VẬN CHUYỂN VÀ PHỤC HỒI LỖI
> *"Về đồng bộ vận chuyển và chịu lỗi: với các lỗi bất đồng bộ trong Worker RabbitMQ, hệ thống tự Retry theo hàm mũ `1s -> 2s -> 4s` trước khi đẩy vào **Dead Letter Queue (DLQ)** cho phép Admin **Batch Replay** đảm bảo 0% mất đơn; còn lỗi API đẩy đợt đồng bộ sẽ ghi `sync_audit_logs` và hoàn đơn về `processing` để gửi lại.*
> *Chiều ngược lại, callback ký HMAC từ VietShip tuân theo máy trạng thái chuyển tiến một chiều – khi đơn bị hoàn (`returned`), hệ thống tự động hoàn tồn khả dụng và trừ doanh thu ngay lập tức, đồng thời nhắn vận đơn cho khách qua hàng đợi FIFO."*
* **`[Tùng bấm -> Slide 18]`**

### SLIDE 18 (`8:30 – 8:50` | 20s) – CÔNG NGHỆ VÀ MÔI TRƯỜNG TRIỂN KHAI
> *"Về triển khai, hệ thống đóng gói gọn gàng gồm **6 thành phần ứng dụng** trên nền React 19 / TypeScript, Node.js Express và Python FastAPI cùng **4 container hạ tầng** Docker Compose (PostgreSQL 16, Redis 7, RabbitMQ 3.13, pgweb), cài đặt hoàn chỉnh **21/21 chức năng** kèm tài liệu Swagger UI hợp nhất và khởi chạy hoàn toàn offline."*
* **`[Tùng bấm -> Slide 19]`**

### SLIDE 19 (`8:50 – 9:15` | 25s) – KIỂM THỬ VÀ ĐÁNH GIÁ HỆ THỐNG
> *"Nhóm xây dựng bộ kiểm thử tự động gồm **50 kịch bản** (24 ca Python Middleware và 26 ca Node.js BFF) phủ đủ 6 nhóm nghiệp vụ và phi chức năng: từ tiếp nhận 5 kênh, chat đa lượt, khóa tồn kho – khuyến mãi, gom kiện VietShip 2 chiều, bảo mật 5 lớp phân quyền 3 vai trò đến phục hồi DLQ và thống kê Gold.*
> *Kết quả đạt **50/50 ca thành công 100%**, xác nhận Webhook dưới 100 mili-giây, 0% trùng đơn, 0 bán âm kho, 0 Deadlock và 0% mất đơn."*
* **`[Tùng bấm -> Slide 20]`**

### SLIDE 20 (`9:15 – 9:40` | 25s) – KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN
> *"Tóm lại, đồ án đã khép kín 21/21 chức năng trên kiến trúc Event-Driven và Lakehouse 3 tầng, vượt qua toàn bộ kiểm thử tự động. Nhóm cũng thẳng thắn nhìn nhận các hạn chế trong phạm vi đồ án sinh viên: cổng Shopee, TikTok và VietShip hiện chạy mô phỏng bám sát đặc tả API; Zalo kết nối qua `zca-js`; bộ Regex hạn chế với tiếng lóng nặng và phạm vi mới dừng ở 1 cửa hàng.*
> *Hướng phát triển tiếp theo là tích hợp Open API sàn và ĐVVC chính thức (GHN, GHTK, Viettel Post), nâng cấp bộ bóc tách sang mô hình **Hybrid Regex kết hợp NER/LLM** cho các câu khó và mở rộng kiến trúc đa kho, Multi-tenant."*
* **`[Tùng bấm -> Slide 21]`**

### SLIDE 21 (`9:40 – 9:55` | 15s) – DEMO HỆ THỐNG GOMDON HUB
> *"Ngay sau đây, em và bạn Lê Thanh Tùng xin phép trình diễn **5 phút Demo sản phẩm sống** theo đúng 6 chặng khép kín trên màn hình: phân quyền 3 vai trò, đặt hàng có khuyến mãi trên Storefront, đặt thêm qua Zalo đa lượt, đóng gói – gom chung kiện sang VietShip, tra cứu vận đơn phía khách và xem thống kê xuất CSV."*
* **`[Tùng chuyển cửa sổ trình duyệt sang Tab 1 (:3000) – BẮT ĐẦU 5 PHÚT DEMO THEO FILE 07]`**

### SLIDE 22 (`Sau khi kết thúc 5 phút Demo` | 5s) – CẢM ƠN
> *"Phần thuyết trình và demo sản phẩm của nhóm em xin kết thúc tại đây. Nhóm em rất mong nhận được ý kiến đóng góp và câu hỏi từ quý thầy cô trong Hội đồng ạ!"*

---

## 2 BACKUP SLIDES Q&A *(CHỈ MỞ KHI HỘI ĐỒNG HỎI – LƯU Ý TRANG 23 TRỐNG)*

### BACKUP 1 (TRANG 24) – ĐÁNH GIÁ ĐỘC LẬP HOLD-OUT 50 KỊCH BẢN
* **Khi nào mở:** Hội đồng hỏi *"Tại sao không dùng AI/LLM?"* hoặc *"Độ chính xác bóc tách đo thế nào?"*.
* **Câu trả lời chốt 20 giây:**
  > *"Thưa thầy, nhóm đo độc lập theo nguyên tắc Zero Data Leakage trên **50 kịch bản mới (68 lượt thoại)** gồm 4 nhóm: 18 đơn 1 lượt, 12 đa lượt có xung đột, 10 câu tư vấn chống đơn rác và 10 ca đánh đố ngoài biên Regex. Trên đủ 50 ca đạt **Micro-Precision 96,89%**, **Micro-F1 92,18%**, **0 đơn rác** và tốc độ **< 1 ms/tin**; riêng 40 ca đúng đặc tả (`H1–H3`) đạt **In-spec F1 96,68% với Precision 100%**. Thiết kế cố tình ưu tiên Precision cao – thà để trống ô cho nhân viên bổ sung còn hơn điền sai mã áo, và hướng tới Hybrid chỉ gọi LLM dự phòng cho ~15% câu khó."*

### BACKUP 2 (TRANG 25) – BẢO MẬT 5 LỚP & 3 KIỂU KHÓA POSTGRESQL
* **Khi nào mở:** Hội đồng hỏi sâu về bảo mật phân quyền 3 vai trò hoặc phân biệt 3 loại khóa đồng thời trong PostgreSQL.
* **Câu trả lời chốt 20 giây:**
  > *"Hệ thống áp dụng bảo mật 5 lớp từ JWT Cookie `HttpOnly; SameSite=Strict`, `bcrypt` + Rate Limit 5 lần/60s, RBAC 3 vai trò, `HMAC-SHA256` 5 cổng Webhook + `X-Internal-API-Key`, che PII / tra cứu khớp Mã đơn + SĐT cho đến whitelist chống SQLi và tính giá 100% server-side.*
  > *Về đồng thời, nhóm dùng đúng 3 kiểu khóa theo mục đích: `pg_advisory_xact_lock` xếp hàng tuần tự cho tồn kho (sắp SKU tăng dần tạo DAG chống Deadlock), hội thoại và callback; `pg_try_advisory_lock(88002026)` không chờ để Cron Cut-off không chạy trùng; và `FOR UPDATE SKIP LOCKED` kết hợp trạng thái `dispatching` nhả lock trước khi gọi HTTP VietShip."*
