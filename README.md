# JINNY SHOP — Mini App giao diện mới (nối API cũ)

Bản này giữ nguyên các chức năng shop hiện có và cập nhật phần nạp tiền: QR riêng theo từng đơn + Webhook Thuê API Bank để tự đối soát và cộng số dư khi giao dịch khớp.

---

## 1. File trong gói

| File | Ghi chú |
|---|---|
| `bot.py` | **Bản gốc, không sửa** (API, webhook, admin bot Telegram đều giữ nguyên) |
| `index.html` | Giao diện Mini App mới + lớp adapter nối API cũ + trang Admin trong Mini App |
| `requirements.txt`, `env.example`, `Procfile`, `railway.toml` | Như cũ |

Deploy y như trước: `pip install -r requirements.txt` → điền `.env` → `python bot.py`.
`index.html` phải nằm **cùng thư mục** với `bot.py` (bot tự serve ở route `/`).

---

## 2. Đã nối với API cũ

| Chức năng trong Mini App | API cũ được gọi |
|---|---|
| Tải dữ liệu đầu trang | `GET /api/me` + `GET /api/catalog` |
| Mua hàng (trừ số dư + gửi key qua Telegram) | `POST /api/purchases` |
| Mã giảm giá | `POST /api/vouchers/validate` |
| Nạp tiền (QR + nút "đã chuyển khoản") | `POST /api/deposits`, `POST /api/deposits/{id}/submitted`, `POST /api/deposits/{id}/cancel`, `GET /api/deposits/active` |
| Trang Admin trong Mini App | `GET /api/admin/overview`, `POST /api/admin/action` |

Danh mục, sản phẩm, gói thời hạn, giá, tồn kho, ảnh danh mục đều đọc trực tiếp từ database
của bot → **sửa ở đâu cũng đồng bộ ngay**, không có dữ liệu trùng.

---

## 3. QR nạp tiền: mã riêng cho từng đơn

- Nội dung chuyển khoản cố định của mỗi khách: **`NAP<ID Telegram>`** (VD: `NAP888888`) — mỗi người dùng có nội dung riêng, tự sinh theo Telegram User ID.
- QR lấy đúng **bank / số tài khoản / chủ tài khoản** mà server trả về (không hardcode, không sửa backend).
- Số tiền trên QR = số tiền khách nhập (giữ nguyên, không bị reset khi refresh).
- Nút **"TÔI ĐÃ CHUYỂN KHOẢN — KIỂM TRA NGAY"** vẫn gửi yêu cầu cho Admin để dự phòng; nếu Webhook nhận giao dịch khớp trước thì đơn được tự duyệt, nút duyệt tay sẽ không cộng trùng.

> Webhook Thuê API Bank nhận `POST /webhook/thueapibank`, xác thực header `signature`, đọc `transactions[]` (`type`, `transactionID`, `amount`, `description`) và chỉ tự cộng cho giao dịch `IN` có nội dung đúng `NAP<ID Telegram>`. Hệ thống đối chiếu đúng người dùng + số tiền thực nhận, cộng đúng số tiền vào số dư, ghi lịch sử nạp và chống cộng trùng bằng `transactionID`. Giao dịch `OUT` hoặc nội dung không hợp lệ bị bỏ qua.

---

## 4. Trang Admin trong Mini App

Vào: **Cá Nhân → "MỞ BẢNG QUẢN TRỊ"** (hoặc menu ☰ → Quản Trị Shop). Chỉ tài khoản trong `ADMIN_IDS` thấy.

| Tab | Chức năng |
|---|---|
| **Tổng quan** | Thống kê user / tổng nạp / số dư · bật-tắt bảo trì |
| **Danh mục & Sản phẩm** | Thêm/sửa/xóa danh mục, thêm sản phẩm, thêm gói thời hạn, đổi tên gói, sửa giá, sửa giá sell, dừng bán/bán lại, gán ID Shopyuri |
| **Kho Key** | Xem tồn kho từng gói, dán nhiều key 1 lúc → thêm vào kho + bot tự thông báo khách |
| **Người dùng** | Tìm theo ID/username, khóa/mở khóa, cấp quyền Seller, cộng/trừ số dư, xem lịch sử mua & nạp |
| **Ảnh & Hiển thị** | Upload **logo màn hình chờ** + **ảnh từng danh mục** (ảnh nén sẵn, lưu DB, mọi khách đều thấy) |
| **Công cụ** | Gửi thông báo toàn bộ khách · tạo mã giảm giá · bật/tắt bảo trì |

---

## 5. Ẩn những tab backend cũ không có API

Các mục này không có endpoint trong `bot.py` nên đã ẩn cho gọn (không báo lỗi):
`Top Nạp`, `Feedback`, `Nạp thẻ`, `Reset Key`, khu `Get Key`, `API Seller`.

