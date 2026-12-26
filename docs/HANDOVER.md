# Bàn giao cva4.com sang tài khoản Claude khác

Ngày 26/12/2026 · commit lúc rà soát: `d300668f` · Model: Opus 5.6

Phạm vi: xóa Project **VVCA** trên Claude và làm tiếp ở tài khoản khác. GitHub, website và thư mục trên máy giữ nguyên. Đợt này chỉ thêm tài liệu, không sửa code, không quyết định thay các mục đang chờ chốt.

## 1. Đã xóa được chưa?

**Chưa. Xóa được sau khi làm xong 2 việc bắt buộc:**

- [ ] **Commit và push** các file ở mục 2. Trước lúc đó tài liệu chỉ có trên máy bạn.
- [ ] **Mở chat "Hugo server module error"** (26/10/2026) trong Project và đọc lướt. Công cụ của Claude không đọc được chat này. Cùng ngày đó repo có cập nhật theme và nâng Hugo lên 0.148.2, nên có thể chat nói về việc này. Có gì cần giữ thì chép vào `docs/RULES.md` mục 4.

Nên làm thêm trước khi xóa:

- [ ] Nếu còn bản ở `G:\GitHub\cva4com.github.io`: chạy `git status` ở đó, xem còn gì chưa push. Tôi chỉ xem được bản ở `C:\Github`.
- [ ] Thử prompt P1 trong [PROMPTS.md](PROMPTS.md) trên tài khoản mới, Claude trả lời đúng tình trạng dự án.

Theo tôi biết, xóa Project là mất luôn các chat và bộ nhớ của nó, gồm cả chat này, và không khôi phục được. Project này không có file nào được tải lên và tài khoản không có tác vụ hẹn giờ nào, nên không cần chuyển hai thứ đó.

## 2. Lệnh commit

```bash
cd /d C:\Github\cva4com.github.io
git add CLAUDE.md docs/HANDOVER.md docs/PROMPTS.md docs/RULES.md docs/ARCHITECTURE.md docs/SITEMAP.md docs/SLEEP.md docs/TODO.md
```

Chọn một trong hai:

```bash
git commit -m "docs: add handover docs, project rules and prompt library"
```

```bash
git commit -m "docs: thêm tài liệu bàn giao, quy tắc dự án và bộ prompt"
```

```bash
git push
```

- **Đừng dùng `git add .` hay `git add -u`.** Bài OpenCode tiếng Việt đang có 2 link chatgpt.com ở cuối, commit nhầm là lên web.
- **Actions có thể báo đỏ ở bước Deploy với "nothing to commit".** Lần push này không đổi nội dung web. Bỏ qua được; chỉ cần thấy file trên GitHub là xong.

## 3. Đã lưu những gì

| File | Nội dung |
|---|---|
| `CLAUDE.md` | Điểm vào: đọc gì, quy tắc quan trọng nhất |
| `docs/RULES.md` | Quy trình, cách thêm nội dung, bẫy đã gặp, cách kiểm tra |
| `docs/ARCHITECTURE.md` | 5 site và repo của chúng, bản đồ code, deploy, chạy thử |
| `docs/SITEMAP.md` | Cập nhật sitemap cho cả 5 site |
| `docs/SLEEP.md` | Tài liệu của site Sleep, trước đây chưa có |
| `docs/TODO.md` | Mục chờ chốt, đang dở, cần làm |
| `docs/PROMPTS.md` | 14 prompt mẫu |
| `docs/plans/001-seo-sitemap-analytics.md` | Có từ trước, giữ nguyên |

Không tạo PRD, Design, PROGRESS, TASKS: `TODO.md` thay TASKS; quyết định đã chốt ở mục 4; giao diện dùng theme Hextra, phần tự sửa đã ghi trong ARCHITECTURE và RULES.

Gym, Rubik và Lotto đã có tài liệu bàn giao riêng và đã commit, nên tôi không sửa gì trong 3 repo đó.

## 4. Quyết định đã chốt

| Ngày | Quyết định |
|---|---|
| 23/12/2026 | Cả 5 site ở giai đoạn đang phát triển |
| 23/12/2026 | Gym và Rubik dùng GA4 **có cookie**; lúc đầu chọn không cookie, đổi lại vì báo cáo gần như trống |
| 23/12/2026 | Giữ README làm trang gốc `/lotto/` |
| 23/12/2026 | Plan lưu ở `cva4com.github.io/docs/plans/`, miễn không ảnh hưởng web |

