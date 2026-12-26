# Hướng dẫn cài đặt và sử dụng bộ 9 skill

Skill là một bộ chỉ dẫn mà Claude tự mở ra khi việc bạn nhờ khớp với mô tả của nó. Cài một lần, sau đó bạn chỉ cần nhắn như bình thường.

- [Trước khi cài](#1-trước-khi-cài)
- [Cài đặt](#2-cài-đặt)
- [Kiểm tra đã cài được chưa](#3-kiểm-tra-đã-cài-được-chưa)
- [Cách sử dụng](#4-cách-sử-dụng)
- [Khi gặp lỗi](#5-khi-gặp-lỗi)

## 1. Trước khi cài

Mở [Settings > Capabilities](https://claude.ai/settings/capabilities) và bật **Code execution and file creation**. Skill cần mục này để chạy.

## 2. Cài đặt

Chọn **một** trong các cách dưới đây. Cài hai cách cùng lúc sẽ làm mỗi skill hiện hai lần.

| Bạn đang dùng | Nên chọn |
|---|---|
| Điện thoại | Cách A |
| Máy tính, claude.ai hoặc ứng dụng Claude | Cách B |
| Claude Code | Cách C |

### Cách A. Bấm lưu trên thẻ skill (điện thoại)

Dùng khi Claude đã gửi thẻ đề xuất skill trong cuộc trò chuyện. Cần đủ 9 thẻ mới có đủ bộ; thiếu thẻ thì dùng Cách B.

1. Mở cuộc trò chuyện có các thẻ skill.
2. Bấm vào từng thẻ, đọc nội dung rồi lưu.
3. Nếu thẻ báo cần cập nhật, cập nhật ứng dụng Claude rồi mở lại.

Không có thẻ thì dùng Cách B trên máy tính. Skill cài vào tài khoản của bạn, nên cài trên máy tính xong vẫn dùng được trong ứng dụng trên điện thoại.

### Cách B. Cài cả 9 skill một lần từ repository này (máy tính)

1. Mở [Customize > Plugins](https://claude.ai/customize/plugins).
2. Bấm **Add**, chọn **Add marketplace**, rồi **Add from a repository**.
3. Nhập `leducnam1805/golden-ai-skill`.
4. Chọn plugin **Bộ 9 skill làm việc** và thêm vào.

Nếu không thêm được từ repository:

1. Tải [golden-ai-skill.zip](https://github.com/leducnam1805/golden-ai-skill/raw/main/tai-ve/golden-ai-skill.zip). Không giải nén.
2. Vào **Customize > Plugins > Add > Upload plugin** và chọn file vừa tải.

### Cách C. Claude Code

Gõ lần lượt trong Claude Code:

```text
/plugin marketplace add leducnam1805/golden-ai-skill
/plugin install golden-ai-skill@golden-ai
```

Nếu bạn đã cài theo Cách A hoặc B bằng cùng tài khoản, Claude Code có thể tự đồng bộ skill về. Gõ `/skills` để xem trước khi cài thêm.

## 3. Kiểm tra đã cài được chưa

1. Mở [Customize > Skills](https://claude.ai/customize/skills), xem có đủ 9 skill và đang bật.
2. Mở một cuộc trò chuyện **mới** và nhắn: `Dùng skill dieu-phoi: làm nhà sáng tạo nội dung.`
3. Nếu Claude trả lời có mã `YC-001` và hỏi bạn vài câu có mã `Q-001` thì đã xong.

## 4. Cách sử dụng

### Cách nhanh nhất: nhập một câu

Nhắn mục tiêu của bạn, ví dụ:

- `Dùng skill dieu-phoi: làm nhà sáng tạo nội dung`
- `Dùng skill dieu-phoi: mở lớp AI cho học sinh tiểu học`

Claude tạo một hồ sơ có mã, ví dụ `YC-001`, rồi đi qua 9 bước. Bạn chỉ cần trả lời khi Claude dừng:

1. **Hỏi đáp:** mỗi lượt tối đa 3 câu, xem cách trả lời ngay bên dưới. Chưa biết thì chọn "tùy bạn", Claude sẽ đặt giả định và ghi rõ.
2. **Duyệt spec:** đọc kỹ phần không làm, tiêu chuẩn nghiệm thu và giả định. Nhắn "duyệt" hoặc chỗ cần sửa. Chưa duyệt thì Claude chưa làm.
3. **Câu hỏi phát sinh:** khi đang làm mà spec chưa có câu trả lời. Các phần khác vẫn chạy tiếp.
4. **Nghiệm thu:** so kết quả với tiêu chuẩn trong spec.
5. **Duyệt câu hỏi mới:** Claude đề xuất cách hỏi tốt hơn cho lần sau, bạn duyệt hoặc bỏ từng câu.

Claude cũng luôn hỏi trước khi tiêu tiền, đăng công khai hoặc gửi tin cho người khác.

Yêu cầu mới giống một yêu cầu cũ thì Claude chỉ ra điểm giống, điểm khác và hỏi bạn muốn làm tiếp cái cũ, gộp hay tách.

**Đổi ý sau khi duyệt:** cứ nhắn điều muốn đổi. Claude tạo phiên bản spec mới và xin bạn duyệt phần thay đổi.

**Tiếp tục vào hôm khác:** nhắn `Dùng skill dieu-phoi: làm tiếp YC-001`.

### Trả lời câu hỏi ở đâu

**Cách 1. Trong cuộc trò chuyện.** Nhắn `Q-001 a, Q-002 b`. Claude chép vào file và đổi trạng thái giúp bạn.

**Cách 2. Thẳng trong file `tra-loi.md`** của yêu cầu, ở folder `input/tra-loi/`. Với bản trên GitHub:

1. Mở file, bấm biểu tượng bút chì để sửa.
2. Đổi `[ ]` thành `[x]` ở lựa chọn của bạn, viết thêm ở dòng Trả lời nếu cần.
3. Đổi trạng thái từ `chờ` thành `đã trả lời`.
4. Bấm **Commit changes**, rồi nhắn Claude "đã trả lời YC-001".

Claude, hoặc người bạn chỉ định, sẽ review từng câu: `đã chốt` thì vào spec, `cần làm rõ` thì hỏi lại. Lời gốc của bạn không bị sửa.

### Hồ sơ được lưu ở đâu

- **Trong một dự án có thư mục file:** Claude lưu vào folder `yeu-cau/` của dự án, lần sau đọc lại được.
- **Trong cuộc trò chuyện thường:** file có thể không còn ở lần sau. Hãy tải hồ sơ Claude gửi và đính kèm lại khi làm tiếp.

Hồ sơ của các yêu cầu đang chạy cũng được đưa lên folder [yeu-cau](yeu-cau) của repository này. Repository này công khai, ai cũng đọc được, nên đừng ghi mật khẩu, số thẻ, tên thật hay điểm số của học sinh vào câu trả lời. Cấu trúc folder xem ở [QUY_TRINH.md](QUY_TRINH.md).

### Ba cách gọi

- **Nhắn bình thường.** Claude tự chọn skill khớp với việc bạn nhờ.
- **Nói tên skill.** Chắc chắn hơn, ví dụ: "Dùng skill so-sanh để...".
- **Gõ `/`** trong ô tin nhắn rồi chọn skill, nếu ứng dụng của bạn hiện danh sách. Trong Claude Code, bản cài theo Cách C có tên dạng `/golden-ai-skill:nghi-truoc`.

### Câu mẫu cho từng skill

Thay phần trong ngoặc vuông bằng việc của bạn.

| Skill | Nhắn cho Claude |
|---|---|
| `dieu-phoi` | Dùng skill dieu-phoi: [yêu cầu của bạn]. |
| `cai-thien-cau-hoi` | Dùng skill cai-thien-cau-hoi cho [YC-001]. |
| `nghi-truoc` | Dùng skill nghi-truoc: tôi muốn [việc], vì [lý do]. Có nên làm không? |
| `bo-tri` | Dùng skill bo-tri: mục tiêu là [mục tiêu], hạn [ngày], có [người, tiền, thiết bị]. |
| `review-tung-phan` | Dùng skill review-tung-phan cho [phần hoặc file]. Yêu cầu ban đầu là [yêu cầu]. |
| `nghien-cuu` | Dùng skill nghien-cuu: [câu hỏi]. Tôi cần để quyết định [quyết định]. |
| `tong-hop` | Dùng skill tong-hop cho các tài liệu này, viết cho [người đọc]. |
| `so-sanh` | Dùng skill so-sanh: [A] và [B], quan trọng nhất là [tiêu chí]. |
| `nhin-lai` | Dùng skill nhin-lai: mục tiêu là [mục tiêu], kết quả thật là [kết quả]. |

### Đi hết một việc lớn, tự gọi từng skill

Không dùng `dieu-phoi` thì bạn gọi theo thứ tự này:

1. `nghi-truoc`, rồi bạn duyệt mục tiêu.
2. `bo-tri`, rồi bạn chốt phương án.
3. Làm từng phần. Xong phần nào, gọi `review-tung-phan` cho phần đó.
4. `nhin-lai` khi kết thúc.

Thiếu thông tin thì chen `nghien-cuu`, nhiều tài liệu quá thì `tong-hop`, phân vân thì `so-sanh`. Sơ đồ đầy đủ ở [QUY_TRINH.md](QUY_TRINH.md).

Làm các bước trong cùng một cuộc trò chuyện để Claude dùng được kết quả của bước trước. Nếu mở cuộc trò chuyện mới, hãy dán kết quả cũ vào. Việc nhỏ chỉ cần gọi một skill.

### Để kết quả tốt hơn

- Cho Claude con số, thời hạn và giới hạn thật của bạn.
- Kiểm tra lại phần "giả định" trong câu trả lời trước khi quyết định.
- Không dán tên thật, điểm số hoặc thông tin sức khỏe của học sinh. Dùng ký hiệu như HS01.

## 5. Khi gặp lỗi

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy mục Skills, hoặc skill bị mờ | Bật **Code execution and file creation** như ở phần 1. Tài khoản tổ chức thì nhờ quản trị viên bật. |
| Claude không dùng skill | Kiểm tra skill đang bật, mở cuộc trò chuyện mới, rồi nói rõ tên skill. |
| Đã cài từ trước, chưa thấy skill mới | Cập nhật plugin trong **Customize > Plugins**, hoặc xóa rồi cài lại. |
| Mỗi skill hiện hai lần | Bạn đã cài hai cách. Tắt hoặc xóa một bản. |
| Tải file zip lên bị báo lỗi | Dùng đúng file zip chưa giải nén ở Cách B. |
| Không tìm thấy nút như hướng dẫn | Giao diện Claude có thể đã đổi. Xem tài liệu chính thức bên dưới. |

## Nguồn

Các bước cài ở Cách B, Cách C và phần 1 dựa trên tài liệu chính thức của Claude, kiểm tra ngày 25/12/2026. Tài liệu không mô tả riêng các bước cài trên iPhone.

- [Skills overview](https://claude.com/docs/skills/overview)
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Plugin feature support across platforms](https://claude.com/docs/plugins/platform-support)
- [Skills trong Claude Code](https://code.claude.com/docs/en/skills)
