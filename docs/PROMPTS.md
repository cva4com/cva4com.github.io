# Bộ prompt cho cva4.com

Chép prompt, thay phần trong `[ ]`, bỏ dòng không cần. Prompt ngắn vì quy tắc đã nằm trong [RULES.md](RULES.md).

**Chọn nhanh:** phiên mới P1 · thêm bài TTS P2 · bài viết khác P3 · tính năng mới P5 · sửa lỗi P8 · cuối phiên P11.

Gym, Rubik và Lotto có `docs/PROMPTS.md` riêng: làm việc trong các site đó thì dùng bộ của chúng.

## Bắt đầu

### P1. Mở phiên mới

```text
Đọc CLAUDE.md, docs/RULES.md và docs/TODO.md trong repo cva4com.github.io, rồi xem git status.
Cho tôi biết: việc nào chờ tôi chốt, việc nào đang dở, file nào chưa commit, và một việc nên làm tiếp.
Chưa sửa file nào.
```

## Thêm nội dung

### P2. Thêm bài hướng dẫn TTS

```text
Thêm bài hướng dẫn cài [tên TTS] vào content/tuts/tts, đủ bản Anh và Việt.
* GitHub: [link]
* Hugging Face: [link]
* Video YouTube: [ID / chưa có]
* Tôi đã chạy thử trên: [Windows + NVIDIA / chỉ CPU / chưa thử]
* Ghi chú khi cài: [lỗi đã gặp, phiên bản cần ghim]

Theo mục 3 của docs/RULES.md, lấy vietvoice.md và vietvoice.vi.md làm mẫu.
Lệnh và phiên bản lấy từ repo chính thức; chỗ nào chưa kiểm chứng thì liệt kê cho tôi.
Xếp weight theo ABC, thêm lastmod hôm nay.
Build thử, kiểm tra sitemap theo docs/SITEMAP.md, rồi đưa lệnh git add từng file.
```

### P3. Thêm bài blog, coding hoặc truyện

```text
Thêm bài [blog / coding / story] về: [chủ đề]
* Người đọc: [...]
* Ý chính: [...]
* Nguồn: [link]

Theo front matter của bài cùng thư mục, đủ Anh và Việt, có description riêng và ngày.
Không chép nguyên văn nguồn. Cho tôi duyệt bản tiếng Việt trước khi viết bản Anh.
Xong thì build thử và kiểm tra sitemap theo docs/SITEMAP.md.
```

### P4. Thêm thẻ vào "Our Services"

```text
Thêm thẻ vào Our Services ở trang chủ, cả bản Anh và Việt:
* Tiêu đề và mô tả: [Anh] / [Việt]
* Link: [địa chỉ]
* Ảnh: [file / chụp từ trang đích]
* Vị trí: [sau thẻ nào]

Giữ đúng kiểu thẻ có sẵn. Ảnh WebP dưới 100 KB.
Cho tôi xem ảnh chụp máy tính và điện thoại, sáng và tối.
```

## Thêm tính năng: P5 → P6 → P9

### P5. Lên kế hoạch tính năng mới

Nên dùng Opus.

```text
Đọc CLAUDE.md, docs/RULES.md và docs/ARCHITECTURE.md trước.
Lên kế hoạch cho tính năng mới: [tên]
* Site: [cva4.com / sleep]
* Mục đích: [ai dùng, giải quyết việc gì]
* Hoạt động thế nào: [...]
* Không làm: [...]
* Ảnh tham khảo: [nếu có]

Xem theme Hextra đã có sẵn chưa trước khi tự viết. Chỗ nào chưa rõ thì hỏi tôi từng câu.
Sau khi tôi xác nhận: tạo docs/specs/NNN-ten/ trong repo cva4com.github.io, đủ spec, plan, test, changelog,
và mockup sáng, tối, mobile nếu có đổi giao diện.
Dừng ở đó chờ tôi duyệt, chưa code.
```

### P6. Duyệt và bắt đầu code

```text
Duyệt plan và mockup của spec [NNN]. Triển khai theo thứ tự trong plan.
Giao diện phải khớp mockup; cần làm khác thì dừng và hỏi.
Xong mỗi việc thì cập nhật plan.md và changelog.md.
```

