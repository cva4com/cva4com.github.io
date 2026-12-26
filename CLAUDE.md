# cva4.com

Website chính https://cva4.com: trang tĩnh Hugo + theme Hextra, song ngữ Anh / Việt (mẫu CV, blog, hướng dẫn AI và TTS). Repo này cũng là nơi giữ tài liệu chung cho cả 5 site dùng tên miền cva4.com.

## Đọc trước khi làm

| Cần biết | File |
|---|---|
| Quy tắc bắt buộc, bẫy đã gặp | [docs/RULES.md](docs/RULES.md) |
| Còn việc gì, đang chờ ai chốt | [docs/TODO.md](docs/TODO.md) |
| Code nằm ở đâu, 5 site liên hệ thế nào, deploy | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Thêm nội dung thì cập nhật sitemap ra sao (cả 5 site) | [docs/SITEMAP.md](docs/SITEMAP.md) |
| Site Sleep (repo `sleep` không có tài liệu riêng) | [docs/SLEEP.md](docs/SLEEP.md) |
| Prompt mẫu | [docs/PROMPTS.md](docs/PROMPTS.md) |
| Đổi tài khoản, máy | [docs/HANDOVER.md](docs/HANDOVER.md) |

Đọc `RULES.md` và `TODO.md` ở đầu mỗi phiên. File khác chỉ đọc khi việc đụng tới. Gym, Rubik, Lotto có `CLAUDE.md` riêng trong repo của chúng: làm site nào thì theo quy tắc của site đó.

## Quy tắc quan trọng nhất

- Trả lời và viết tài liệu bằng tiếng Việt. Nội dung web luôn có đủ bản Anh (`x.md`) và Việt (`x.vi.md`).
- Không commit, không push. Cuối việc đưa lệnh `git add` từng file và 2 commit message để người dùng chọn. Không dùng `git add -u`, `git add .`, `git add -A`.
- Push lên `main` là lên web ngay.
- Không tự quyết mục đang chờ chốt trong `docs/TODO.md`.
- Sửa ít nhất, không sửa file trong `themes/hextra` (submodule), giữ xuống dòng CRLF.
- Repo công khai: không ghi mật khẩu, khóa, thông tin cá nhân.
- `docs/` ở gốc repo là tài liệu nội bộ, không lên web. `content/docs/` thì có lên web. Đừng nhầm.

## Giai đoạn dự án

- Giai đoạn: Đang phát triển (cả 5 site)
- Cập nhật: 2026-12-26

## Quản lý công việc

- Dùng docs/TODO.md: Có
