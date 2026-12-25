# golden-ai-skill

Agent phân tích ý tưởng và tự động hoá công việc startup

## Bộ 7 skill làm việc cho Claude

Cách làm việc 3 giai đoạn: **Nghĩ trước, Bố trí, Nhìn lại**, kèm bốn skill hỗ trợ. Toàn bộ là file Markdown, không có mã nguồn.

Xem sơ đồ và quy trình ở [QUY_TRINH.md](QUY_TRINH.md).

| Skill | Dùng khi |
|---|---|
| [nghi-truoc](skills/nghi-truoc/SKILL.md) | Có việc mới, cần rõ vì sao làm, làm gì, làm thế nào |
| [bo-tri](skills/bo-tri/SKILL.md) | Mục tiêu đã rõ, cần phương án, lịch trình, nguồn lực |
| [nhin-lai](skills/nhin-lai/SKILL.md) | Xong việc, cần so kết quả với mục tiêu và rút kinh nghiệm |
| [review-tung-phan](skills/review-tung-phan/SKILL.md) | Vừa xong một phần, cần kiểm tra trước khi đi tiếp |
| [nghien-cuu](skills/nghien-cuu/SKILL.md) | Thiếu thông tin, cần tìm có dẫn nguồn |
| [tong-hop](skills/tong-hop/SKILL.md) | Có nhiều tài liệu, cần một bản thống nhất |
| [so-sanh](skills/so-sanh/SKILL.md) | Có từ hai lựa chọn, cần chọn một |

### Cài đặt với Claude Code

Chép các thư mục trong `skills/` vào `~/.claude/skills/` để dùng cho mọi dự án, hoặc vào `.claude/skills/` của một dự án. Sau đó gọi bằng tên, ví dụ `/nghi-truoc`.