Muốn bật lại thì sửa `SY_FEATURES` ở đầu khối adapter trong `index.html`
(và phải bổ sung API tương ứng ở backend).

---

## 6. Đổi tên shop

Mở `index.html`, tìm dòng:

```js
const SY_SHOP_NAME = 'JINNY SHOP';
const SY_TAGLINE   = 'Key bản quyền • Acc VIP • Giao tự động 24/7';
```

Sửa 2 dòng đó là đổi tên hiển thị (màn hình chờ + header + tiêu đề trình duyệt).

---

## 7. Kiểm tra nhanh sau khi deploy

1. Mở Mini App từ bot → màn hình chờ hiện logo (nếu đã upload) → vào trang chủ thấy danh mục + giá.
2. Mua thử 1 key → số dư trừ đúng, key hiện ngay + bot nhắn Telegram.
3. Vào Nạp tiền → nhập 20.000 → QR hiện số tiền + nội dung `NAP<ID>` → bấm nút kiểm tra → Admin nhận tin nhắn duyệt.
4. Vào Cá Nhân → mở bảng quản trị → thêm key / sửa giá thử → quay ra trang chủ thấy đổi ngay.


## 8. Cấu hình Thuê API Bank

1. Trong Railway Variables (hoặc `.env`), thêm `THUE_API_BANK_WEBHOOK_SECRET` bằng API KEY tại mục Webhooks của Thuê API Bank. Đây là API KEY dùng cho header `signature`, không phải Token API đọc lịch sử giao dịch.
2. Đặt `BANK_AUTO_APPROVE_DELAY=0` (hoặc 1–60 giây nếu cần độ trễ).
3. Đăng ký URL webhook: `https://TEN-MIEN-CUA-BAN/webhook/thueapibank`.
4. Chọn đúng kết nối BIDV OpenAPI và gửi kiểm thử. Endpoint nhận `POST`; mở URL bằng trình duyệt sẽ trả trạng thái kiểm tra GET, không thực hiện cộng tiền.
5. Cấu hình tài khoản nhận QR bằng `QR_BANK` (mặc định `BIDV`), `QR_ACCOUNT` (mặc định `8951190320`), `QR_HOLDER` (mặc định `BACH CONG HIEU HUY`); QR sẽ tự chứa số tiền và nội dung riêng `NAP<ID Telegram>` của từng người dùng.

Webhook chỉ tự cộng giao dịch `type=IN`, có `transactionID`, nội dung đúng `NAP<ID Telegram>`; giao dịch OUT, sai nội dung hoặc đã xử lý sẽ không cộng tiền. Không chia sẻ Token API hay API KEY trong ảnh/log công khai.

---

## 9. Nếu chuyển tiền rồi mà KHÔNG tự cộng (bản vá webhook)

Bản `bot.py` này đã được vá để **không im lặng nữa**: mọi lần Thuê API Bank gọi vào đều được lưu vào bảng `bank_webhook_raw`, kèm lý do khớp/không khớp.

Kiểm tra theo đúng thứ tự sau:

1. **Endpoint có sống không** — mở `https://TEN-MIEN/webhook/thueapibank` trên trình duyệt.
   Phải thấy `"status": true`, `"secret_configured": true` và `"webhook_requests_seen"`.
   - `webhook_requests_seen = 0` → webhook **chưa từng gọi tới**: URL đăng ký sai (domain Railway đổi), hoặc chưa bấm "Đẩy webhook" / chưa bật nhận biến động ở trang Thuê API Bank.
   - `secret_configured: false` → chưa set `THUE_API_BANK_WEBHOOK_SECRET` trong Railway Variables.
2. **Xem lý do từng lần gọi** — mở `https://TEN-MIEN/webhook/thueapibank/debug?key=API_KEY_CUA_BAN` (đúng API KEY ở mục Webhooks).
   - `note = bad_signature` → API KEY trong biến môi trường khác API KEY trên trang Webhooks.
   - `note = no_transactions` → body gửi tới không có giao dịch (chọn sai giao dịch hoặc sai kết nối ngân hàng).
   - `note = tx ... memo_no_match` → có tiền vào nhưng nội dung CK không đúng `NAP<ID>`, bot nhắn Telegram cho admin.
3. **Nội dung CK phải là `NAP<ID Telegram>`** — khách quét QR là tự điền; nếu khách tự gõ thì phải đúng, không thêm bớt.
4. **Số tiền**: bản vá đọc được cả `50000`, `50,000`, `50.000`, `50000.00`.
5. **Chống cộng trùng**: cùng `transactionID` chỉ cộng 1 lần — đẩy lại webhook cũ sẽ báo `duplicate`, không cộng 2 lần.

Nếu webhook sống, đúng key, đúng nội dung mà ví vẫn không tăng → xem bảng `deposits` và `bank_webhook_events` trong DB: giao dịch đã vào `bank_webhook_events` chưa. Chưa có = request chưa tới server.
