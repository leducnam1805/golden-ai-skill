# Quy trình làm việc với 9 skill

Bạn nhập một yêu cầu, skill **điều phối** (`dieu-phoi`) tiếp nhận, hỏi đáp, viết spec, rồi giao cho các skill hoặc agent thực thi. Mọi trao đổi được lưu trong folder `input`, mọi kết quả nằm trong `output`. Bạn cũng có thể gọi riêng từng skill.

## 1. Sơ đồ tổng

Cách làm giống mô hình công ty Nhật nhận việc và đội Việt Nam thực hiện:

| Mô hình | Trong bộ skill |
|---|---|
| Khách hàng | Bạn |
| Công ty Nhật: tiếp nhận, phân tích, viết spec | `dieu-phoi` |
| Đội Việt Nam: đọc spec, hỏi lại, thực hiện | Skill hoặc agent thực thi |

```text
BẠN                 ĐIỀU PHỐI                ĐỘI THỰC THI
 |                      |                         |
 |--- yêu cầu --------->| 1. Tiếp nhận, dò trùng  |
 |                      | 2. Phân tích            |
 |<-- câu hỏi (Q) ------| 3. Hỏi đáp              |
 |--- trả lời --------->|    Review câu trả lời   |
 |<-- cần làm rõ -------|                         |
 |                      | 4. Viết spec            |
 |<-- spec -------------| 5. BẠN DUYỆT SPEC       |
 |--- đồng ý ---------->|                         |
 |                      |--- spec đã duyệt ------>| 6. Đọc, hỏi lại
 |                      |<-- câu hỏi -------------|
 |                      |--- theo mục S-xx ------>| (spec đã có)
 |<-- hỏi tiếp ---------|                         | (spec chưa có)
 |--- trả lời --------->|--- trả lời ------------>|
 |                      |                         | 7. Làm từng phần,
 |                      |<-- kết quả -------------|    review từng phần
 |<-- bàn giao ---------| 8. BẠN NGHIỆM THU       |
 |--- nghiệm thu ------>|                         |
 |                      | 9. Cải thiện câu hỏi    |
 |<-- câu hỏi mới ------|    BẠN DUYỆT            |
```

Cùng quy trình ở dạng Mermaid, tự vẽ thành hình khi mở trên GitHub:

```mermaid
flowchart TD
    A["Yêu cầu của bạn"] --> T{"Trùng với yêu cầu cũ?"}
    T -- "bạn chọn làm tiếp hoặc gộp" --> OLD["Mở lại yêu cầu cũ"]
    T -- "khác, hoặc bạn chọn tách" --> P1["1. Tiếp nhận<br/>lưu nguyên văn vào input"]
    P1 --> P2["2. Phân tích<br/>so với skill, agent sẵn có"]
    P2 --> P3["3. Hỏi đáp với bạn<br/>Q-001, Q-002..."]
    P3 -- "đã trả lời" --> RV{"Review câu trả lời"}
    RV -- "cần làm rõ" --> P3
    RV -- "đã chốt" --> P4["4. Viết spec"]
    P4 --> P5{"5. Bạn duyệt spec?"}
    P5 -- "sửa" --> P4
    P5 -- "đồng ý" --> P6["6. Đội thực thi đọc spec, hỏi lại"]
    P6 -- "spec chưa có câu trả lời" --> U["Điều phối hỏi bạn"]
    U -- "làm rõ" --> P6
    U -- "đổi nội dung đã chốt" --> P4
    P6 -- "đã rõ" --> P7["7. Làm từng phần"]
    P7 --> R{"Review theo spec"}
    R -- "chưa đạt, hoặc còn phần khác" --> P7
    R -- "đạt hết" --> P8{"8. Bạn nghiệm thu?"}
    P8 -- "chưa" --> P7
    P8 -- "xong" --> P9["9. Cải thiện câu hỏi<br/>cai-thien-cau-hoi"]
    P9 -- "câu hỏi bạn đã duyệt" --> P3
```

### Folder của mỗi yêu cầu