### P7. Đổi yêu cầu hoặc làm tiếp việc dở

```text
Đổi yêu cầu của spec [NNN]: hiện tại [...], muốn thành [...], giữ nguyên [...].
Sửa theo thứ tự spec → plan → test. Cho tôi xem phần bị ảnh hưởng trước khi code.
```

```text
Tiếp tục spec [NNN]. Đọc plan.md, changelog.md và git status để biết đang ở đâu.
Không làm lại việc đã xong.
```

## Sửa lỗi và kiểm tra

### P8. Báo lỗi

```text
Có lỗi ở trang [địa chỉ]:
* Các bước: [1, 2, 3]
* Kết quả: [thấy gì]
* Đúng ra phải: [mong đợi]
* Thiết bị, trình duyệt, ngôn ngữ, sáng / tối: [...]

Tìm nguyên nhân gốc trước, xem mục Bẫy đã gặp trong docs/RULES.md, chưa sửa.
Cho tôi biết file cần sửa và trang khác có bị cùng lỗi không. Tôi đồng ý rồi mới sửa.
```

### P9. Kiểm tra trước khi commit và test thủ công

```text
Kiểm tra theo mục 5 của docs/RULES.md. Đối chiếu với từng yêu cầu trong spec [NNN].
Đưa lệnh git add từng file và 2 commit message. Không tự commit.
```

```text
Bắt đầu test docs/plans/001-seo-sitemap-analytics.md
```

Chưa cài skill `test-checklist` thì thêm: `Hỏi tôi lần lượt từng mục chưa test, mỗi lượt một mục, chọn Pass / Fail / Bỏ qua / Bị chặn, rồi ghi kết quả và giờ vào bảng ngay. Gặp Fail thì ghi lại, chưa sửa.`

### P10. Kiểm tra sitemap và SEO cả 5 site

```text
Theo docs/SITEMAP.md, kiểm tra 5 sitemap trên web:
* URL nào 404, noindex hoặc sai canonical?
* Lotto và Sleep: có trang nào trong repo mà thiếu trong sitemap không?
* robots.txt có đủ 5 sitemap không?
Chỉ báo cáo, chưa sửa.
```

## Kết thúc

### P11. Cuối phiên, không để mất thông tin

```text
Cập nhật docs/TODO.md. Quyết định, bẫy hoặc cách làm mới trong phiên này mà chưa có trong docs
thì ghi vào đúng file (RULES, ARCHITECTURE, SITEMAP, SLEEP). Không sửa code.
Đưa lệnh git add từng file và 2 commit message.
```

## Prompt sẵn cho việc còn lại

### P12. Chốt các mục đang chờ

```text
Đọc mục "Cần bạn chốt" trong docs/TODO.md. Hỏi tôi lần lượt từng mục, có lựa chọn và nêu ngắn được / mất.
Ghi câu trả lời vào docs/TODO.md. Hỏi xong hết mới đề xuất thứ tự làm, chưa sửa code.
```

### P13. Trang /all/

```text
Source của https://cva4.com/all/ nằm ở [thư mục]. Khảo sát và lập plan thêm GA, title, mô tả, canonical, sitemap,
theo cách đã làm ở docs/plans/001-seo-sitemap-analytics.md và mục 5 của docs/SITEMAP.md. Chưa sửa.
```

### P14. Sửa site Sleep

Nối cả hai thư mục `cva4com.github.io` và `sleep`.

```text
Đọc CLAUDE.md và docs/SLEEP.md trong repo cva4com.github.io, rồi sửa repo sleep:
[thay đổi]
Giữ nguyên khóa localStorage và tham số link chia sẻ. Chữ mới phải đủ 8 ngôn ngữ.
Không thêm file .md vào repo sleep. Đổi lastmod trong sitemap.xml.
```

## Viết prompt tốt hơn

- Một prompt một việc. Nhiều ý thì đánh số.
- Nêu trang mẫu và điều không muốn.
- Commit xong đợt trước rồi mới giao việc mới.
- Lưu và đóng file trong trình soạn thảo trước khi để Claude sửa.
