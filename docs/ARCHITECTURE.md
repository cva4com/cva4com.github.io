# Kiến trúc cva4.com

Đối chiếu với code ngày 26/12/2026, commit `d300668f`. Tài liệu lệch với code thì code đúng, sửa lại tài liệu.

## 1. Năm site trên một tên miền

Mỗi site là một repo GitHub riêng, tự deploy riêng. Chỉ `robots.txt` ở gốc tên miền có hiệu lực, nên repo này khai báo sitemap cho cả 5.

| Site | Repo | Thư mục trên máy | Công nghệ | Deploy | Tài liệu |
|---|---|---|---|---|---|
| https://cva4.com/ | `cva4com/cva4com.github.io` | `C:\Github\cva4com.github.io` | Hugo 0.148.2 extended, Hextra | Actions build, đẩy sang nhánh `gh-pages` | `docs/` của repo này |
| /gym/ | `cva4com/gym` | `C:\Github\gym` | Astro | Actions | `CLAUDE.md` trong repo |
| /rubik/ | `cva4com/Rubik` | `C:\Github\Rubik` | Astro, 18 ngôn ngữ | Actions | `CLAUDE.md` trong repo |
| /lotto/ | `cva4com/lotto` | `C:\Github\lotto` | HTML tĩnh, 9 ngôn ngữ | GitHub Pages tự chạy Jekyll | `CLAUDE.md` trong repo |
| /sleep/ | `cva4com/sleep` | `C:\Github\sleep` | HTML tĩnh, 8 ngôn ngữ | GitHub Pages, không có workflow trong repo | [SLEEP.md](SLEEP.md) |
| /all/ (789+ mẫu CV) | Chưa rõ | Chưa có trong các thư mục đã đưa | HTML tĩnh | Chưa rõ, bản trên web từ 30/09/2024 | Không có |

- Cả 5 site dùng chung Google Analytics `G-0SM6SYKD3T`, có cookie. `/all/` và trang gốc `/lotto/` chưa có GA.
- Đường dẫn phân biệt hoa thường: Rubik phải build với `/rubik`, dù repo tên `Rubik`. Từng build nhầm `/Rubik` làm hỏng toàn bộ CSS/JS.
- `http://app.cva4.com` là đích của nút "Get Started" ở trang chủ, source không có ở đây.

## 2. Repo này

| Đường dẫn | Vai trò |
|---|---|
| `hugo.yaml` | Cấu hình: ngôn ngữ, menu, GA, `params.robotsSitemaps`, ảnh chia sẻ mặc định |
| `content/_index.md`, `_index.vi.md` | Trang chủ, thẻ "Our Services" |
| `content/tuts/tts/` | Hướng dẫn cài TTS bằng Conda (nội dung chính đang phát triển) |
| `content/tuts/coding/` | Trợ lý lập trình AI |
| `content/blog/`, `content/story/` | Blog CV / việc làm, truyện ngụ ngôn |
| `content/posts/`, `content/docs/` | Trang mẫu cũ, đã ẩn khỏi Google và sitemap |
| `content/download/` | Nội dung mẫu về K3s, chờ chốt |
| `layouts/_partials/head.html` | Bản sao của theme, chỉ đổi `<title>` trang chủ |
| `layouts/_partials/custom/head-end.html` | hreflang, og:locale, JSON-LD (WebSite, BreadcrumbList, BlogPosting, TechArticle) |
| `layouts/_partials/utils/page-description.html` | Ghi đè theme: tự cắt tóm tắt khoảng 155 ký tự khi trang không có `description` |
| `layouts/robots.txt` | In danh sách sitemap từ `params.robotsSitemaps` |
| `layouts/shortcodes/hextra/hero-section.html` | Ghi đè theme: tiêu đề mục ở trang chủ |
| `static/images/`, `static/audio/` | Ảnh và âm thanh; `/images/x.png` = `static/images/x.png` |
| `themes/hextra` | Git submodule, `v0.13.0-7-ge58687e`. Không sửa |
| `eStartup/` | Template cũ, Hugo không build |

URL: `content/tuts/tts/auk.md` → `/tuts/tts/auk/`; `auk.vi.md` → `/vi/tuts/tts/auk/`.

### Chỉ có trên máy, git bỏ qua

Mất ổ đĩa là mất: `layouts/_default/list.rss.xml`, `content/tuts/tts/audio/`, `content/tuts/coding/a.json`, `content/blog/fresh-graduates - Copy.md`, `hugo.work`, một số ảnh chụp trong `static/images/`.

Vì `list.rss.xml` chỉ có trên máy, RSS khi chạy local có thể khác bản trên web. Danh sách bỏ qua nằm trong `.gitignore`, hiện là thay đổi chưa commit của người dùng.

## 3. Deploy

`.github/workflows/deploy.yml`: push lên `main` → tải Hugo 0.148.2 → build → `cp -R public/*` vào nhánh `gh-pages` → commit, push.

Hai hệ quả:

1. **Xóa hoặc đổi tên trang không gỡ trang cũ khỏi web.** Bước deploy chỉ chép đè, không xóa. Trang biến mất khỏi sitemap nhưng URL cũ vẫn mở được, trừ khi xóa tay trong nhánh `gh-pages`.
2. **Push chỉ có tài liệu (`CLAUDE.md`, `docs/`) thì Actions có thể báo đỏ** ở bước Deploy với "nothing to commit", vì web build ra y hệt bản cũ. Web không bị ảnh hưởng, không cần sửa gì.

Ngày 26/10/2026 đã cập nhật theme Hextra và nâng Hugo từ 0.133.1 lên 0.148.2 trong cùng buổi. Đổi phiên bản theme thì phải kiểm tra phiên bản Hugo đi kèm.

## 4. Chạy thử trên máy

```bash
git submodule update --init   # lần đầu, sau khi clone
hugo server                   # http://localhost:1313
hugo                          # build ra public/
```

Dùng Hugo **extended 0.148.2** cho giống bản deploy. Build cần mạng để tải FlexSearch và Medium Zoom từ jsdelivr.

Môi trường của Claude thường không vào được jsdelivr. Khi đó build bản sao ở thư mục tạm, kèm file ghi đè:

```yaml
# over.yaml, không đưa vào repo
params:
  search: {enable: false}
  imageZoom: {enable: false}
```

```bash
hugo --config hugo.yaml,over.yaml -d ../out
```
