# Jinny Shop — bản vá webhook Thuê API Bank (BIDV)

Bản này thay `bot.py` + `index.html` của repo đang chạy trên Railway.
Không đổi database schema cũ, chỉ **thêm** 2 bảng log (`bank_webhook_raw`, `bank_webhook_events` đã có từ trước).

---

## 1. Vì sao trước đây "quét chuyển tiền rồi vẫn không tự cộng tiền"

Code cũ bỏ qua giao dịch mà **không ghi lại gì**, nên nhìn vào không biết tắc ở đâu. Có 5 chỗ nó nuốt im lặng:

| # | Chỗ nuốt | Code cũ | Bản vá |
|---|---|---|---|
| 1 | Chỉ nhận header `signature` | thiếu/sai → 401 | nhận `signature`, `x-api-key`, `x-signature`, `apikey`, `authorization: Bearer ...`, query `?key=`, field trong body |
| 2 | `payload.status` phải đúng `"success"` | khác → 400, không xử lý | không bắt buộc field này |
| 3 | Nội dung CK phải đúng `SEVQR<uid>NAP<deposit_id>` | khác → `matched:false`, im lặng | nhận **cả** `SEVQR<uid>NAP<id>` **và** `NAP<uid>`; có đơn pending cùng số tiền thì duyệt đơn đó, không có thì tạo đơn approved rồi cộng |
| 4 | Số tiền phải là `\d+(\.0+)?` | `100000.00`, `100.000` → bỏ | parse được `100000`, `100000.00`, `100.000`, `50,000` |
| 5 | Body phải đúng shape | `{data:{...}}`, list, 1 giao dịch lẻ → bỏ | nhận list / `transactions` / `data` / `items` / `results` / object lẻ |

Ngoài ra bản vá chặn cộng trùng theo `transactionID` và ghi log mọi request vào `bank_webhook_raw`.

---

## 2. Cách deploy

1. Giải nén, chép `bot.py` + `index.html` đè lên repo (giữ nguyên `requirements.txt`, `Procfile`, `railway.toml`).
2. Railway → **Redeploy** (Deploy latest commit hoặc Restart).
3. Railway → Variables, kiểm tra:

```
THUE_API_BANK_WEBHOOK_SECRET = <API KEY ở mục Webhooks bên Thuê API Bank>
QR_BANK   = BIDV
QR_ACCOUNT= 8951190320
QR_HOLDER = BACH CONG HIEU HUY
QR_MEMO_PREFIX = NAP
```

> Dán key bằng tay, **không copy kèm dấu cách / xuống dòng**. Nếu Railway còn `QR_BANK=VietinBank` hay `QR_ACCOUNT=106888702650` thì code tự map sang BIDV, nhưng tốt nhất sửa lại cho đúng.

4. Bên Thuê API Bank → Webhooks: URL `https://botshop-production-fa768923.up.railway.app/webhook/thueapibank`, chọn kết nối BIDV.

---

## 3. Kiểm tra sau khi deploy

**a) Endpoint sống + secret đã nạp chưa:**

```
GET https://botshop-production-fa768923.up.railway.app/webhook/thueapibank
```

Bản cũ trả: `{"status":true,"service":"thueapibank-webhook","method":"POST"}`
Bản vá trả **thêm**: `secret_configured`, `memo_example`, `webhook_requests_seen`, `last_request_at`.
→ Nếu **không** thấy mấy field đó nghĩa là **chưa deploy đúng bản vá**.

**b) Bấm "Đẩy webhook đã chọn" bên Thuê API Bank, rồi mở:**

```
https://botshop-production-fa768923.up.railway.app/webhook/thueapibank/diag?key=API_KEY_CUA_MAY
```

(đường `/webhook/thueapibank/debug?key=...` cũng chạy, hai đường giống nhau)

Trả về:

- `raw_requests` — 20 request gần nhất: header (đã lọc `authorization`/`cookie`), body nguyên văn, `note`
- `matched_transactions` — các `transactionID` đã xử lý
- `open_deposits` — đơn đang chờ

Đọc `note` là biết tắc ở đâu:

| note | Nghĩa |
|---|---|
| `bad_signature` | key gửi lên không khớp env |
| `missing_secret` | env `THUE_API_BANK_WEBHOOK_SECRET` rỗng |
| `no_transactions` | body hợp lệ nhưng không có giao dịch nào |
| `invalid_json` | body không phải JSON |
| `tx ... memo_no_match` | có tiền vào nhưng nội dung CK không có `NAP<id>` |

**c) Sai chữ ký thì response 401 có gợi ý (không lộ key):**

```json
{"detail":{"error":"Invalid signature","signature_header_received":"signature",
 "received_length":32,"expected_length":33,"hint":"..."}}
```

`received_length` khác `expected_length` → key dán thừa/thiếu ký tự.

---

## 4. Nội dung chuyển khoản

- Đơn tạo từ Mini App: nội dung `NAP<Telegram user id>` (ví dụ `NAP7538006195`)
- Bản cũ để lại `SEVQR<uid>NAP<deposit_id>` vẫn khớp được (đúng số tiền + đúng nội dung thì duyệt đơn đó)
- Giao dịch `type = OUT` (tiền ra) bị bỏ qua

---

## 5. Đã kiểm tra / chưa kiểm tra

- Đã: `python -m py_compile bot.py` pass (không lỗi cú pháp).
- Chưa: chưa chạy được với Postgres + secret thật trên Railway (không có quyền vào project đó).
  Sau khi deploy, gửi 1 giao dịch thật rồi xem `/diag` là xác nhận được ngay.