Mục chờ bạn chốt: xem [TODO.md](TODO.md). Prompt P12 sẽ hỏi lần lượt từng mục.

## 5. Tìm thấy khi rà soát

1. **Tài liệu nội bộ của Lotto đang công khai trên web.** GitHub Pages biến file `.md` của repo đó thành trang: https://cva4.com/lotto/docs/HANDOVER.html và https://cva4.com/lotto/CLAUDE.html đều mở được. Bạn quyết định để vậy hay chặn. Gym, Rubik và repo này không bị. Vì lý do này tài liệu của Sleep được đặt ở đây.
2. **Trang chỉ có `noindex: true` vẫn vào sitemap.** Đã build thử và ghi cách làm đúng vào SITEMAP.md.
3. **Bài hướng dẫn cũ thiếu ngày sửa trong sitemap.**
4. **Xóa trang trong repo không gỡ trang khỏi web**, do cách deploy.
5. **Lỗi thụt lề YAML ở bài VieNeu đã được sửa xong** trong bản hiện tại.

## 6. Lưu ý khi sang tài khoản mới

**Không đi theo repo**

| Thứ | Cần làm |
|---|---|
| Skill | Cài lại từ bản lưu của bạn, thứ tự ở mục 7 |
| Skill `todo` (`/todo`, `/hi`) | Đang trỏ tới tài liệu TODO của tài khoản cũ. Tạo tài liệu mới rồi sửa link và id trong skill |
| Tài liệu TODO chung | Thuộc tài khoản, chứa việc của nhiều dự án khác. Bỏ hẳn tài khoản cũ thì tải về trước |
| Bộ nhớ của Claude | Không cần chuyển cho dự án này, phần có ích đã nằm trong docs |
| File git bỏ qua | Chỉ có trên máy, xem ARCHITECTURE mục 2. Đổi máy thì phải chép tay |

**Bắt đầu**

1. Cài skill, đăng nhập ứng dụng Claude trên máy bằng tài khoản mới, tạo Project.
2. Nối thư mục `C:\Github\cva4com.github.io`. Làm Sleep thì nối thêm `C:\Github\sleep`. Mỗi site khác nên một phiên riêng.
3. Máy mới thì clone kèm theme: `git clone --recurse-submodules https://github.com/cva4com/cva4com.github.io.git`.
4. `git pull`, rồi gửi prompt P1.

**Không bị ảnh hưởng:** website, tên miền, GitHub Actions, Google Analytics, Search Console.

## 7. Skill: danh sách và thứ tự cài

1. `clarify-before-acting`: hỏi làm rõ trước khi làm
2. `model-routing-plan`: định dạng plan, thư mục `docs/specs/`, `docs/TODO.md`
3. `code-change-plan`: quy tắc sửa code an toàn
4. `test-checklist`: chạy checklist test thủ công
5. `issue-investigation`: hồ sơ bug
6. `archify-vi`: lệnh vẽ sơ đồ; Archify gốc phải cài riêng
7. `plan-explain-doc`: tài liệu minh họa, dùng Archify nếu có
8. `todo`: danh sách việc chung

Chưa cài skill vẫn làm được, vì quy trình cốt lõi nằm trong [RULES.md](RULES.md).

## 8. Thêm nội dung thì cập nhật sitemap thế nào?

- **cva4.com, Gym, Rubik:** tự tạo khi build, chỉ cần push. Ở cva4.com nên thêm `lastmod: YYYY-MM-DD` vào bài.
- **Lotto, Sleep:** tự thêm khối `<url>` hoặc đổi `<lastmod>` trong `sitemap.xml`.
- **Site mới:** thêm vào `robotsSitemaps` trong `hugo.yaml`, rồi gửi Search Console một lần.
- Không cần gửi lại sitemap mỗi lần thêm trang.

Chi tiết và cách kiểm tra: [SITEMAP.md](SITEMAP.md).

## 9. Nên làm tiếp

1. Chốt các mục đang chờ (P12), nhất là bài OpenCode và FireRed đang chưa commit.
2. Test 11 mục còn lại của plan 001 (P9), gồm cả việc gửi 5 sitemap.
3. Tìm source của `/all/` (P13).
