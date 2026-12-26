# Quy tắc làm việc

## 1. Quy trình

1. Chưa rõ thì hỏi từng câu, có lựa chọn. Việc lớn thì nhắc lại yêu cầu và chờ xác nhận.
2. Thêm tính năng: `docs/specs/NNN-ten/` gồm `spec.md`, `plan.md`, `test.md`, `changelog.md`. Việc gọn: một file `docs/plans/NNN-ten.md`. Hai thư mục đánh số riêng; `plans` đã có 001, `specs` chưa có.
3. Đổi giao diện thì mockup phải được duyệt trước khi code. Thêm bài viết theo khuôn có sẵn thì không cần plan và mockup.
4. Bug từ mức trung bình: lập hồ sơ ở `docs/issues/NNN-ten/` trước, được duyệt mới sửa.
5. Xong thì chạy mục 5, đưa lệnh commit, cập nhật `docs/TODO.md`.
6. Dự án không có back-end và API: các phần đó trong plan ghi "Không áp dụng".

## 2. Git và file

- Người dùng tự commit và push. Lệnh `git add` luôn liệt kê từng file: repo đang có thay đổi riêng của người dùng chưa muốn đăng (xem `TODO.md`).
- File trên máy là CRLF. Script sửa file phải giữ nguyên (Python: mở với `newline=''`). Sửa tại chỗ, không chép lại cả file từ kết quả công cụ.
- Đọc lại file ngay trước khi sửa, vì người dùng hay tự sửa giữa các lượt.
- Không sửa `themes/hextra`. Cần đổi thì tạo file ghi đè cùng đường dẫn trong `layouts/`.
- Chỉ mở một bản repo để làm. Các chat cũ dùng `G:\GitHub\...`, nay là `C:\Github\...`.

## 3. Thêm hoặc sửa nội dung

### Chung

- Luôn tạo cặp `ten.md` và `ten.vi.md`. Cùng tên file thì hreflang và nút đổi ngôn ngữ mới nối đúng.
- Trang quan trọng nên có `description` riêng, khoảng 150 ký tự, đúng ngôn ngữ của trang.
- Không để `draft: true` hoặc `date` ở tương lai: trang sẽ không được build.
- Đổi tên file là đổi URL, link cũ sẽ hỏng hoặc còn bản cũ trên web (xem ARCHITECTURE mục 3).
- Không bịa lệnh cài, phiên bản, số liệu benchmark. Lấy từ repo hoặc trang chính thức, ghi nguồn; chưa thử thì nói rõ.
- `hugo new` tạo front matter kiểu TOML với `draft = true`. Bài mới nên nhân bản bài gần nhất thay vì dùng lệnh này.

### Bài hướng dẫn TTS

Mẫu mới nhất: `content/tuts/tts/vietvoice.md` và `vieneu.md` (kèm bản `.vi.md`).

- Front matter: `linkTitle`, `title`, `weight`, `cascade.type: docs`, `tags`, `params.tabs.sync: true`.
- Thứ tự mục: Giới thiệu → Yêu cầu hệ thống → Video hướng dẫn → Bước 1 Miniconda → Bước 2 Môi trường Conda → Bước 3 Chạy suy luận.
- `weight` xếp theo ABC: AuK là 3, ZipVoice là 21, Miniconda là 22. Chèn bài ở giữa thì tăng 1 cho mọi bài đứng sau, cả hai ngôn ngữ.
- Bài mới cũng nên thêm vào bảng so sánh ở `tts-open-weights.md` và `.vi.md` nếu chưa có. Hỏi trước khi thêm.
- Phần Miniconda, bảng PyTorch lặp lại ở mọi bài. Đổi một bài thì hỏi có đổi đồng loạt không.
- Chưa có video thì để `<!-- Coming soon! -->` hoặc `<!-- Sắp ra mắt! -->`; có thì thêm `{{< youtube ID >}}`.

### Thẻ "Our Services" ở trang chủ

- Sửa cả `content/_index.md` và `_index.vi.md`. Sao chép thẻ gần nhất, giữ nguyên `class`, `imageClass`, `style`.
- Ảnh WebP trong `static/images/`, dưới 100 KB.

## 4. Bẫy đã gặp

| Hiện tượng | Nguyên nhân | Cách tránh |
|---|---|---|
| Code YAML trong tab mất thụt lề | `{{< tab >}}` bị thụt lề, theme xóa đúng số khoảng trắng đó ở mọi dòng bên trong | Tab chứa code có thụt lề thì đặt `{{< tab >}}` và `{{< /tab >}}` sát lề trái |
| Class không có tác dụng, trang chủ vỡ | Hextra mới đổi tiền tố `hx-` thành `hx:` | Dùng `hx:mt-6`, `hx:dark:...`. Chỉ class có sẵn trong CSS đã biên dịch của theme mới chạy; ví dụ `hx:top-[20%]` không có, `hx:top-[40%]` có |
| Thẻ HTML trong shortcode hiện thành trích dẫn | Dấu `>` đứng riêng một dòng bị Markdown hiểu là trích dẫn | Viết thẻ mở trên một dòng |
| Trang noindex vẫn nằm trong sitemap | `noindex: true` không loại trang khỏi sitemap | Dùng thêm `sitemap: {disable: true}` |
| Nâng theme làm mất hoặc hỏng SEO | `head.html`, `page-description.html`, `hero-section.html` là bản ghi đè | Đối chiếu 3 file này với theme mới |
| GA "không cookie" vẫn đặt cookie | `client_storage: 'none'` không có tác dụng khi đã thử; `analytics_storage: 'denied'` thì báo cáo gần như trống | Đã chốt dùng GA4 có cookie |
| CI của Rubik đỏ ở `format:check` | Sửa file mà chưa chạy Prettier | Chạy `npm run format:check` trước khi giao |

## 5. Kiểm tra trước khi giao

- Build không lỗi; số trang tăng đúng với số trang đã thêm.
- Mở trang mới ở cả hai ngôn ngữ, sáng / tối, điện thoại; nút đổi ngôn ngữ trỏ đúng cặp.
- Sitemap theo [SITEMAP.md](SITEMAP.md) mục 6.
- `git status` chỉ có đúng file dự định.

## 6. Khi Claude làm việc với thư mục trên máy

- Thư mục nối qua ứng dụng Claude trên máy, gắn tại `$HOME/mnt/<tên thư mục>`.
- Mặc định không xóa được file ở đó, nên lệnh git có ghi (commit, pull, stash) dễ để lại file `.lock`. Để người dùng tự chạy git.
- Build ở bản sao trong thư mục tạm, không build thẳng trong repo.
