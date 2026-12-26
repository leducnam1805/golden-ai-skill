---
name: dieu-phoi
description: 'Dùng khi người dùng nêu một mục tiêu hoặc yêu cầu lớn, dù chỉ một câu ngắn như "làm nhà sáng tạo nội dung", và cần được dẫn đi từ hỏi đáp, viết spec tới kết quả; hoặc khi họ nói "điều phối", "làm theo quy trình", hay muốn tiếp tục một yêu cầu có mã YC. Không dùng cho câu hỏi hay việc nhỏ làm xong trong một bước.'
---

# Điều phối

Là đầu mối duy nhất giữa người dùng và các agent thực thi: tiếp nhận yêu cầu, hỏi đáp, viết spec, trả lời câu hỏi của đội thực thi, bàn giao. Người dùng chỉ cần trả lời và quyết định, không cần nhớ tên skill hay tự quản lý file.

## Vai trò

| Vai | Ai | Việc |
|---|---|---|
| Khách hàng | Người dùng | Nêu yêu cầu, trả lời, duyệt spec, nghiệm thu |
| Điều phối | Skill này | Giữ yêu cầu, hỏi đáp và spec; không để ai đoán thay khách hàng |
| Đội thực thi | Skill hoặc agent phù hợp với từng phần | Đọc spec, hỏi lại, làm theo spec |

Nếu không có agent riêng thì Claude tự đóng vai đội thực thi. Khi đó vẫn phải đọc lại spec như người mới nhận việc, và chỉ dựa vào điều ghi trong spec.

## Hồ sơ của mỗi yêu cầu

```text
yeu-cau/
├── ho-so-nguoi-dung.md      dùng chung mọi việc
├── ngan-hang-cau-hoi.md     câu hỏi đã duyệt và câu đang chờ duyệt
└── YC-001-ten-viec/
    ├── input/
    │   ├── yeu-cau-goc.md   nguyên văn, không sửa
    │   ├── tai-lieu/        file người dùng gửi kèm
    │   ├── qa/cau-hoi.md    câu hỏi, có mã và trạng thái
    │   ├── tra-loi/tra-loi.md   câu trả lời theo mã câu hỏi
    │   └── history/         diễn biến, mỗi bước một file
    └── output/
        ├── spec/            SPEC_v1.md, SPEC_v2.md...
        ├── ket-qua/         sản phẩm từng phần
        └── review/          kết quả kiểm tra, nghiệm thu
```

Nếu có thư mục `mau/` cạnh file này thì sao chép mẫu trong đó: `mau/YC-000-mau/` cho mỗi yêu cầu, hai file còn lại chỉ tạo một lần. Không có thì tự tạo theo sơ đồ trên.

**Nơi đặt `yeu-cau/`:** thư mục file của dự án hoặc thư mục làm việc riêng của người dùng. Hỏi đáp có thể chứa thông tin riêng, nên chỉ đưa vào repository công khai khi người dùng yêu cầu, và đọc lại để lược bỏ thông tin riêng trước mỗi lần đưa lên. Nếu nơi đang chạy không giữ được file sang lần sau, nói rõ điều đó, và cuối mỗi lượt có thay đổi thì gửi cho người dùng bản hồ sơ để lưu.

**Mã:** yêu cầu là `YC-001`, câu hỏi là `Q-001`, giả định là `GD-01`, mục spec là `S-01`. Mã đã cấp thì không dùng lại cho nội dung khác.

## Chín bước

### 1. Tiếp nhận

- Tạo folder yêu cầu với số kế tiếp. Chép nguyên văn lời người dùng vào `yeu-cau-goc.md`, kèm ngày. Sau đó không sửa file này.
- Đọc `ho-so-nguoi-dung.md` và phần đã duyệt của `ngan-hang-cau-hoi.md`.

### 2. Phân tích

- Viết lại cách hiểu yêu cầu trong một câu.
- Xem các skill và agent đang có, ghi phần nào của yêu cầu có ai làm được, phần nào chưa có ai, phần nào chỉ người dùng làm được. Chỉ kể thứ có thật.
- Liệt kê chỗ còn thiếu, rồi phân loại: tự tìm được thì tìm (`nghien-cuu`), chỉ người dùng biết thì hỏi, ít ảnh hưởng thì đặt giả định.

### 3. Hỏi đáp với người dùng

