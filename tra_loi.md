**1. Với mỗi địa chỉ, dự đoán: ai mở được, trình duyệt hiện gì, vì sao.**

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
|---|---|---|---|
| A | Chỉ máy có tệp ở đúng đường dẫn đó. | Máy Vy hiện trang, máy khác báo lỗi **Can't Find the File**. | `file:///` chỉ đọc ổ `D:` trên máy đang mở, không qua máy chủ. |
| B | Ai có mạng cũng mở được. | Trang Đăng ký phòng tự học | File nằm trên máy chủ. |
| C | Ai cũng vào được máy chủ nhưng không ai thấy trang | Lỗi 404 Not Found | `indx.html` thiếu chữ "e". |

**2. Tách địa chỉ B thành ba phần, nói trình duyệt dùng mỗi phần làm gì.**

Địa chỉ B: `https://kytucxa.example/phong-tu-hoc/index.html`

- Giao thức: `https://` → trình duyệt gửi yêu cầu và nhận trang từ máy chủ.
- Tên miền: `kytucxa.example` → trình duyệt tìm máy chủ cần gọi.
- Đường dẫn: `/phong-tu-hoc/index.html` → trình duyệt lấy file index.html trong thư mục phong-tu-hoc của máy chủ.

**3. Tự kiểm dự đoán về A: mở một địa chỉ bắt đầu bằng `file` trỏ tới tệp không có thật trên máy bạn, chép lại mã lỗi.**

- Địa chỉ (không có thật): `file:///Users/julia/Documents/BTVN/part1.html`
- Mã lỗi: **Safari Can't Find the File**

**4. Chọn địa chỉ dán lên bảng tin, giải thích bằng một câu.**

Dán B, vì địa chỉ B nằm trên máy chủ nên máy ai cùng mở được