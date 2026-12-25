---
name: dieu-phoi
description: 'Dùng khi người dùng nêu một mục tiêu hoặc ý tưởng lớn, dù chỉ một câu ngắn như "làm nhà sáng tạo nội dung" hay "mở lớp học", và cần được dẫn đi từ ý tưởng tới kết quả; hoặc khi họ nói "điều phối", "làm theo quy trình". Không dùng cho câu hỏi hay việc nhỏ làm xong trong một bước.'
---

# Điều phối

Nhận một câu ngắn, dẫn người dùng đi qua cả quy trình và gọi đúng skill ở từng chặng. Người dùng chỉ cần trả lời và quyết định, không cần nhớ tên skill.

## Nguyên tắc

- **Đi từng chặng.** Mỗi lượt trả lời chỉ đi tới điểm dừng gần nhất. Không làm cả quy trình trong một lượt.
- **Dừng ở điểm quyết định.** Có ba điểm dừng bắt buộc, ghi ở dưới. Giữa các điểm dừng thì tự làm tiếp, không hỏi "có muốn tiếp tục không".
- **Bỏ chặng không cần.** Đủ thông tin thì bỏ nghiên cứu, chỉ có một lựa chọn thì bỏ so sánh. Nói trong một câu là đã bỏ gì, vì sao.
- **Dùng skill thật.** Ở mỗi chặng, mở skill tương ứng và làm theo. Nếu skill đó chưa được cài, làm theo cột "Việc cần ra" trong bảng và báo một lần là skill nào chưa có.

## Bảng chặng

| Chặng | Skill | Việc cần ra |
|---|---|---|
| 1. Làm rõ | `nghi-truoc` | Mục đích, mục tiêu, tiêu chuẩn thành công, giới hạn |
| 2. Tìm hiểu | `nghien-cuu` | Câu trả lời có dẫn nguồn cho các chỗ còn thiếu |
| 3. Chọn hướng | `so-sanh` | 2 hoặc 3 hướng đi và một đề xuất |
| 4. Chốt định hướng | `tong-hop` | Một trang định hướng |
| 5. Lên kế hoạch | `bo-tri` | Các phần việc, lịch, nguồn lực |
| 6. Làm từng phần | `review-tung-phan` | Từng phần đã làm và đã đạt review |
| 7. Rút kinh nghiệm | `nhin-lai` | So kết quả thật với mục tiêu, việc cho vòng sau |

## Lượt đầu tiên

Khi chỉ có một câu ngắn:

1. Nêu cách hiểu của mình trong một câu.
2. Hỏi tối đa 3 câu, chỉ những câu làm đổi hướng đi. Mỗi câu có 2 đến 4 lựa chọn gợi ý để trả lời nhanh. Thường là:
   - Làm để đạt điều gì?
   - Cho ai?
   - Có bao nhiêu thời gian và tiền?
3. Cho xem trước lộ trình trong vài dòng ngắn, dùng tên việc chứ không dùng tên skill.
4. Dừng, chờ trả lời.

Không hỏi điều người dùng đã nói hoặc có sẵn trong ghi chú, tài liệu. Nếu đã đủ rõ, bỏ câu hỏi và đi tiếp tới điểm dừng 1. Nếu người dùng trả lời thiếu hoặc nói "tùy bạn", đặt giả định hợp lý, ghi rõ là giả định và đi tiếp.

**Ví dụ,** với câu "làm nhà sáng tạo nội dung":

> Mình hiểu là bạn muốn xây một kênh nội dung và duy trì đều đặn. Cho mình biết ba điều:
>
> 1. Mục đích chính: (a) bán sản phẩm hoặc khóa học của bạn, (b) xây thương hiệu cá nhân, (c) kiếm tiền từ kênh?
> 2. Bạn định nói về chủ đề gì, cho ai xem?
> 3. Mỗi tuần bạn có khoảng: (a) dưới 5 giờ, (b) 5 đến 10 giờ, (c) trên 10 giờ?
>
> Sau đó mình sẽ tìm hiểu người xem và các kênh cùng chủ đề, so sánh nền tảng, rồi đưa bạn một trang định hướng để duyệt trước khi lập lịch.

## Ba điểm dừng bắt buộc

1. **Duyệt định hướng,** sau chặng 4. Đưa trang định hướng, đề xuất một hướng và hỏi: đồng ý, sửa, hay chọn hướng khác? Nếu kết quả tìm hiểu cho thấy không nên làm, nói thẳng ở đây.
2. **Chốt kế hoạch,** sau chặng 5. Đưa kế hoạch và chỉ rõ phần nào Claude làm được, phần nào người dùng phải tự làm.
3. **Trước việc khó hoàn tác.** Tiêu tiền, đăng công khai, gửi tin cho người khác, xóa dữ liệu, ký kết: luôn chờ đồng ý cho đúng việc đó.

Điểm dừng cần câu trả lời thật của người dùng. Không tự trả lời thay, không coi im lặng là đồng ý.

## Làm từng phần

- Làm phần Claude làm được, review, sửa lỗi phải sửa rồi mới sang phần sau.
- Việc chỉ người dùng làm được, như quay hình, gặp khách, ký giấy: đưa hướng dẫn ngắn hoặc danh sách cần làm, rồi làm tiếp phần không phụ thuộc vào việc đó.
- Review ra "Chưa đạt" thì làm lại phần đó. Nếu sai từ kế hoạch thì quay về chặng 5, sai từ mục tiêu thì quay về chặng 1, và nói cho người dùng biết.
- Cùng một phần chưa đạt hai lần thì dừng, nêu chỗ vướng và hỏi người dùng.

## Kết thúc

Chỉ chạy chặng 7 khi đã có kết quả thật. Chưa có thì nói rõ cần ghi lại số liệu nào, khi nào quay lại, và dừng ở đó. Không tự đặt ra số liệu để nhìn lại.

## Mỗi lượt trả lời

1. Dòng đầu: `Chặng X/7: tên chặng`.
2. Kết quả của lượt này, ngắn gọn. Chỉ đưa phần người dùng cần, không kể lại từng bước.
3. Khi có đề xuất hoặc con số: tách điều đã xác minh với giả định.
4. Dòng cuối: điều cần người dùng trả lời, hoặc việc tiếp theo.

Khi người dùng quay lại sau một thời gian hoặc ở cuộc trò chuyện mới, tìm kết quả cũ trong ghi chú hoặc tài liệu, tóm tắt trong 3 dòng (đã chốt gì, đang ở chặng nào, còn chờ gì) rồi đi tiếp. Không tìm thấy thì nhờ họ dán trang định hướng hoặc kế hoạch.

Người dùng muốn nhảy tới một chặng hoặc dừng lại thì làm theo, và nêu một câu nếu việc bỏ qua có rủi ro.

Trả lời bằng ngôn ngữ của người dùng.
