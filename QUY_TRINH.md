# Quy trình làm việc với 8 skill

Bạn nhập một câu, skill **điều phối** (`dieu-phoi`) dẫn bạn đi qua quy trình và gọi 7 skill còn lại khi cần. Bạn cũng có thể gọi riêng từng skill.

Ba skill chính tạo thành một vòng: **Nghĩ trước → Bố trí → (làm) → Nhìn lại**. Ba skill hỗ trợ (nghiên cứu, tổng hợp, so sánh) được gọi khi thiếu thông tin hoặc cần chọn. Skill review là cổng kiểm tra sau mỗi phần.

## 1. Sơ đồ tổng

```text
        Ý TƯỞNG / VIỆC MỚI
                |
                v
     +---------------------+
     | 0. ĐIỀU PHỐI        |
     | hỏi vài câu, dẫn đi |
     | qua các bước dưới   |
     +---------------------+
                |
                v
     +---------------------+
     | 1. NGHĨ TRƯỚC       |<-----------+
     | vì sao, làm gì,     |            |
     | làm thế nào         |            |
     +---------------------+            |
                |                       |
             [review]                   |
        BẠN DUYỆT ĐỊNH HƯỚNG            |
                |                       |
                v                       |
     +---------------------+            |
     | 2. BỐ TRÍ           |            |
     | cách làm, lịch,     |            |
     | nguồn lực           |            |
     +---------------------+            |
                |                       |
             [review]                   |
         BẠN CHỐT KẾ HOẠCH              |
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
    A["Ý tưởng hoặc việc mới"] --> D["0. Điều phối<br/>dieu-phoi"]
    D --> N["1. Nghĩ trước<br/>nghi-truoc"]
    N --> R1{"Review<br/>đạt chưa?"}
    R1 -- "Chưa" --> N
    R1 -- "Đạt" --> U1(["Bạn duyệt định hướng"])
    U1 --> B["2. Bố trí<br/>bo-tri"]
    B --> R2{"Review<br/>đạt chưa?"}
    R2 -- "Chưa" --> B
    R2 -- "Đạt" --> U2(["Bạn chốt kế hoạch"])
    U2 --> L["Làm một phần"]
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

## 2. Tám skill

| Skill | Gọi khi | Nhận vào | Trả ra |
|---|---|---|---|
| `dieu-phoi` | Có mục tiêu lớn, muốn được dẫn đi từ đầu | Một câu, ví dụ "làm nhà sáng tạo nội dung" | Từng chặng của quy trình, dừng ở điểm cần bạn quyết định |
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

- "Tôi muốn làm..., dẫn tôi từ đầu" → `dieu-phoi`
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

1. **Làm rõ:** Claude hỏi tối đa 3 câu, về mục đích, chủ đề và người xem, thời gian mỗi tuần.
2. **Tìm hiểu:** người xem, kênh cùng chủ đề, cách kiếm tiền, có dẫn nguồn.
3. **Chọn hướng:** so sánh nền tảng, đề xuất một.
4. **Chốt định hướng:** một trang tổng hợp. *Dừng để bạn duyệt.*
5. **Lên kế hoạch:** lịch đăng, chủ đề, thiết bị. *Dừng để bạn chốt.*
6. **Làm từng phần:** Claude viết kịch bản và tự review. Bạn quay và đăng.
7. **Rút kinh nghiệm:** bạn đưa số liệu thật, Claude so với mục tiêu.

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
- `dieu-phoi` luôn dừng ở ba chỗ: duyệt định hướng, chốt kế hoạch, và trước việc khó hoàn tác như tiêu tiền hoặc đăng công khai.
