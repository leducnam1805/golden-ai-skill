# SPEC v2: Làm nhà sáng tạo nội dung

- **Yêu cầu:** YC-001
- **Trạng thái:** đang dùng, chốt theo ủy quyền
- **Duyệt:** ngày 2026-12-26 người dùng nhắn "ban tự trả lời và làm giúp mình nhé". Claude trả lời Q-001 đến Q-004 và chốt spec này theo lời đó. Người dùng chưa duyệt riêng từng mục, và vẫn là người nghiệm thu cuối.

Nguồn của mỗi mục: `[YC]` yêu cầu gốc, `[Q-001]` câu hỏi, `[GD-01]` giả định, `[NC-1]` mục trong [nghiên cứu](../ket-qua/00-nghien-cuu.md), `[TL-09]` [tài liệu 09 của đề án](https://github.com/leducnam1805/golden-ai-education/blob/main/09_GO_TO_MARKET.md).

## 1. Mục tiêu

Mở một kênh nội dung và giữ được nhịp đăng trong 4 tuần, để phụ huynh có con 7 đến 11 tuổi biết tới và nhắn hỏi GOLDEN FUTURE KIDS. `[YC]` `[GD-01]` `[GD-02]`

Dấu hiệu thành công là **có phụ huynh nhắn hỏi**, không phải lượt xem. `[TL-09]` Chưa có số liệu nền nên chưa đặt mức cần đạt.

## 2. Phạm vi

**Làm:** định hướng kênh, chọn nền tảng, lịch 4 tuần, 4 kịch bản, 4 video dựng sẵn chưa có tiếng, 4 bài viết kèm ảnh, 2 file Scratch mẫu, hướng dẫn quay và đăng, bảng theo dõi số liệu.

**Không làm trong lần này:** quay cảnh thật, thu giọng, lập trang, đăng bài, chạy quảng cáo trả tiền, thiết kế logo. Thu giọng, lập trang và đăng bài là phần của người dùng.

## 3. Yêu cầu chi tiết

| Mã | Yêu cầu | Nguồn |
|---|---|---|
| S-01 | Định hướng kênh trong một trang: người xem, lời hứa, trụ cột, giọng, điều không làm | [YC] [GD-01] [GD-02] |
| S-02 | Chọn một nền tảng chính, có so sánh | [GD-02] [NC-1] [NC-2] |
| S-03 | Lịch 4 tuần, mỗi tuần 1 video và 1 bài viết | [GD-03] |
| S-04 | 4 kịch bản video dọc, lời thoại tối đa 170 tiếng, có cảnh quay, chữ trên màn hình và lời đăng | [GD-03] [GD-05] |
| S-05 | 4 bài viết hoàn chỉnh; chỗ nào cần thông tin thật thì để trong ngoặc vuông | [GD-01] |
| S-06 | Không cần lộ mặt: video là hình vẽ chuyển động, thêm giọng nói nếu muốn | [Q-004] |
| S-07 | Không có hình, tên, giọng của trẻ | [NC-3] |
| S-08 | Hình vẽ không mô phỏng người thật hay sự kiện thật; không dùng giọng AI giả giọng người | [NC-4] |
| S-09 | Không hứa kết quả học tập, không bịa lời khen hay số học viên | [TL-09] |
| S-10 | Hướng dẫn quay, dựng, đăng cho người mới, trong một trang | [GD-03] |
| S-11 | Bài mời học chỉ đăng khi đã xác nhận giấy phép và lịch lớp | [NC-5] |
| S-12 | Bảng theo dõi số liệu, để trống chờ số thật | [YC] |
| S-13 | 4 video dọc 1080 x 1920, dưới 1 phút, lời thoại hiện đủ trên hình nên xem được khi tắt tiếng | [Q-003] [Q-004] |
| S-14 | Mỗi bài viết có một ảnh, không có hình người thật | [NC-3] |
| S-15 | File Scratch mẫu cho V1 và V4, để phụ huynh hoặc người dùng mở thử | [GD-01] |

## 4. Tiêu chuẩn nghiệm thu

| Mục spec | Tiêu chuẩn | Cách kiểm tra |
|---|---|---|
| S-01 | Đủ 5 phần | Đọc |
| S-02 | Có bảng so sánh, một đề xuất, điều kiện đổi lựa chọn | Đọc |
| S-03 | Đủ 8 nội dung, mỗi nội dung dẫn tới một kịch bản hoặc bài viết có thật | Đếm, mở liên kết |
| S-04 | Mỗi kịch bản tối đa 170 tiếng lời thoại, đủ 4 phần | Đếm tiếng |
| S-04 | Lời giải thích về Scratch đúng khi làm thật | Dựng thử trong Scratch |
| S-05 | 4 bài, không có thông tin tự bịa | Đọc |
| S-06, S-07, S-08, S-09 | Không vi phạm ở bất kỳ nội dung nào | Soát từng nội dung |
| S-10 | Người chưa từng quay làm theo được | Người dùng thử với video 1 |
| S-11 | Bài mời học có cảnh báo và chỗ trống rõ ràng | Đọc |
| S-12 | Có chỗ ghi số liệu cho cả 8 nội dung | Đếm |
| S-13 | Đúng khung hình, dưới 60 giây, lời trên hình khớp kịch bản | Đo file, so chữ, xem từng cảnh |
| S-14 | 4 ảnh, chữ đọc được, khớp bài | Xem |
| S-15 | Hai file mở được; một file mèo chạy, một file mèo đứng yên | Chạy bằng máy ảo Scratch |

## 5. Giới hạn

- **Thời gian:** dưới 5 giờ mỗi tuần. `[GD-03]`
- **Tiền:** ưu tiên công cụ miễn phí, không chạy quảng cáo. `[GD-06]`
- **Quy định:** bảo vệ dữ liệu cá nhân của trẻ, gắn nhãn nội dung AI, giấy phép trước khi tuyển sinh. `[NC-3]` `[NC-4]` `[NC-5]` Đây là phần tra cứu, chưa có luật sư xác nhận.

## 6. Cách làm và lịch

| Phần | Kết quả | Ai làm | Thời hạn | Phụ thuộc |
|---|---|---|---|---|
| 1 | Nghiên cứu, định hướng, nền tảng | Claude | Xong bản nháp 2026-12-26 | |
| 2 | Lịch, 4 kịch bản, 4 bài viết | Claude | Xong bản nháp 2026-12-26 | Phần 1 |
| 3 | Dựng video, ảnh, file Scratch | Claude | Xong 2026-12-26 | Phần 2 |
| 4 | Xem lại, thu giọng nếu muốn, lập trang và đăng | Người dùng | Tuần 1 đến Tuần 4 | Phần 3 |
| 5 | Xem số liệu, chọn nội dung làm tiếp | Người dùng cùng Claude | Cuối Tuần 4 | Phần 4 |

"Tuần 1" là tuần người dùng bắt đầu, chưa gắn ngày.

**Khác với tài liệu 09:** tài liệu đó đề xuất 3 bài Facebook và 1 video TikTok mỗi tuần. Spec này giảm còn 2 nội dung để vừa GD-03. Nếu có nhiều thời gian hơn thì quay lại nhịp cũ.

## 7. Giả định

| Mã | Giả định | Nếu sai thì sao | Cách kiểm tra |
|---|---|---|---|
| GD-01 | Kênh để thu hút phụ huynh cho GOLDEN FUTURE KIDS (Claude chọn cho Q-001 theo ủy quyền) | Đổi mục tiêu, bài viết 3 và 4, cách đo. Nếu muốn agent AI làm nội dung thì phải viết lại toàn bộ | Người dùng trả lời Q-001 |
| GD-02 | Người xem chính là phụ huynh có con 7 đến 11 tuổi (Claude chọn cho Q-002 theo ủy quyền) | Đổi chủ đề, nền tảng, giọng | Người dùng trả lời Q-002 |
| GD-03 | Mỗi tuần có dưới 5 giờ (Claude chọn cho Q-003 theo ủy quyền) | Tăng số nội dung | Người dùng trả lời Q-003 |
| GD-04 | Người dùng chưa muốn lộ mặt, chỉ dùng giọng nói (Claude chọn cho Q-004 theo ủy quyền) | Thêm cảnh nói trước ống kính | Người dùng trả lời Q-004 |
| GD-05 | Nói khoảng 3 tiếng mỗi giây, nên 170 tiếng dài khoảng 57 giây | Rút hoặc thêm lời | Đọc thử, bấm giờ |
| GD-06 | Chưa có ngân sách quảng cáo | Thêm phương án trả tiền | Hỏi khi cần |

## 8. Câu hỏi còn mở

| Mã | Câu hỏi | Đang chặn phần nào |
|---|---|---|
| | Không còn câu nào. Q-005 đã được người dùng trả lời ngày 2026-12-27: đã có giấy phép | |

## 9. Lịch sử thay đổi

| Phiên bản | Ngày | Đổi gì | Vì sao | Phần phải làm lại |
|---|---|---|---|---|
| v1 | 2026-12-26 | Bản đầu, dựa trên giả định | Người dùng muốn xem ví dụ mẫu trước khi trả lời | |
| v2 | 2026-12-26 | Chốt Q-001 đến Q-004; thêm S-13 đến S-15; đổi S-06, S-08 từ quay thật sang hình vẽ chuyển động | Người dùng giao Claude tự trả lời và làm giúp | Lịch, kịch bản, bài viết, hướng dẫn |
