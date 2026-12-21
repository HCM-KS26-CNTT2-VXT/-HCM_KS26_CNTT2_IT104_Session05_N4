# Giải thích bộ chọn CSS (Bài N3)

| Bộ chọn | Số phần tử khớp | Vì sao không dùng bộ chọn rộng hơn |
| --- | --- | --- |
| `h1, h2` | 4 | Không dùng `*` hay `body` vì sẽ đổi phông chữ và màu của các liên kết trong `<nav>`, các danh sách và đoạn `<p>` trong `<footer>` vốn cần giữ mặc định. |
| `.schedule > li` | 4 | Không dùng `li`, `ul li` hay `.schedule li` vì `li` và `ul li` sẽ tác động cả 15 thẻ `li` trên trang (làm sai `<nav>`, giải thưởng và lưu ý), còn `.schedule li` sẽ khớp luôn 4 mục trận đấu cấp 2. |
| `.schedule > li > ul > li` | 4 | Không dùng `.schedule li`, `ul ul li` hay `.schedule ul li` vì `.schedule li` sẽ ghi đè 4 mốc giờ cấp 1, `ul ul li` có thể ảnh hưởng nhầm nếu danh sách giải thưởng hoặc lưu ý sau này có cấp con, còn `.schedule ul li` sẽ ăn sang cả cấp 3 nếu lịch được lồng thêm. |

Ghi chú: do `font-weight` và `color` kế thừa từ `.schedule > li` xuống danh sách con, quy tắc thứ ba giúp đưa 4 mục trận đấu về đúng `font-weight: 400` và `color: rgb(61, 61, 61)`.
