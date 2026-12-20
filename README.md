# JINNY SHOP — Mini App giao diện mới (nối API cũ)

Bản này **giữ nguyên 100% backend** (`bot.py` y như file gốc — không sửa 1 dòng nào).
Toàn bộ phần nối dữ liệu nằm trong `index.html`, gọi đúng các API cũ mà bot đã có.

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

## 3. QR nạp tiền: 1 mã cố định / user

- Nội dung chuyển khoản cố định của mỗi khách: **`NAP<ID Telegram>`** (VD: `NAP888888`).
- QR lấy đúng **bank / số tài khoản / chủ tài khoản** mà server trả về (không hardcode, không sửa backend).
- Số tiền trên QR = số tiền khách nhập (giữ nguyên, không bị reset khi refresh).
- Nút **"TÔI ĐÃ CHUYỂN KHOẢN — KIỂM TRA NGAY"** vẫn như cũ: bấm là gửi yêu cầu cho Admin,
  Admin bấm ✅ DUYỆT trong Telegram là tiền vào ví.

> ⚠️ Lưu ý: webhook SePay của bot chỉ tự cộng khi nội dung CK đúng dạng `SEVQR<ID>NAP<id đơn>`.
> Vì mã đang để cố định `NAP<ID>` nên tiền sẽ **không auto cộng**, phải duyệt tay bằng nút
> (hoặc Admin cộng tay trong phần Người dùng). Nếu muốn auto cộng trở lại thì phải dùng mã theo đơn.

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
