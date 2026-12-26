# Bộ câu hỏi theo ngành

10 ngành, mỗi ngành 6 câu chia hai lượt, cộng 4 câu chung. `dieu-phoi` chỉ dùng bộ có trạng thái `đã duyệt`.

**Muốn sửa câu nào:** nhắn mã câu, ví dụ "sửa BH-03 thành...". Câu sửa lại cần được duyệt trước khi dùng.

**Độ tin cậy:** các câu này do Claude soạn, chưa hỏi thử với khách thật trong từng ngành. Sau vài khách đầu tiên, `cai-thien-cau-hoi` sẽ xem câu nào cần sửa.

| Bộ | Ngành | Mã | Trạng thái |
|---|---|---|---|
| 0 | [Câu hỏi chung](#0-câu-hỏi-chung) | CH | đã duyệt 2026-12-26 |
| 1 | [Nhà sáng tạo nội dung](#1-nhà-sáng-tạo-nội-dung) | ND | đã duyệt 2026-12-26 |
| 2 | [Phát triển phần mềm](#2-phát-triển-phần-mềm) | PM | đã duyệt 2026-12-26 |
| 3 | [Hỗ trợ giáo viên giảng dạy](#3-hỗ-trợ-giáo-viên-giảng-dạy) | GV | đã duyệt 2026-12-26 |
| 4 | [Bán hàng](#4-bán-hàng) | BH | đã duyệt 2026-12-26 |
| 5 | [Nhà hàng, quán ăn, cà phê](#5-nhà-hàng-quán-ăn-cà-phê) | FB | đã duyệt 2026-12-26 |
| 6 | [Spa, tóc, nail, làm đẹp](#6-spa-tóc-nail-làm-đẹp) | LD | đã duyệt 2026-12-26 |
| 7 | [Du lịch, lưu trú](#7-du-lịch-lưu-trú) | DL | đã duyệt 2026-12-26 |
| 8 | [Trung tâm đào tạo, lớp học](#8-trung-tâm-đào-tạo-lớp-học) | DT | đã duyệt 2026-12-26 |
| 9 | [Xây dựng, nội thất](#9-xây-dựng-nội-thất) | XD | đã duyệt 2026-12-26 |
| 10 | [Tổ chức sự kiện](#10-tổ-chức-sự-kiện) | SK | đã duyệt 2026-12-26 |

**Cách dùng khi hỏi khách:**

- Mỗi lượt tối đa 3 câu. Lượt 1 xác định hướng, lượt 2 làm rõ cách làm.
- Bỏ câu mà khách đã nói sẵn. Không bắt buộc hỏi đủ 6 câu.
- Mỗi câu luôn có thêm hai lựa chọn "khác" và "tùy bạn".
- Khi đưa vào hồ sơ, câu được cấp mã `Q-001`, `Q-002`... và ghi kèm mã gốc, ví dụ `BH-03`.

## 0. Câu hỏi chung

Dành cho: mọi ngành, chỉ hỏi câu nào yêu cầu gốc chưa nói.

**CH-01. Dấu hiệu nào cho thấy việc này thành công?**

- a. có thêm khách hoặc doanh thu
- b. tiết kiệm thời gian
- c. bớt sai sót
- d. có sản phẩm dùng được ngay

*Ảnh hưởng tới: tiêu chuẩn nghiệm thu.*

**CH-02. Khi nào cần có bản dùng được đầu tiên?**

- a. trong 1 tuần
- b. 2 đến 4 tuần
- c. 1 đến 3 tháng
- d. chưa gấp

*Ảnh hưởng tới: lịch và phạm vi.*

**CH-03. Ngân sách cho việc này thế nào?**

- a. chưa có, ưu tiên miễn phí
- b. đã có mức cụ thể (ghi số tiền)
- c. cần xem phương án rồi mới quyết

*Ảnh hưởng tới: cách làm và công cụ.*

**CH-04. Ai duyệt kết quả cuối cùng?**

- a. tôi
- b. một người khác trong đơn vị
- c. nhiều người cùng duyệt

*Ảnh hưởng tới: người duyệt spec và nghiệm thu.*

## 1. Nhà sáng tạo nội dung

Dành cho: người đang có hoặc muốn mở kênh.

Ba câu lượt 1 cùng ý với Q-001, Q-002, Q-003 của YC-001, nên YC-001 không cần hỏi lại.

### Lượt 1

**ND-01. Mục đích chính của kênh?**

- a. bán sản phẩm, dịch vụ của mình
- b. xây thương hiệu cá nhân
- c. kiếm tiền từ chính kênh
- d. làm nội dung thuê cho khách

*Ảnh hưởng tới: hướng đi và cách đo thành công.*

**ND-02. Người xem chính là ai?**

- a. khách hàng của bạn
- b. người muốn học một kỹ năng
- c. người cùng nghề
- d. công chúng rộng

*Ảnh hưởng tới: chủ đề, nền tảng, giọng nội dung.*

**ND-03. Mỗi tuần dành được bao nhiêu thời gian?**

- a. dưới 5 giờ
- b. 5 đến 10 giờ
- c. trên 10 giờ

*Ảnh hưởng tới: số lượng bài và lịch đăng.*

### Lượt 2

**ND-04. Bạn muốn xuất hiện thế nào?**

- a. lên hình
- b. chỉ dùng giọng nói
- c. không lộ cả mặt lẫn giọng

*Ảnh hưởng tới: dạng nội dung và thiết bị.*

**ND-05. Kênh hiện giờ ra sao?**

- a. chưa có
- b. có nhưng ít đăng
- c. đang đăng đều

*Ảnh hưởng tới: bắt đầu từ đâu.*

**ND-06. Phần nào khó nhất với bạn?**

- a. nghĩ ý tưởng
- b. viết kịch bản
- c. quay và dựng
- d. duy trì đều đặn

*Ảnh hưởng tới: Claude hỗ trợ sâu ở khâu nào.*

## 2. Phát triển phần mềm

Dành cho: người cần làm phần mềm, website hoặc ứng dụng.

### Lượt 1

**PM-01. Bạn cần làm loại việc nào?**

- a. sản phẩm mới
- b. thêm tính năng cho hệ thống đang chạy
- c. sửa lỗi hoặc cải thiện
- d. thay hệ thống cũ

*Ảnh hưởng tới: cách tiếp cận và rủi ro.*

**PM-02. Ai dùng hằng ngày?**

- a. khách hàng bên ngoài
- b. nhân viên nội bộ
- c. cả hai

*Ảnh hưởng tới: giao diện, phân quyền.*

**PM-03. Nếu bản đầu chỉ làm tốt một việc, đó là việc nào?**

- a. quản lý dữ liệu, hồ sơ
- b. bán hàng, thanh toán
- c. theo dõi, báo cáo
- d. liên lạc với khách

*Ảnh hưởng tới: phạm vi bản đầu tiên.*

### Lượt 2

**PM-04. Người dùng mở phần mềm ở đâu nhiều nhất?**

- a. trình duyệt trên máy tính
- b. trình duyệt trên điện thoại
- c. ứng dụng cài trên điện thoại

*Ảnh hưởng tới: công nghệ và chi phí.*

**PM-05. Có phải kết nối với hệ thống đang dùng không?**

- a. không
- b. có (ghi tên hệ thống)
- c. chưa rõ

*Ảnh hưởng tới: khối lượng việc và phụ thuộc.*

**PM-06. Dữ liệu nhạy cảm nhất mà phần mềm sẽ giữ?**

- a. không có
- b. thông tin cá nhân
- c. thanh toán, tài chính
- d. dữ liệu trẻ em hoặc sức khỏe

*Ảnh hưởng tới: bảo mật và quy định phải theo.*

## 3. Hỗ trợ giáo viên giảng dạy

Dành cho: giáo viên, tổ chuyên môn.

Không yêu cầu giáo viên gửi tên thật, điểm số hoặc thông tin sức khỏe của học sinh.

### Lượt 1

**GV-01. Việc nào đang tốn thời gian nhất?**

- a. soạn bài
- b. ra đề, làm phiếu bài tập
- c. nhận xét, đánh giá học sinh
- d. trao đổi với phụ huynh

*Ảnh hưởng tới: phần làm trước.*

**GV-02. Bạn dạy cấp nào?**

- a. mầm non
- b. tiểu học
- c. trung học cơ sở
- d. trung học phổ thông

*Ảnh hưởng tới: độ khó và cách diễn đạt.*

**GV-03. Bài dạy phải bám theo đâu?**

- a. sách giáo khoa (ghi tên bộ sách)
- b. chương trình riêng của trường
- c. tự xây dựng

*Ảnh hưởng tới: nguồn nội dung phải đối chiếu.*

### Lượt 2

**GV-04. Trình độ trong lớp thế nào?**

- a. khá đều
- b. chênh lệch nhiều
- c. có em cần hỗ trợ riêng

*Ảnh hưởng tới: số mức bài tập cần soạn.*

**GV-05. Lớp học có thiết bị gì?**

- a. chỉ có bảng và giấy
- b. máy chiếu hoặc TV
- c. học sinh có máy để dùng

*Ảnh hưởng tới: loại hoạt động dùng được.*

**GV-06. Bạn cần nhận kết quả ở dạng nào?**

- a. file Word để sửa và in
- b. bài trình chiếu
- c. phiếu cho học sinh
- d. trò chơi, hoạt động

*Ảnh hưởng tới: định dạng bàn giao.*

## 4. Bán hàng

Dành cho: chủ cửa hàng, người bán trực tuyến, đội kinh doanh.

### Lượt 1

**BH-01. Bạn bán loại gì?**

- a. hàng có sẵn
- b. hàng đặt theo yêu cầu
- c. dịch vụ
- d. sản phẩm số

*Ảnh hưởng tới: quy trình bán và giao.*

**BH-02. Hiện bán được nhiều nhất ở đâu?**

- a. cửa hàng
- b. sàn thương mại điện tử
- c. mạng xã hội, tin nhắn
- d. chưa bắt đầu bán

*Ảnh hưởng tới: kênh ưu tiên.*

**BH-03. Đang mất khách nhiều nhất ở khâu nào?**

- a. ít người biết đến
- b. hỏi nhưng không mua
- c. mua một lần rồi thôi
- d. chưa biết

*Ảnh hưởng tới: vấn đề cần giải quyết trước.*

### Lượt 2

**BH-04. Người mua chính là ai?**

- a. cá nhân
- b. doanh nghiệp
- c. đại lý, người bán lại

*Ảnh hưởng tới: cách tiếp cận và chốt đơn.*

**BH-05. Khách thường chọn bạn vì điều gì?**

- a. giá
- b. chất lượng
- c. phục vụ, giao nhanh
- d. chưa rõ

*Ảnh hưởng tới: thông điệp bán hàng.*

**BH-06. Đang ghi đơn và khách hàng bằng gì?**

- a. sổ tay hoặc trí nhớ
- b. Excel, Google Sheets
- c. phần mềm (ghi tên)

*Ảnh hưởng tới: dữ liệu có sẵn để dùng.*

## 5. Nhà hàng, quán ăn, cà phê

Dành cho: chủ quán, quản lý.

### Lượt 1

**FB-01. Quán đang cần điều gì nhất?**

- a. chuẩn bị mở quán
- b. tăng khách
- c. giảm chi phí
- d. mở thêm điểm bán

*Ảnh hưởng tới: hướng đi chính.*

**FB-02. Quán phục vụ theo cách nào là chính?**

- a. tại chỗ
- b. mang đi, giao hàng
- c. cả hai ngang nhau
- d. đặt tiệc

*Ảnh hưởng tới: quy trình và cách quảng bá.*

**FB-03. Khách chính là ai?**

- a. người sống quanh quán
- b. nhân viên văn phòng
- c. gia đình
- d. khách du lịch

*Ảnh hưởng tới: thực đơn, giá, giờ bán.*

### Lượt 2

**FB-04. Buổi nào vắng mà bạn muốn có thêm khách?**

- a. sáng
- b. trưa
- c. chiều
- d. tối

*Ảnh hưởng tới: chương trình khuyến mãi.*

**FB-05. Thực đơn hiện giờ thế nào?**

- a. chưa có
- b. ổn định
- c. quá nhiều món
- d. cần món mới

*Ảnh hưởng tới: có làm lại thực đơn không.*

**FB-06. Bạn có biết giá vốn từng món không?**

- a. biết đủ
- b. biết một phần
- c. chưa tính

*Ảnh hưởng tới: có tính được giá bán và lãi không.*

## 6. Spa, tóc, nail, làm đẹp

Dành cho: chủ tiệm, quản lý.

### Lượt 1

**LD-01. Tiệm cần cải thiện điều gì trước?**

- a. có khách mới
- b. khách cũ quay lại
- c. bớt khách hủy hẹn
- d. xếp lịch và nhân viên

*Ảnh hưởng tới: hướng đi chính.*

**LD-02. Dịch vụ nào mang lại doanh thu chính?**

- a. tóc
- b. nail, mi
- c. chăm sóc da, thư giãn
- d. phun xăm, thẩm mỹ

*Ảnh hưởng tới: nội dung và quy định phải kiểm tra.*

**LD-03. Khách đặt lịch chủ yếu qua đâu?**

- a. gọi điện
- b. nhắn tin
- c. đến thẳng tiệm
- d. phần mềm đặt lịch

*Ảnh hưởng tới: điểm bắt đầu của quy trình.*

### Lượt 2

**LD-04. Tiệm có bao nhiêu người làm?**

- a. một mình
- b. 2 đến 5 người
- c. trên 5 người

*Ảnh hưởng tới: mức phức tạp của lịch.*

**LD-05. Khách trả tiền theo cách nào là chính?**

- a. từng lần
- b. gói, liệu trình
- c. thẻ thành viên

*Ảnh hưởng tới: cách chăm sóc và giữ khách.*

**LD-06. Tiệm có dùng ảnh của khách để quảng bá không?**

- a. có, khách đồng ý bằng văn bản
- b. có, mới hỏi miệng
- c. không dùng

*Ảnh hưởng tới: nội dung nào được phép đăng.*

## 7. Du lịch, lưu trú

Dành cho: chủ homestay, khách sạn nhỏ, đơn vị tour.

### Lượt 1

**DL-01. Bạn cung cấp dịch vụ nào là chính?**

- a. chỗ ở
- b. tour
- c. xe, vận chuyển
- d. vé, hoạt động trải nghiệm

*Ảnh hưởng tới: loại sản phẩm và quy định phải kiểm tra.*

**DL-02. Nhóm khách chính là ai?**

- a. khách Việt đi lẻ, gia đình
- b. khách Việt đi đoàn
- c. khách quốc tế đi lẻ
- d. khách quốc tế đi đoàn

*Ảnh hưởng tới: kênh bán và nội dung.*

**DL-03. Khách đặt nhiều nhất từ đâu?**

- a. nền tảng đặt phòng, đặt tour
- b. đặt trực tiếp với bạn
- c. đại lý
- d. khách vãng lai

*Ảnh hưởng tới: kênh ưu tiên và chi phí hoa hồng.*

### Lượt 2

**DL-04. Mùa vắng bạn đang làm gì?**

- a. giảm giá
- b. có sản phẩm riêng
- c. tạm nghỉ bớt
- d. chưa có cách

*Ảnh hưởng tới: kế hoạch theo mùa.*

**DL-05. Cần phục vụ khách bằng ngôn ngữ nào?**

- a. tiếng Việt
- b. tiếng Việt và tiếng Anh
- c. thêm tiếng khác (ghi rõ)

*Ảnh hưởng tới: nội dung và tin nhắn mẫu.*

**DL-06. Quy định hủy, đổi của bạn thế nào?**

- a. đã có văn bản
- b. có nhưng chưa rõ ràng
- c. chưa có

*Ảnh hưởng tới: có phải soạn quy định trước không.*

## 8. Trung tâm đào tạo, lớp học

Dành cho: chủ trung tâm, người mở lớp.

### Lượt 1

**DT-01. Trung tâm cần điều gì trước?**

- a. mở khóa mới
- b. tuyển thêm học viên
- c. giữ học viên học tiếp
- d. sắp xếp lớp và lịch

*Ảnh hưởng tới: hướng đi chính.*

**DT-02. Người học chính là ai?**

- a. trẻ mầm non, tiểu học
- b. học sinh trung học
- c. sinh viên, người đi làm
- d. nhân viên của doanh nghiệp

*Ảnh hưởng tới: nội dung và cách dạy.*

**DT-03. Ai quyết định đăng ký?**

- a. chính người học
- b. phụ huynh
- c. công ty

*Ảnh hưởng tới: lời mời và kênh tuyển sinh.*

### Lượt 2

**DT-04. Lớp học theo hình thức nào?**

- a. tại chỗ
- b. trực tuyến
- c. kết hợp

*Ảnh hưởng tới: thiết bị và lịch.*

**DT-05. Mỗi lớp nhận tối đa bao nhiêu người?**

- a. 1 đến 4
- b. 5 đến 10
- c. 11 đến 20
- d. trên 20

*Ảnh hưởng tới: số ca, doanh thu tối đa.*

**DT-06. Người học thấy tiến bộ qua điều gì?**

- a. bài kiểm tra
- b. sản phẩm tự làm
- c. chứng chỉ
- d. chưa có cách đo

*Ảnh hưởng tới: cam kết đầu ra và báo cáo.*

## 9. Xây dựng, nội thất

Dành cho: đơn vị thiết kế, thi công.

### Lượt 1

**XD-01. Bạn cần cải thiện khâu nào trước?**

- a. tìm khách
- b. tư vấn, báo giá
- c. quản lý tiến độ
- d. nghiệm thu, bảo hành

*Ảnh hưởng tới: hướng đi chính.*

**XD-02. Công trình chính thuộc loại nào?**

- a. nhà ở riêng
- b. căn hộ
- c. cửa hàng, văn phòng
- d. công trình công cộng

*Ảnh hưởng tới: hồ sơ và quy định phải kiểm tra.*

**XD-03. Bạn nhận phần việc nào?**

- a. chỉ thiết kế
- b. chỉ thi công
- c. trọn gói

*Ảnh hưởng tới: phạm vi và trách nhiệm.*

### Lượt 2

**XD-04. Chi phí phát sinh thường do đâu?**

- a. khách đổi ý
- b. bản vẽ, đo đạc sai
- c. vật liệu tăng giá hoặc thiếu
- d. thợ trễ hẹn

*Ảnh hưởng tới: điểm cần kiểm soát.*

**XD-05. Bạn báo giá theo cách nào?**

- a. theo mét vuông
- b. theo từng hạng mục
- c. một giá trọn gói
- d. tùy công trình

*Ảnh hưởng tới: mẫu báo giá.*

**XD-06. Khách theo dõi tiến độ bằng cách nào?**

- a. gọi, nhắn tin khi cần
- b. ảnh hằng ngày
- c. báo cáo hằng tuần
- d. chưa có cách cố định

*Ảnh hưởng tới: mẫu báo cáo tiến độ.*

## 10. Tổ chức sự kiện

Dành cho: đơn vị hoặc người đứng ra tổ chức.

### Lượt 1

**SK-01. Đây là loại sự kiện nào?**

- a. hội nghị, hội thảo
- b. khai trương, ra mắt sản phẩm
- c. tiệc cưới, tiệc gia đình
- d. trường học, cộng đồng

*Ảnh hưởng tới: kịch bản và nghi thức.*

**SK-02. Dự kiến bao nhiêu người dự?**

- a. dưới 50
- b. 50 đến 200
- c. trên 200

*Ảnh hưởng tới: địa điểm, nhân sự, an toàn.*

**SK-03. Sau sự kiện, điều gì quan trọng nhất?**

- a. có khách hàng mới
- b. hình ảnh thương hiệu
- c. người dự vui, gắn kết
- d. người dự hiểu nội dung

*Ảnh hưởng tới: phần được ưu tiên trong chương trình.*

### Lượt 2

**SK-04. Địa điểm thế nào rồi?**

- a. đã chốt
- b. đang chọn
- c. chưa có
- d. tổ chức trực tuyến

*Ảnh hưởng tới: việc phải làm đầu tiên.*

**SK-05. Bạn cần hỗ trợ phần nào?**

- a. toàn bộ
- b. nội dung, kịch bản
- c. mời khách, truyền thông
- d. hậu cần, nhân sự

*Ảnh hưởng tới: phạm vi.*

**SK-06. Sự kiện diễn ra ở đâu?**

- a. trong nhà
- b. ngoài trời, đã có phương án mưa
- c. ngoài trời, chưa có phương án mưa

*Ảnh hưởng tới: kế hoạch dự phòng.*
