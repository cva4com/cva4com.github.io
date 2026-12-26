# TODO

Việc riêng của Gym và Rubik nằm ở `docs/TODO.md` trong repo của chúng; của Lotto ở `docs/HANDOVER.md` mục 3.

## Cần bạn chốt / duyệt

- Bài OpenCode tiếng Việt: thay đổi chưa commit có 2 link chatgpt.com ở cuối bài, bỏ hay giữ? → `content/tuts/coding/opencode.vi.md`
- Bài FireRedTTS-2 (Anh, Việt) chưa commit: đăng hay chưa? Đăng thì phải xếp lại `weight`, đang trùng số 8 với dots.tts → `content/tuts/tts/firered.md`
- Thẻ Lotto ở trang chủ: đổi link sang `/lotto/world.html`? `/lotto/` đang hiện README → `content/_index.md`
- Dòng giới thiệu trang Showcase bản Anh không căn giữa vì còn class kiểu cũ `hx-`: sửa không? → `content/showcase/index.md`
- 2 shortcode `alert.html`, `colour.html` chưa commit và không bài nào dùng: giữ hay xóa? → `layouts/shortcodes/`
- Google Analytics đặt cookie khi chưa hỏi khách, khách EU / Anh thường phải được hỏi trước: thêm banner hay không, cho cả 5 site → [plan 001](plans/001-seo-sitemap-analytics.md)
- Trang Download là nội dung mẫu về K3s, title gõ sai "Donwload": viết lại hay bỏ khỏi menu? → `content/download/`
- Tài liệu nội bộ của Lotto đang mở được trên web, ví dụ `/lotto/docs/HANDOVER.html`: để vậy hay chặn? → repo `lotto`
- Trang thẻ `/tags/` chiếm hơn nửa sitemap: có noindex không? → [cách làm sitemap](SITEMAP.md)
- Thêm `lastmod` cho các bài hướng dẫn cũ? → [cách làm sitemap](SITEMAP.md)
- Lotto và Sleep: tạo URL riêng cho từng ngôn ngữ? → [plan 001](plans/001-seo-sitemap-analytics.md)
- Deploy không xóa trang cũ và có thể báo đỏ khi chỉ đổi tài liệu: có sửa workflow không? → [kiến trúc](ARCHITECTURE.md)

## Đang làm dở

- SEO, sitemap, Analytics: code xong, còn 11 mục test thủ công → [plan 001](plans/001-seo-sitemap-analytics.md)

## Cần làm

- Gửi 5 sitemap trong Search Console, nếu chưa gửi → [cách làm sitemap](SITEMAP.md)
- Trang `/all/`: tìm source, rồi thêm GA, mô tả, canonical, sitemap → chưa có Plan

## Để sau

- Hai bài về CV còn ghi năm 2024 trong tiêu đề → `content/blog/`
- Rubik: test màu "ban ngày" sát giới hạn 5 giây, đôi khi rớt trên CI; tăng timeout lên 20 giây → `Rubik/tests/unit/scan-colors.test.ts`