```text
yeu-cau/
├── ho-so-nguoi-dung.md       dùng chung mọi việc
├── ngan-hang-cau-hoi.md      câu hỏi đã duyệt, chờ duyệt, đã từ chối
├── bo-cau-hoi-theo-nganh.md  10 bộ câu hỏi soạn sẵn
├── danh-sach-yeu-cau.md      mọi yêu cầu, để phát hiện trùng
└── YC-001-ten-viec/
    ├── input/
    │   ├── yeu-cau-goc.md    nguyên văn, không sửa
    │   ├── tai-lieu/         file bạn gửi kèm
    │   ├── qa/               câu hỏi, có mã và trạng thái
    │   ├── tra-loi/          bạn trả lời tại đây, kèm review
    │   └── history/          diễn biến từng bước, để phân tích
    └── output/
        ├── spec/             SPEC_v1, SPEC_v2...
        ├── ket-qua/          sản phẩm từng phần
        └── review/           kiểm tra và nghiệm thu
```

Folder mẫu để trống nằm ở [skills/dieu-phoi/mau](skills/dieu-phoi/mau). Hồ sơ thật nằm ở [yeu-cau](yeu-cau). Repository này công khai, nên đọc lại và lược bỏ thông tin riêng trước mỗi lần đưa lên.

### Trạng thái của câu trả lời

| Trạng thái | Ai đổi | Nghĩa là |
|---|---|---|
| chờ | Điều phối | Chưa có trả lời |
| đã trả lời | Người trả lời | Chờ review |
| cần làm rõ | Người review | Phải hỏi lại |
| đã chốt | Người review | Vào được spec |

Người trả lời không tự chốt câu của mình. Người review ghi nhận xét, không sửa lời gốc. Mặc định Claude review, bạn có thể chỉ định người khác.

### Phân biệt ý tưởng trùng

So theo ý, không so theo chữ, với bốn điểm: mục tiêu, đối tượng, kết quả cần có, phạm vi.

| Loại | Dấu hiệu | Ví dụ so với "xây kênh TikTok cho phụ huynh, để tuyển sinh" |
|---|---|---|
| Trùng | Giống cả bốn điểm | "Làm video TikTok kéo phụ huynh về lớp" |
| Gần giống | Giống mục tiêu hoặc kết quả, khác ít nhất một điểm | "Tuyển sinh qua hội thảo ở trường": cùng mục tiêu, khác kết quả |
| Khác | Khác cả mục tiêu và kết quả | "Soạn giáo án AI lớp 3" |

Trùng hoặc gần giống thì bạn quyết định làm tiếp cái cũ, gộp hay tách. Claude không tự gộp.

### Hai quy tắc giữ quy trình chặt

- **Thay đổi sau khi chốt** thì tạo phiên bản spec mới, ghi đổi gì và vì sao, rồi bạn duyệt lại. Không sửa đè bản cũ.
- **Câu hỏi chỉ chặn phần việc liên quan.** Các phần khác vẫn chạy tiếp.

## 2. Chín skill

| Skill | Gọi khi | Nhận vào | Trả ra |
|---|---|---|---|
| `dieu-phoi` | Có yêu cầu lớn, muốn được dẫn đi từ đầu | Một câu, ví dụ "làm nhà sáng tạo nội dung" | Hỏi đáp, spec để duyệt, kết quả để nghiệm thu |
| `cai-thien-cau-hoi` | Sau khi bàn giao một yêu cầu | Hỏi đáp và history đã lưu | Tối đa 3 đề xuất sửa câu hỏi, chờ bạn duyệt |
| `nghi-truoc` | Có việc mới, chưa làm | Ý tưởng | Một trang định hướng, tiêu chuẩn thành công |
| `bo-tri` | Mục tiêu đã rõ | Trang định hướng | Phương án, lịch trình, nguồn lực |
| `nhin-lai` | Xong việc hoặc giai đoạn | Mục tiêu và kết quả thật | Chênh lệch, nguyên nhân, việc tiếp tục / dừng / bắt đầu |
| `review-tung-phan` | Vừa xong một phần | Phần vừa làm và yêu cầu | Đạt / Đạt sau khi sửa / Chưa đạt, lỗi cần sửa |
| `nghien-cuu` | Thiếu thông tin | Câu hỏi | Phát hiện có dẫn nguồn |
| `tong-hop` | Có nhiều tài liệu | Các tài liệu | Một bản thống nhất |
| `so-sanh` | Có từ hai lựa chọn | Các lựa chọn | Đề xuất và bảng so sánh |

## 3. Khi tự gọi từng skill

Không dùng `dieu-phoi` thì đi theo vòng **Nghĩ trước → Bố trí → Làm → Nhìn lại**:

1. **Nghĩ trước.** Thiếu dữ liệu thì gọi `nghien-cuu`. Xong thì review. **Bạn duyệt mục tiêu.**
2. **Bố trí.** Có nhiều cách làm thì gọi `so-sanh`. Xong thì review. **Bạn chốt phương án.**
3. **Làm từng phần,** từ ngoài vào trong. Mỗi phần xong đều qua `review-tung-phan`:
   - Đạt: sang phần sau.
   - Đạt sau khi sửa: sửa, kiểm tra lại chỗ sửa, rồi đi tiếp.
   - Chưa đạt: làm lại phần đó. Nếu lỗi nằm ở kế hoạch, quay về Bố trí. Nếu lỗi nằm ở mục tiêu, quay về Nghĩ trước.
4. **Nhìn lại** khi hết giai đoạn. Kết quả là đầu vào cho lần Nghĩ trước tiếp theo.

**Review khác Nhìn lại:** review hỏi "phần này đủ tốt để đi tiếp chưa?". Nhìn lại hỏi "lần sau nên làm khác thế nào?".

## 4. Chọn nhanh

- "Tôi muốn làm..., dẫn tôi từ đầu" → `dieu-phoi`
- "Làm tiếp YC-001" → `dieu-phoi`
- "Câu hỏi lần trước chưa sát, sửa giúp tôi" → `cai-thien-cau-hoi`
- "Tôi có ý tưởng này..." → `nghi-truoc`
- "Lập kế hoạch cho việc này" → `bo-tri`
- "Kiểm tra phần này giúp tôi" → `review-tung-phan`
- "Tìm hiểu về..." → `nghien-cuu`
- "Gom các tài liệu này lại" → `tong-hop`
- "Nên chọn A hay B?" → `so-sanh`
- "Xong rồi, rút kinh nghiệm" → `nhin-lai`

Việc nhỏ không cần đi hết vòng: gọi đúng một skill là đủ.

## 5. Ví dụ

### Nhập "làm nhà sáng tạo nội dung" với `dieu-phoi`

1. **Tiếp nhận:** lưu nguyên văn câu này vào `YC-001`.
2. **Phân tích:** Claude lo được tìm hiểu, kế hoạch, kịch bản. Quay và đăng là phần của bạn.
3. **Hỏi đáp:** mục đích, chủ đề và người xem, thời gian mỗi tuần.
4. **Viết spec:** tìm hiểu người xem, so sánh nền tảng, gom thành spec có tiêu chuẩn nghiệm thu.
5. **Duyệt spec:** *dừng để bạn duyệt.*
6. **Hỏi lại:** người viết kịch bản hỏi "video dài bao lâu?". Spec chưa có thì Claude hỏi bạn.
7. **Thực hiện:** viết từng nhóm kịch bản, review theo spec.
8. **Bàn giao:** *dừng để bạn nghiệm thu.*
9. **Cải thiện:** độ dài video đáng lẽ nên hỏi từ đầu, nên Claude đề xuất thêm câu này cho lần sau. *Bạn duyệt.*

### Mở một buổi học trải nghiệm, gọi riêng từng skill

1. `nghi-truoc`: vì sao mở, thế nào là buổi học thành công.
2. `nghien-cuu`, rồi `tong-hop`: phụ huynh cần gì, nơi khác đang làm ra sao.
3. `so-sanh`: các hình thức tổ chức.
4. `bo-tri`: lịch, người phụ trách, thiết bị.
5. Làm từng phần (nội dung, thư mời, buổi học), mỗi phần qua `review-tung-phan`.
6. `nhin-lai`: so kết quả với tiêu chuẩn ở bước 1.

## 6. Quy tắc chung

- Tách riêng: đã xác minh, nhận định chuyên gia, giả định cần kiểm chứng.
- Con số ước tính phải ghi giả định. Dự báo không được viết như số liệu thật.
- Quyết định quan trọng do bạn chốt, skill chỉ đề xuất.
- Muốn các bước tự nối nhau thì gọi `dieu-phoi`. Gọi riêng một skill thì chỉ skill đó chạy.
- `dieu-phoi` dừng chờ bạn khi: hỏi đáp, duyệt spec, đội thực thi hỏi điều spec chưa có, yêu cầu có thể trùng, nghiệm thu, và trước việc khó hoàn tác như tiêu tiền hoặc đăng công khai.
- Câu hỏi mới do `cai-thien-cau-hoi` đề xuất chỉ được dùng sau khi bạn duyệt.