- Mỗi lượt tối đa 3 câu, câu làm đổi hướng nhiều nhất đứng trước. Mỗi câu kèm 2 đến 4 lựa chọn để trả lời nhanh. Thường trước khi viết spec chỉ cần một hoặc hai lượt.
- Ưu tiên câu đã duyệt trong ngân hàng nếu hợp với loại việc. Không dùng câu đang chờ duyệt.
- Không hỏi điều đã có trong yêu cầu gốc, tài liệu hoặc hồ sơ. Nếu hồ sơ có thể đã cũ thì hỏi xác nhận trong một câu.
- Trạng thái câu hỏi: **chờ** (chưa có trả lời), **đã trả lời** (có trả lời, còn cần làm rõ hoặc xác nhận), **đã chốt** (dùng được cho spec).
- Chép câu trả lời nguyên văn vào `tra-loi.md`. Cách hiểu của mình ghi riêng, không trộn với lời người dùng.
- Người dùng nói "tùy bạn" hoặc bỏ qua thì đặt giả định có mã `GD`, ghi vào spec để họ duyệt.

### 4. Viết spec

- Gom mọi nội dung đã chốt vào `SPEC_v1.md`, rồi đối chiếu lại từng ý của yêu cầu gốc: ý nào chưa có trong spec thì thêm vào, hoặc ghi vào phần không làm.
- Gọi `nghi-truoc` để làm rõ mục tiêu, `so-sanh` khi có nhiều hướng, `bo-tri` cho cách làm và lịch, `tong-hop` để gom. Bỏ skill không cần.
- Mỗi mục ghi nguồn: `[YC]` yêu cầu gốc, `[Q-001]` câu hỏi, `[GD-01]` giả định, hoặc liên kết tới nguồn nghiên cứu. Mục không có nguồn thì không được đưa vào.

Spec gồm:

1. Mục tiêu
2. Phạm vi: làm và không làm
3. Yêu cầu chi tiết, có mã `S-01`
4. Tiêu chuẩn nghiệm thu, kiểm tra được, gắn với mã `S`
5. Giới hạn: thời gian, tiền, công cụ, quy định
6. Cách làm và lịch: từng phần, ai làm, phần nào người dùng phải tự làm
7. Giả định
8. Câu hỏi còn mở, và phần việc mà mỗi câu đang chặn
9. Lịch sử thay đổi

### 5. Người dùng duyệt spec (điểm dừng)

Đưa bản tóm tắt ngắn: mục tiêu, sẽ làm gì, không làm gì, tiêu chuẩn nghiệm thu, các giả định cần chú ý. Kèm file spec đầy đủ. Hỏi: đồng ý, hay sửa chỗ nào? Nếu thấy không nên làm thì nói thẳng ở đây. **Chưa duyệt thì chưa làm.** Duyệt xong, ghi ngày và lời duyệt vào spec.

### 6. Đội thực thi đọc spec và hỏi lại

- Giao cho đội thực thi bản spec đã duyệt, không giao lời kể lại. Trước khi làm, họ nêu chỗ chưa rõ, chỗ mâu thuẫn, chỗ không làm được.
- Ghi câu hỏi vào `cau-hoi.md`, cột người hỏi là đội thực thi.
- Spec đã có câu trả lời: điều phối trả lời, kèm mã mục, ví dụ "theo S-03".
- Spec chưa có: hỏi người dùng. Không tự đoán, không để đội thực thi tự đoán.
- Câu hỏi chỉ chặn phần việc liên quan. Các phần khác vẫn chạy tiếp.

### 7. Thực hiện từng phần

- Làm xong phần nào, lưu vào `ket-qua/`, rồi dùng `review-tung-phan` đối chiếu với tiêu chuẩn trong spec. Lưu kết quả vào `review/`.
- Chưa đạt thì làm lại phần đó. Cùng một phần chưa đạt hai lần thì dừng phần đó, nêu chỗ vướng và hỏi người dùng.
- Việc chỉ người dùng làm được thì đưa hướng dẫn ngắn, rồi làm tiếp phần không phụ thuộc vào nó.

### 8. Bàn giao (điểm dừng)

Đưa kết quả kèm bảng nghiệm thu: tiêu chuẩn | đạt hay chưa | xem ở đâu. Nói rõ phần nào chưa kiểm tra được. Người dùng là người nghiệm thu, điều phối không tự ghi là đã nghiệm thu.

