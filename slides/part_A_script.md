# Kịch bản thuyết trình – Phần A (Kho dữ liệu, ETL, OLAP)

Thời lượng mục tiêu: **7 phút 10 giây (430 giây)**, tối đa 8 phút. Tốc độ nói khoảng 3,3 đến 3,8 từ mỗi giây.
Quy ước: **[CHUYỂN]** là lúc bấm sang slide kế. Câu trong ngoặc vuông nghiêng *[có thể bỏ]* là câu cắt được nếu bạn nói chậm hoặc bị thiếu giờ. Các con số in đậm là số phải đọc chính xác.

Xưng "em" với thầy. Đọc số theo cách tự nhiên: 112.650 đọc là "một trăm mười hai nghìn sáu trăm năm mươi".

---

## Slide 1 – Tiêu đề (15 giây, khoảng 55 từ)

Em chào thầy và các bạn. Em là [tên], phụ trách phần kho dữ liệu của nhóm, gồm phân tích yêu cầu, thiết kế kho, quy trình ETL và các phép phân tích OLAP. Phần dashboard và mô hình hỗ trợ ra quyết định sẽ do bạn Vỹ trình bày tiếp.

**[CHUYỂN]**

---

## Slide 2 – Bài toán và dữ liệu nguồn (45 giây, khoảng 165 từ)

Nhóm chọn bài toán thương mại điện tử, với bộ dữ liệu công khai của Olist ở Brazil. Dữ liệu có **99.441 đơn hàng thật** từ năm 2016 đến 2018, trong đó có **112.650 dòng hàng** bán ra.

Giả sử ban quản lý của sàn muốn trả lời năm câu hỏi. Doanh thu thay đổi thế nào theo thời gian? Danh mục nào mang lại nhiều doanh thu nhất? Doanh thu và mức hài lòng khác nhau ra sao giữa các bang? Khách thanh toán bằng hình thức nào? Và giao hàng trễ ảnh hưởng thế nào đến điểm đánh giá?

Dữ liệu gốc là **tám tệp CSV** có quan hệ với nhau, giống một cơ sở dữ liệu giao dịch. Cấu trúc đó rất khó tổng hợp theo nhiều chiều, nên cần một kho dữ liệu.

**[CHUYỂN]**

---

## Slide 3 – Kiến trúc: từ CSV đến phân tích (40 giây, khoảng 145 từ)

Hệ thống có bốn tầng. Tầng nguồn là tám tệp CSV. Tầng ETL dùng Python và pandas để làm sạch và biến đổi. Dữ liệu sau đó được nạp vào kho dữ liệu SQLite theo mô hình star schema. Trên cùng là tầng phân tích gồm OLAP, dashboard và hệ hỗ trợ quyết định.

Có ba lựa chọn nhóm muốn nói rõ. Thứ nhất, nhóm theo hướng Kimball, tức là xây trước một data mart cho chủ đề bán hàng, vì phạm vi rõ và cần có kết quả sớm. Thứ hai, các phép OLAP chạy bằng SQL trên bảng quan hệ, nên đây là ROLAP, không dựng khối dữ liệu tính trước. Thứ ba, toàn bộ kho dựng lại được bằng **một lệnh**, trong khoảng năm giây.

**[CHUYỂN]**

---

## Slide 4 – Star schema (60 giây, khoảng 220 từ)

Đây là star schema của kho dữ liệu. Ở giữa là bảng fact tên `fact_sales`. Mỗi dòng trong bảng này là **một sản phẩm trong một đơn hàng**. Đó là mức hạt của kho, tức mức chi tiết nhất có sẵn trong dữ liệu. Có tất cả **112.650 dòng**.

Em chọn mức hạt này vì từ đó có thể gộp lên theo đơn, theo ngày, theo bang hay theo danh mục mà không mất thông tin. Nếu gộp sẵn theo đơn thì sẽ không còn phân tích được theo sản phẩm và người bán, vì một đơn có thể chứa sản phẩm của nhiều người bán.

Bảng fact chứa các số đo như giá, phí vận chuyển, điểm đánh giá và số ngày giao. Xung quanh là **sáu bảng chiều**, mô tả mỗi dòng theo các góc nhìn: thời gian, khách hàng, sản phẩm, người bán, hình thức thanh toán và trạng thái đơn.

Một điểm đáng chú ý là chiều ngày được dùng **hai lần**, một cho ngày mua và một cho ngày giao, nên không cần hai bảng lịch riêng. *[Mã đơn hàng `order_id` nằm thẳng trong bảng fact, không có bảng chiều riêng.]*

**[CHUYỂN]**

---

## Slide 5 – Bốn quyết định thiết kế chính (45 giây, khoảng 165 từ)

Trong thiết kế có bốn quyết định em muốn nói rõ.

Một, mức hạt thấp nhất, như em vừa nói.

