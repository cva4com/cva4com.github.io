# Plan: Tối ưu SEO, sitemap và Google Analytics cho 5 trang cva4.com

- Ngày tạo: 2026-12-23 · Model: Opus 5.6 · Trạng thái: ✅ Đã sửa code, chờ push và test thủ công
- File này nằm ngoài `content/` và `static/` nên Hugo không đưa lên web.

## 1. Prompt của tôi

> dự vào các folder source đã cung cấp
> tối ưu SEO, thêm Sitemap, kiểm tra Google Analytics .v.v. cho tất cả
> https://cva4.com · https://cva4.com/gym/ · https://cva4.com/rubik/ · https://cva4.com/lotto/ · https://cva4.com/sleep/

| Câu hỏi làm rõ | Trả lời |
|---|---|
| Giai đoạn dự án | Tất cả đang phát triển |
| GA cho Gym và Rubik | Lần đầu chọn "GA4 không cookie"; sau khi biết báo cáo gần như trống, đổi thành **GA4 có cookie** |
| Trang gốc `/lotto/` | Giữ README |
| Nơi lưu Plan | `cva4com.github.io/docs/plans/`, nếu không ảnh hưởng website |

## 2. Yêu cầu theo cách hiểu của AI

Cả 5 trang có SEO kỹ thuật đúng, có sitemap, có Google Analytics (`G-0SM6SYKD3T`) và sửa lỗi đường dẫn đang làm hỏng Rubik.

**Ngoài phạm vi:** trang `/all/` (không có source trong các thư mục đã đưa), URL riêng cho từng ngôn ngữ của Lotto và Sleep, commit / push, thao tác trong Google Search Console, banner xin đồng ý cookie.

## 3. Hiện trạng trước khi sửa (kiểm tra trên web ngày 2026-12-23)

| Trang | GA | Sitemap | Vấn đề |
|---|---|---|---|
| cva4.com | Có | Có, chưa khai báo trong robots.txt | Title "CVA4", không có og:image, không có hreflang trong HTML |
| /gym/ | Không | Có, lẫn 6 trang noindex | Thiếu og:image, og:url, dữ liệu có cấu trúc |
| /rubik/ | Không | Trỏ sai về `cva4com.github.io/Rubik` | **Các CSS/JS đã kiểm tra đều 404** vì build với `/Rubik`, trang thật là `/rubik` |
| /lotto/ | 26 trang con | Không | Thiếu canonical, dữ liệu có cấu trúc |
| /sleep/ | Có | Không | Thiếu canonical, og:*, dữ liệu có cấu trúc |

## 4. Đã thay đổi

| Dự án | Việc | File chính |
|---|---|---|
| Rubik | Mặc định build sang `https://cva4.com` + `/rubik`; trang gốc bỏ noindex, thêm canonical, hreflang tuyệt đối | `astro.config.ts`, `src/pages/index.astro`, test và README liên quan |
| Rubik | GA4, chỉ chạy trên `cva4.com` | `src/data/analytics.json`, `src/layouts/BaseLayout.astro` |
| Rubik | Trang quyền riêng tư 18 ngôn ngữ ghi rõ GA và cookie | `src/content/legal/*/privacy.md` |
| Rubik | Bộ đếm online cho phép origin `https://cva4.com` | `workers/online-counter/wrangler.jsonc` |
| Gym | GA4, og:image, og:url, Twitter Card, dữ liệu có cấu trúc, mô tả riêng cho nhiều trang | `src/layouts/Base.astro`, `src/config/site.ts`, `public/og.png` |
| Gym | Sitemap bỏ các trang "Sắp có" (noindex) | `astro.config.mjs` |
| Gym | Quyền riêng tư (Anh, Việt) và chân trang bỏ câu "không cookie theo dõi" | `src/lib/legal.ts`, `src/i18n/ui.ts` |
| cva4.com | robots.txt khai báo sitemap của cả 5 trang | `layouts/robots.txt`, `hugo.yaml` |
| cva4.com | Title trang chủ, mô tả Anh / Việt cho trang chính và bài Blog | `content/**` (chỉ front matter) |
| cva4.com | hreflang, dữ liệu có cấu trúc, ảnh chia sẻ mặc định, mô tả tự động gọn hơn | `layouts/_partials/**`, `static/images/cva4-og.png` |
| cva4.com | Ẩn "My First Post", danh sách Posts và Docs mẫu khỏi Google | `content/posts/`, `content/docs/` |
| Lotto | `sitemap.xml` (27 URL), canonical, title / mô tả mới, Twitter Card, dữ liệu có cấu trúc | 26 file `.html` |
| Sleep | `sitemap.xml`, canonical, og:*, Twitter Card, dữ liệu có cấu trúc, title / mô tả mới | `index.html` |