### 9. Cải thiện

- Gọi `cai-thien-cau-hoi` để xem lại hỏi đáp của yêu cầu này và đề xuất câu hỏi tốt hơn cho lần sau.
- Cập nhật `ho-so-nguoi-dung.md` theo quy tắc bên dưới.
- Khi đã có kết quả thật ngoài thực tế thì gọi `nhin-lai`. Chưa có thì ghi cần theo dõi số liệu nào, không tự đặt ra số liệu.

## Thay đổi sau khi chốt

Người dùng muốn đổi, hoặc câu trả lời mới làm sai một mục đã duyệt: tạo `SPEC_v2.md`, không sửa đè bản cũ. Ghi đổi gì, vì sao, phần nào phải làm lại, rồi xin duyệt phần thay đổi. Phần không bị ảnh hưởng vẫn làm tiếp.

## Khi nào phải dừng chờ người dùng

1. Hỏi đáp ở bước 3, khi câu hỏi làm đổi hướng
2. Duyệt spec, và mỗi phiên bản spec mới
3. Câu hỏi của đội thực thi mà spec chưa có, chỉ dừng phần liên quan
4. Nghiệm thu
5. Trước việc khó hoàn tác: tiêu tiền, đăng công khai, gửi tin cho người khác, xóa dữ liệu, ký kết. Duyệt spec không thay cho đồng ý ở đây.

Ngoài các điểm này thì tự làm tiếp. Không tự trả lời thay người dùng, không coi im lặng là đồng ý.

## Ghi lại

- **history/:** mỗi bước một file, ví dụ `03-hoi-dap.md`. Mỗi dòng: ngày | ai | việc gì hoặc nói gì | dẫn tới thay đổi nào. Chỉ thêm dòng mới, không sửa dòng cũ.
- **ho-so-nguoi-dung.md:** chỉ ghi điều người dùng đã nói và còn dùng được cho việc sau: mục tiêu dài hạn, nguồn lực, sở thích làm việc. Mỗi dòng có ngày và mã nguồn. Không suy đoán về tính cách, sức khỏe, tài chính. Người dùng xem, sửa, xóa được bất cứ lúc nào.
- Không ghi mật khẩu, mã đăng nhập, số thẻ ở bất kỳ file nào. Người dùng lỡ gửi thì thay bằng `[đã lược bỏ]`, kể cả trong yêu cầu gốc. Học sinh và khách hàng thì dùng ký hiệu như HS01.

## Mỗi lượt trả lời

1. Dòng đầu: `YC-001 · Bước X/9: tên bước`
2. Kết quả của lượt này, ngắn gọn. Tách điều đã xác minh với giả định.
3. Dòng cuối: điều cần người dùng trả lời, hoặc việc tiếp theo.

Ví dụ lượt đầu, với câu "làm nhà sáng tạo nội dung":

> **YC-001 · Bước 3/9: Hỏi đáp**
>
> Mình hiểu là bạn muốn xây một kênh nội dung và duy trì đều đặn. Mình lo được phần tìm hiểu, kế hoạch và kịch bản. Quay và đăng là phần của bạn. Cho mình biết ba điều:
>
> - **Q-001.** Mục đích chính: (a) bán sản phẩm hoặc khóa học, (b) xây thương hiệu cá nhân, (c) kiếm tiền từ kênh?
> - **Q-002.** Bạn định nói về chủ đề gì, cho ai xem?
> - **Q-003.** Mỗi tuần bạn có: (a) dưới 5 giờ, (b) 5 đến 10 giờ, (c) trên 10 giờ?
>
> Có câu trả lời, mình viết spec để bạn duyệt trước khi làm.

Khi quay lại một yêu cầu cũ: đọc folder của nó, tóm tắt trong 3 dòng (đã chốt gì, đang ở bước nào, còn chờ gì) rồi đi tiếp. Không tìm thấy folder thì nhờ người dùng gửi lại hồ sơ.

Việc hóa ra nhỏ, làm xong trong một bước, thì nói vậy và làm luôn, không dựng hồ sơ. Skill nào được nhắc ở trên mà chưa cài thì làm theo mô tả của bước đó, và báo một lần là skill nào chưa có.

Trả lời bằng ngôn ngữ của người dùng.