Hai, khách hàng. Trong Olist, mã `customer_id` thay đổi theo **từng đơn**, nên cùng một người mua hai lần sẽ có hai mã. Em dùng `customer_unique_id`, mã của người thật. Nhờ vậy có **96.096 người** thay vì 99.441 mã, và đếm khách mới chính xác.

Ba, hình thức thanh toán. Một đơn có thể trả bằng nhiều cách, ví dụ một phần bằng thẻ và một phần bằng voucher. Có **2.246 đơn** như vậy. Mỗi dòng fact chỉ có một ô hình thức thanh toán, nên em lấy cách có số tiền lớn nhất. Cách này giữ được mức hạt, nhưng mất thông tin các cách còn lại, và đó là một hạn chế em sẽ nói ở cuối.

Bốn, đơn bị hủy vẫn giữ trong kho và chỉ lọc khi truy vấn, vì kho dữ liệu lưu lịch sử chứ không xóa.

**[CHUYỂN]**

---

## Slide 6 – Quy trình ETL (55 giây, khoảng 200 từ)

ETL gồm ba bước. Bước Extract đọc tám tệp CSV, **toàn bộ ở dạng chuỗi**, để giữ nguyên số không đứng đầu của mã bưu chính. Bước Transform làm sạch và biến đổi. Bước Load nạp các bảng chiều trước, bảng fact sau, để thỏa ràng buộc khóa ngoại.

Bảng này liệt kê các vấn đề thật của dữ liệu và cách xử lý. Em nói bốn vấn đề chính.

Một người có thể có nhiều mã khách, em gộp theo mã người thật, từ **99.441 xuống 96.096**. Có **775 đơn không có sản phẩm nào**, nên em loại khỏi bảng fact vì không có doanh thu để ghi nhận. Có **547 đơn có nhiều hơn một đánh giá**, em lấy điểm trung bình để mỗi đơn có một giá trị. Và có **610 sản phẩm không có danh mục**, em gán nhãn `unknown` để không mất dòng khi nối bảng.

*[Còn các xử lý khác như dịch tên danh mục sang tiếng Anh, sửa tên cột sai chính tả, tính số ngày giao và số ngày trễ.]*

**[CHUYỂN]**

---

## Slide 7 – Kết quả nạp và kiểm tra chất lượng (30 giây, khoảng 110 từ)

Sau khi nạp, ETL tự chạy **tám kiểm tra chất lượng** và dừng lại nếu có kiểm tra nào thất bại. Cả tám đều đạt.

Quan trọng nhất là số dòng bảng fact bằng đúng **112.650**, bằng số dòng nguồn, nên không mất và không nhân đôi dòng nào. Cũng không có khóa ngoại mồ côi, không có giá âm.

Một số giá trị thiếu em giữ nguyên vì có ý nghĩa. Ví dụ **942 dòng** chưa có điểm đánh giá, em để trống thay vì điền số giả, để phép tính trung bình không bị lệch.

**[CHUYỂN]**

---

## Slide 8 – Năm phép OLAP (50 giây, khoảng 180 từ)

Năm phép OLAP đều chạy bằng SQL trên kho dữ liệu. Em đi qua từng phép với ví dụ thật. Quy ước doanh thu là tổng giá bán, loại các đơn hủy và không có hàng.

**Roll-up** gộp lên mức cao hơn. Doanh thu năm 2017 là khoảng **6,11 triệu**, năm 2018 đến tháng 8 là khoảng **7,34 triệu**. Vì 2018 chỉ có đến tháng 8 nên không so sánh trực tiếp hai năm được.

**Drill-down** đi sâu từ năm xuống tháng. Trong 2017, doanh thu tăng gần như liên tục và đạt đỉnh khoảng **1 triệu vào tháng 11**.

**Slice** cố định một năm. Năm 2017, danh mục dẫn đầu là `bed_bath_table`, khoảng 498 nghìn.

**Dice** chọn khối con theo nhiều chiều: hai bang SP và RJ, năm 2018, ba danh mục. Ở SP, `health_beauty` đạt khoảng 302 nghìn.

**Pivot** xoay năm thành cột. `health_beauty` tăng từ 481 nghìn lên **770 nghìn**.

**[CHUYỂN]**

---

## Slide 9 – Kho dữ liệu cho thấy điều gì? (55 giây, khoảng 200 từ)

Từ kho dữ liệu, em rút ra bốn phát hiện.

Thứ nhất, biểu đồ doanh thu theo tháng. Doanh thu tăng từ khoảng 120 nghìn đầu 2017 và đạt đỉnh **khoảng 1 triệu vào tháng 11/2017**. Tháng đó gần dịp Black Friday, nhưng em phải nói rõ đây chỉ là **suy đoán**, vì dữ liệu không ghi nhận chương trình khuyến mãi nào.

Thứ hai, doanh thu tập trung. Bang SP có **5,17 triệu**, khoảng 38% tổng doanh thu. Thẻ tín dụng chiếm **78,9%**.

Thứ ba, RJ đứng thứ hai về doanh thu nhưng điểm đánh giá trung bình chỉ **3,82**, thấp hơn SP là 4,14.

