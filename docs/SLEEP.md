# Site Sleep: https://cva4.com/sleep/

Tài liệu đặt ở đây chứ không ở repo `sleep`, vì site đó đưa thẳng file trong repo lên web: thêm `.md` vào đó thì file có thể thành trang công khai (Lotto đang như vậy).

Repo `cva4com/sleep`, thư mục `C:\Github\sleep`, nhánh `main`. HTML, CSS, JS thuần; không build, không test tự động. Push là lên web.

## File

| File | Vai trò |
|---|---|
| `index.html` | Trang duy nhất; khối SEO, JSON-LD, GA trong `<head>`; chữ mặc định tiếng Anh |
| `js/app.js` | Công thức, vẽ kết quả, lưu trạng thái, chia sẻ |
| `js/i18n.js` | Nạp ngôn ngữ, gắn chữ qua `data-i18n` và `data-i18n-attr` |
| `locales/index.json` + 8 file | en, fr, es, de, vi, ja, ko, zh; mỗi file 48 khóa, đang khớp nhau |
| `css/style.css` | Màu là biến CSS trong `:root`; khung sóng `.wave-stage` luôn dùng bảng màu đêm |
| `images/` | 3 ảnh PNG; `90-minute-sleep-cycle.png` là ảnh chia sẻ |
| `sitemap.xml` | Sửa tay, xem [SITEMAP.md](SITEMAP.md) |

## Cách tính

- Giờ dậy = giờ lên giường + 15 phút vào giấc + số chu kỳ × 90 phút. Chiều ngược lại thì trừ.
- Hiện 3 kết quả theo thứ tự 6, 5, 4 chu kỳ; 5 chu kỳ là "lý tưởng".
- Hằng số ở đầu `app.js`: `FALL_ASLEEP_MIN`, `CYCLE_MIN`, `CYCLE_OPTIONS`, `DISPLAY_ORDER`, `IDEAL_CYCLES`. Giờ gợi ý: `WAKE_PRESETS`, `SLEEP_PRESETS`.
- Giờ bên trong luôn là 24h; 12h chỉ là cách hiển thị.

## Lưu trữ và link chia sẻ, không đổi tên

- localStorage: `sleepcycle_lang`, `sleepcycle_theme`, `sleepcycle_mode`, `sleepcycle_time`, `sleepcycle_format`.
- Tham số URL: `mode` (`wake` / `sleep`), `time` (`HH:MM`), `format` (`12` / `24`). Đổi tên là hỏng link đã gửi.

## Quy tắc khi sửa

- Chữ mới: thêm khóa vào đủ 8 file `locales/*.json` và chữ tiếng Anh trong `index.html`.
- Thêm ngôn ngữ: thêm `locales/xx.json`, một dòng trong `locales/index.json`, và mã vào `inLanguage` của JSON-LD.
- Đổi title hoặc mô tả: sửa đủ `<title>`, `description`, `og:*`, JSON-LD.
- Giữ câu ở chân trang: chỉ để tham khảo, không thay tư vấn y tế.
- Chạy thử qua máy chủ, ví dụ `python -m http.server`; mở thẳng file thì không nạp được `locales`.
- Sửa xong đổi `lastmod` trong `sitemap.xml`.

## Phát hiện, chưa sửa

- Khóa `results.fall_asleep_note` ghi "14 phút" trong khi code tính 15. Khóa này hiện không được dùng nên người xem không thấy.
- Đổi ngôn ngữ trên cùng một URL nên Google chủ yếu thấy bản tiếng Anh.
