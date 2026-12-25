# Quy trình làm việc với 7 skill

Ba skill chính tạo thành một vòng: **Nghĩ trước → Bố trí → (làm) → Nhìn lại**. Ba skill hỗ trợ (nghiên cứu, tổng hợp, so sánh) được gọi khi thiếu thông tin hoặc cần chọn. Skill review là cổng kiểm tra sau mỗi phần.

## 1. Sơ đồ tổng

```text
        Ý TƯỞNG / VIỆC MỚI
                |
                v
     +---------------------+
     | 1. NGHĨ TRƯỚC       |<-----------+
     | vì sao, làm gì,     |            |
     | làm thế nào         |            |
     +---------------------+            |
                |                       |
             [review]                   |
                |                       |
                v                       |
     +---------------------+            |
     | 2. BỐ TRÍ           |            |
     | cách làm, lịch,     |            |
     | nguồn lực           |            |
     +---------------------+            |
                |                       |
             [review]                   |
                |                       |
                v                       |
     +---------------------+            |
     | LÀM TỪNG PHẦN       |<--+        |
     +---------------------+   |        |
                |              | còn    |
             [review] ---------+ phần   |
                |                       |
                | xong các phần         |
                v                       |
     +---------------------+            |
     | 3. NHÌN LẠI         |            |
     | chênh lệch, vấn đề, |------------+
     | tổng kết            |  vòng sau
     +---------------------+

Gọi thêm ở bất kỳ bước nào:
  thiếu thông tin      -> nghien-cuu
  quá nhiều tài liệu   -> tong-hop
  phân vân lựa chọn    -> so-sanh
```

Cùng sơ đồ ở dạng Mermaid, tự vẽ thành hình khi mở trên GitHub:

```mermaid
flowchart TD
    A["Ý tưởng hoặc việc mới"] --> N["1. Nghĩ trước<br/>nghi-truoc"]
    N --> R1{"Review<br/>đạt chưa?"}
    R1 -- "Chưa" --> N
    R1 -- "Đạt" --> B["2. Bố trí<br/>bo-tri"]
    B --> R2{"Review<br/>đạt chưa?"}
    R2 -- "Chưa" --> B
    R2 -- "Đạt" --> L["Làm một phần"]
    L --> R3{"Review<br/>đạt chưa?"}
    R3 -- "Chưa" --> L
    R3 -- "Đạt, còn phần khác" --> L
    R3 -- "Đạt, xong các phần" --> K["3. Nhìn lại<br/>nhin-lai"]
    K -- "Bài học cho vòng sau" --> N

    subgraph H["Skill hỗ trợ"]
        C["Nghiên cứu<br/>nghien-cuu"] --> T["Tổng hợp<br/>tong-hop"]
        T --> S["So sánh<br/>so-sanh"]
    end
    H -.-> N
    H -.-> B
    H -.-> L
```

## 2. Bảy skill

| Skill | Gọi khi | Nhận vào | Trả ra |
|---|---|---|---|
| `nghi-truoc` | Có việc mới, chưa làm | Ý tưởng | Một trang định hướng, tiêu chuẩn thành công |
| `bo-tri` | Mục tiêu đã rõ | Trang định hướng | Phương án, lịch trình, nguồn lực |
| `nhin-lai` | Xong việc hoặc giai đoạn | Mục tiêu và kết quả thật | Chênh lệch, nguyên nhân, việc tiếp tục / dừng / bắt đầu |
| `review-tung-phan` | Vừa xong một phần | Phần vừa làm và yêu cầu | Đạt / Đạt sau khi sửa / Chưa đạt, lỗi cần sửa |
| `nghien-cuu` | Thiếu thông tin | Câu hỏi | Phát hiện có dẫn nguồn |
| `tong-hop` | Có nhiều tài liệu | Các tài liệu | Một bản thống nhất |
| `so-sanh` | Có từ hai lựa chọn | Các lựa chọn | Đề xuất và bảng so sánh |

## 3. Quy trình từng bước

1. **Nghĩ trước.** Thiếu dữ liệu thì gọi `nghien-cuu`. Xong thì review. **Bạn duyệt mục tiêu.**
2. **Bố trí.** Có nhiều cách làm thì gọi `so-sanh`. Xong thì review. **Bạn chốt phương án.**
3. **Làm từng phần,** từ ngoài vào trong. Mỗi phần xong đều qua `review-tung-phan`:
   - Đạt: sang phần sau.
   - Đạt sau khi sửa: sửa, kiểm tra lại chỗ sửa, rồi đi tiếp.
   - Chưa đạt: làm lại phần đó. Nếu lỗi nằm ở kế hoạch, quay về Bố trí. Nếu lỗi nằm ở mục tiêu, quay về Nghĩ trước.
4. **Nhìn lại** khi hết giai đoạn. Kết quả là đầu vào cho lần Nghĩ trước tiếp theo.

**Review khác Nhìn lại:** review hỏi "phần này đủ tốt để đi tiếp chưa?". Nhìn lại hỏi "lần sau nên làm khác thế nào?".

## 4. Chọn nhanh

- "Tôi có ý tưởng này..." → `nghi-truoc`
- "Lập kế hoạch cho việc này" → `bo-tri`
- "Kiểm tra phần này giúp tôi" → `review-tung-phan`
- "Tìm hiểu về..." → `nghien-cuu`
- "Gom các tài liệu này lại" → `tong-hop`
- "Nên chọn A hay B?" → `so-sanh`
- "Xong rồi, rút kinh nghiệm" → `nhin-lai`

Việc nhỏ không cần đi hết vòng: gọi đúng một skill là đủ.

## 5. Ví dụ: mở một buổi học trải nghiệm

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
- Skill không tự chạy nối tiếp nhau. Bạn gọi từng skill, hoặc nói "làm theo quy trình 7 skill" và gửi kèm file này.