Thứ tư, và là phát hiện quan trọng nhất: giao hàng trễ làm tụt điểm đánh giá. Các dòng hàng giao trễ có điểm trung bình chỉ **2,55**, còn giao đúng hạn hoặc sớm là **4,21**. Những phát hiện này là đầu vào cho các mô hình hỗ trợ ra quyết định của bạn Vỹ.

**[CHUYỂN]**

---

## Slide 10 – Hạn chế và hướng phát triển (35 giây, khoảng 125 từ)

Phần kho dữ liệu còn một số hạn chế. Kho mới có **một data mart**. Mỗi lần chạy, ETL tạo lại toàn bộ kho, chưa nạp gia tăng. Mỗi đơn chỉ giữ một hình thức thanh toán chính. Và dữ liệu 2016 chỉ có ba tháng rời rạc, 2018 dừng ở tháng 8.

Hướng phát triển là thêm bảng fact thanh toán và fact đánh giá dùng chung các chiều, nạp gia tăng, và dùng hệ quản trị có phân vùng hoặc khối MOLAP khi dữ liệu lớn hơn.

Em xin cảm ơn thầy và các bạn. Em xin chuyển sang bạn Vỹ để trình bày dashboard và các mô hình hỗ trợ ra quyết định.

---

## Tổng thời lượng và cách canh giờ

| Slide | Mục tiêu (giây) | Mốc cộng dồn (giây) | Số từ thực tế |
|---|---|---|---|
| 1 | 15 | 15 | 51 |
| 2 | 45 | 60 | 137 |
| 3 | 40 | 100 | 128 |
| 4 | 60 | 160 | 196 |
| 5 | 45 | 205 | 163 |
| 6 | 55 | 260 | 178 |
| 7 | 30 | 290 | 97 |
| 8 | 50 | 340 | 153 |
| 9 | 55 | 395 | 161 |
| 10 | 35 | 430 | 116 |

Tổng cộng 1.380 từ, tương đương khoảng 7 phút khi nói tự nhiên (có dừng nhịp và chỉ tay vào slide). Nếu bạn nói nhanh hơn 3,8 từ mỗi giây thì sẽ dư giờ, hãy nói chậm lại ở slide 4 và slide 9.

Cách dùng bảng mốc: lúc bấm sang slide 5 mà đồng hồ đã quá **3 phút 40 giây** thì bạn đang chậm, hãy bỏ các câu *[có thể bỏ]*. Nếu đến slide 9 mà đã quá 6 phút 10 giây thì rút slide 9 còn hai ý: đỉnh tháng 11 và 2,55 so với 4,21.

---

## Mẹo khi nói

1. **Nói từng ý, không đọc nguyên văn.** Lần đầu cứ đọc theo kịch bản, từ lần thứ ba chỉ nhìn các con số đậm và nói bằng lời của mình.
2. **Chỉ vào slide khi nói số.** Với slide 4, vừa nói "ở giữa là bảng fact" vừa chỉ vào bảng cam, "sáu bảng chiều" thì chỉ vào các bảng xanh.
3. **Đọc to chậm các con số quan trọng**: 112.650, 96.096, 2,55, 4,21.
4. **Đừng nói quá** về nguyên nhân. Đỉnh tháng 11 là "gần Black Friday, em suy đoán", không phải "do Black Friday".
5. **Luyện ít nhất ba lần với đồng hồ**, nói to, đứng như khi thuyết trình thật.

---

## Giải thích lại "Thanh toán chính của đơn" (câu bạn hỏi trước đó)

Một đơn hàng có thể trả bằng **nhiều lần thanh toán**. Ví dụ đơn của khách A có tổng 165: trả 30 bằng thẻ tín dụng và 135 bằng voucher. Dữ liệu gốc lưu hai dòng thanh toán cho đơn này.

Vấn đề là bảng fact có **một dòng cho mỗi sản phẩm**, và chỉ có **một ô** `payment_type_key` cho hình thức thanh toán. Nếu nối cả hai dòng thanh toán vào, mỗi sản phẩm sẽ bị nhân đôi, và doanh thu bị tính gấp đôi.

Nên em chọn **một** hình thức đại diện cho đơn: hình thức có **số tiền lớn nhất**. Ở ví dụ trên là voucher (135 lớn hơn 30). Có **2.246 đơn** như vậy.

Cái được: mức hạt không bị phá, không nhân đôi doanh thu. Cái mất: các hình thức còn lại (ở ví dụ là thẻ tín dụng 30) không còn trong bảng fact. Đó là lý do đây là một hạn chế, và hướng khắc phục là thêm một bảng fact thanh toán riêng, mỗi dòng là một lần thanh toán.

Nếu thầy hỏi, câu trả lời ngắn: *"Một đơn có thể trả bằng nhiều cách, nhưng bảng fact chỉ có một ô thanh toán cho mỗi dòng. Em chọn cách có số tiền lớn nhất để không nhân đôi dòng, đổi lại mất thông tin các cách còn lại."*