Vì sao không dùng GA4 không cookie: đã thử `client_storage: 'none'` thì GA vẫn đặt cookie; `analytics_storage: 'denied'` không đặt cookie nhưng Google chỉ đưa dữ liệu đó vào báo cáo khi đủ ngưỡng mô hình hóa, trong đó có 1.000 người dùng mỗi ngày đã đồng ý (https://support.google.com/analytics/answer/11161109).

## 5. Kiểm tra tự động đã chạy

| Kiểm tra | Kết quả |
|---|---|
| Rubik: lint, kiểu TypeScript / Astro, 1.756 unit test, bản dịch lỗi thời | ✅ Đạt |
| Rubik: build 1.876 trang; 1.872 URL trong sitemap mở được, canonical khớp, có GA; 0 link / CSS / JS nội bộ hỏng | ✅ Đạt |
| Rubik: định dạng Prettier (toàn repo) | ✅ Đạt sau khi sửa `tests/e2e/i18n.spec.ts` |
| Rubik: E2E Playwright, 75 test | ✅ Đạt; 1 test đạt ở lần chạy lại (`where-am-i.spec.ts:105`) |
| Gym: 47 unit test, build 78 trang, 69 URL trong sitemap, 0 link nội bộ hỏng | ✅ Đạt |
| Gym: `astro check` | ⬜ Không chạy được với TypeScript 7 (có từ trước) |
| cva4.com: build Hugo 0.148.2 (bản dùng trong deploy), tắt tìm kiếm và phóng ảnh vì máy thử không tải được CDN | ✅ Đạt; nội dung chỉ khác đoạn giới thiệu ở trang Blog |
| Lotto, Sleep: sitemap hợp lệ, canonical khớp, có GA, JSON-LD hợp lệ | ✅ Đạt |

## 6. Việc bạn cần làm

1. Xem `git diff` từng repo, chỉ `git add` các file cần. **Không** thêm `content/blog/fresh-graduates - Copy.md` (sẽ thành bài trùng trên web).
2. Push **Rubik trước** vì trang đang hỏng, rồi Gym, Lotto, Sleep, cuối cùng là `cva4com.github.io` (robots.txt trỏ tới sitemap của các trang kia).
3. Chạy checklist ở mục 7.
4. Google Search Console: thêm tên miền `cva4.com` (xác minh qua DNS), vào **Sitemaps** và gửi:
   - `https://cva4.com/sitemap.xml`
   - `https://cva4.com/gym/sitemap-index.xml`
   - `https://cva4.com/rubik/sitemap-index.xml`
   - `https://cva4.com/lotto/sitemap.xml`
   - `https://cva4.com/sleep/sitemap.xml`
5. Nếu dùng bộ đếm online của Rubik: chạy lại `npx wrangler deploy` trong `workers/online-counter`.

| Repo | Commit message gợi ý |
|---|---|
| Rubik | `Fix base path for cva4.com/rubik, add GA4 and update privacy policy` |
| gym | `Add GA4, Open Graph image and structured data` |
| lotto | `Add sitemap, canonical URLs and structured data` |
| sleep | `Add sitemap, Open Graph tags and structured data` |
| cva4com.github.io | `Improve SEO metadata and list all sitemaps in robots.txt` |

## 7. Checklist test thủ công

### FE / UI

Lần test gần nhất: chưa test

| # | Mục kiểm thử | Kết quả | Thời gian | Ghi chú |
|---|---|---|---|---|
| FE-1 | https://cva4.com/rubik/ tự chuyển sang ngôn ngữ của bạn, hiện đủ giao diện, không lỗi 404 trong DevTools → Network | ⬜ Chưa test | | |
| FE-2 | https://cva4.com/rubik/vi/play/ xoay được cube 3D | ⬜ Chưa test | | |
| FE-3 | https://cva4.com/rubik/vi/legal/privacy/ có mục Google Analytics và cookie `_ga` | ⬜ Chưa test | | |
| FE-4 | https://cva4.com/gym/vi/ chân trang chỉ còn "Không cần đăng nhập"; trang quyền riêng tư có Google Analytics | ⬜ Chưa test | | |
| FE-5 | https://cva4.com/ và /vi/ có title và mô tả riêng, giao diện không đổi; tìm kiếm và phóng ảnh vẫn chạy | ⬜ Chưa test | | |
| FE-6 | https://cva4.com/lotto/vietnam.html và https://cva4.com/sleep/ hoạt động như trước, đổi ngôn ngữ được | ⬜ Chưa test | | |

### SEO / Analytics

Lần test gần nhất: chưa test

| # | Mục kiểm thử | Kết quả | Thời gian | Ghi chú |
|---|---|---|---|---|
| SEO-1 | https://cva4.com/robots.txt liệt kê 5 sitemap, bấm vào từng link đều mở được | ⬜ Chưa test | | |
| SEO-2 | GA4 → Báo cáo → Thời gian thực: mở lần lượt 5 trang (tắt chặn quảng cáo), thấy lượt truy cập từ `/gym/` và `/rubik/` | ⬜ Chưa test | | |
| SEO-3 | https://search.google.com/test/rich-results với một trang mỗi site: không có lỗi | ⬜ Chưa test | | |
| SEO-4 | Dán link cva4.com, /gym/vi/, /sleep/ vào Facebook hoặc Zalo: hiện ảnh và mô tả | ⬜ Chưa test | | |
| SEO-5 | Search Console: cả 5 sitemap ở trạng thái Thành công | ⬜ Chưa test | | |

## 8. Phát hiện thêm (chưa sửa, cần xác nhận)

| Vấn đề | Vị trí | Mức độ | Đề xuất |
|---|---|---|---|
| Trang danh mục CV lớn không có GA, mô tả, canonical | `/all/` (không có source) | Cao | Thêm thư mục source để làm tiếp |
| GA4 đặt cookie khi chưa hỏi, khách EU / Anh thường phải được hỏi trước | Cả 5 trang | Trung bình | Thêm banner đồng ý hoặc tắt cookie cho khách EU |
| Lotto và Sleep đổi ngôn ngữ trên cùng một URL nên Google chủ yếu thấy bản tiếng Anh | `lotto`, `sleep` | Trung bình | Tạo URL riêng cho từng ngôn ngữ |
| `/lotto/` không có GA vì đang hiện README | `lotto` | Trung bình | Tạo `index.html` |
| Trang Download là nội dung mẫu về K3s, title gõ sai "Donwload" | `content/download/` | Trung bình | Viết nội dung thật hoặc bỏ khỏi menu |
| Nhiều trang thẻ (tag) mỏng nằm trong sitemap | cva4.com `/tags/` | Thấp | Cân nhắc noindex |
| Tiêu đề hai bài về CV còn ghi năm 2024 | `content/blog/` | Thấp | Cập nhật nội dung và năm |
| Unit test nhận màu "ban ngày" mất 3,5–4 giây, sát giới hạn 5 giây nên đôi khi rớt khi máy bận | `Rubik/tests/unit/scan-colors.test.ts` | Thấp | Tăng timeout của test này lên 20 giây |
| Spec của Rubik ghi "Analytics chọn loại không đặt cookie" | `Rubik/docs/specs/001-rubik-a4-website/spec.md` | Thấp | Cập nhật theo quyết định mới |

## 9. Rủi ro và rollback

- `layouts/_partials/head.html` là bản sao của theme Hextra: khi nâng cấp theme cần đối chiếu lại.
- Mỗi repo độc lập: có lỗi thì `git revert` commit của repo đó. Tắt GA: để trống `ga4Id` (Rubik) hoặc đổi `provider` thành `'none'` (Gym).

## 10. Nhật ký triển khai

- 2026-12-23 (Opus 5.6): khảo sát source và web, sửa 5 dự án, build và kiểm tra. Không commit, không push.
- 2026-12-23 (Opus 5.6): GitHub Actions của Rubik lỗi ở bước `format:check` do `tests/e2e/i18n.spec.ts` chưa đúng định dạng Prettier; đã sửa, chạy lại các bước CI.
