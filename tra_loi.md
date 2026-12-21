# Báo cáo phông chữ - Bài N4 (Tiệm may áo dài Lụa Mây)

## 1. Tệp phông tải về (DevTools > Network > lọc Font, bật Disable cache)

### Trang `index.html`
- Số tệp phông tải về: (ghi số tệp đếm được)
- Tên các tệp:
  - (ghi tên đầy đủ từng tệp, ví dụ: xxx.woff2)

### Trang `dat-lich.html`
- Số tệp phông tải về: (ghi số tệp đếm được)
- Tên các tệp:
  - (ghi tên đầy đủ từng tệp, ví dụ: xxx.woff2)

*Giải thích ngắn:* Số tệp phông tải về không bằng số độ đậm (3 độ đậm là Lexend 400, 500 và Literata 700) vì Google Fonts chia mỗi họ phông thành nhiều tệp theo bảng chữ (`vietnamese`, `latin`, `latin-ext`...) và chỉ tải bảng chữ có ký tự xuất hiện trên trang. Đồng thời, mỗi tệp phông của `Lexend` và `Literata` đều phủ nhiều độ đậm.

## 2. Kết quả Rendered Fonts (DevTools > Elements > Computed > Rendered Fonts)

| Phần tử | Phông đo được | Nguồn (nếu cần ghi) |
| --- | --- | --- |
| `h1` trang `index.html` ("Tiệm may áo dài Lụa Mây") | (điền phông đo được; kỳ vọng: Literata) | (Network resource) |
| `h1` trang `dat-lich.html` ("Đặt lịch đo áo dài") | (điền phông đo được; kỳ vọng: Literata) | (Network resource) |
| Liên kết "Đặt lịch đo" | (điền phông đo được; kỳ vọng: Lexend) | (Network resource) |
| Ô tiêu đề "Kiểu áo" (`th`) | (điền phông đo được; kỳ vọng: Lexend) | (Network resource) |
| Nhãn "Họ tên" (`label`) | (điền phông đo được; kỳ vọng: Lexend) | (Network resource) |
| Ô nhập "Họ tên" (`input`) | (điền phông thật sự hiện trên máy bạn) | (Local file) |

### Vì sao ô nhập "Họ tên" dùng phông khác nhãn "Họ tên"?
Các phần tử điều khiển biểu mẫu như `input`, `select`, `textarea` và `button` không tự kế thừa thuộc tính `font-family` từ `body`. Bảng kiểu mặc định của trình duyệt (user-agent stylesheet) gán trực tiếp phông hệ thống riêng cho chúng, nên quy tắc chọn trực tiếp đó thắng giá trị kế thừa từ `body`. Ngược lại, thẻ `label` không bị trình duyệt ghi đè phông mặc định nên vẫn kế thừa `Lexend` từ `body`.