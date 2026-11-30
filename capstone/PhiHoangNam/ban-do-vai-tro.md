# Bản đồ vai trò hai bảng của CaseCo

**Đơn vị bài nộp:** PhiHoangNam — Phí Hoàng Nam.

CaseCo là tình huống hư cấu. Các vai trò và ngưỡng dưới đây là **đề xuất phân công**, không phải thông tin hồ sơ đã xác nhận hoặc kết quả giải lab mở rộng. Cơ sở tổ chức lấy từ [hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md).

## Bản đồ

| Nội dung | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| **Owner — một chức danh** | **Trưởng khối Tài chính.** Có thẩm quyền chốt định nghĩa doanh thu, kỳ ghi nhận, chuẩn đối soát và điều kiện công bố. | **Trưởng khối Vận hành.** Chịu trách nhiệm về mục đích nghiệp vụ vận hành và chất lượng hồ sơ chuyến đi; việc dùng cho mục đích khác phải qua phê duyệt tương ứng. |
| **Steward** | Trưởng nhóm Phân tích kinh doanh: quản lý từ điển chỉ tiêu, ánh xạ kênh, quy tắc tổng hợp và ticket chất lượng. | Chuyên viên quản trị dữ liệu thuộc Khối Vận hành — chức danh đề xuất: quản lý định nghĩa chuyến, quy tắc dữ liệu, chất lượng và danh mục mục đích sử dụng. |
| **Custodian** | Trưởng bộ phận Data Engineering: vận hành kho, phân quyền, pipeline, sao lưu, log và thực thi quy tắc đã duyệt. | Trưởng bộ phận Data Engineering: bảo vệ bản lưu, kiểm soát truy cập, mã hóa, sao lưu và triển khai sửa/xóa theo yêu cầu hợp lệ. |
| **Consumer** | Trưởng bộ phận Marketing và thành viên Ban điều hành được cấp quyền: dùng chỉ tiêu đã công bố để phân bổ ngân sách. | Trưởng khối Vận hành và chuyên viên phân tích được cấp quyền: điều phối, đối soát chuyến và phân tích cải thiện dịch vụ. Đối tác xin dữ liệu chưa tự động được trở thành người dùng có quyền truy cập. |
| **Thuật ngữ theo Luật Dữ liệu** | Theo giả định CaseCo có quyền đối với sản phẩm tổng hợp do mình tạo, CaseCo là tổ chức giữ quyền quyết định; owner là người được giao thẩm quyền nội bộ. Phần thực thi có chức năng gần với chủ quản, nhưng một bộ phận nội bộ không mặc nhiên là một chủ thể pháp lý riêng. | Cũng tách tổ chức có quyền quyết định khỏi người được phân công. Custodian chỉ tương ứng một phần chức năng chủ quản; không suy từ việc lưu dữ liệu rằng kỹ sư là chủ sở hữu. |
| **Vai trò theo Luật 91/2025 nếu có dữ liệu cá nhân** | Nếu tổng hợp thực sự không còn nhận dạng được người thì không gán vai trò xử lý dữ liệu cá nhân cho riêng đầu ra này; dữ liệu nguồn và khả năng liên kết vẫn phải xét riêng. Nếu còn nhận dạng được và CaseCo vừa quyết định vừa xử lý thì giả định CaseCo là bên kiểm soát và xử lý. | Giả định CaseCo quyết định mục đích/phương tiện và trực tiếp xử lý: CaseCo là **bên kiểm soát và xử lý dữ liệu cá nhân**. Hành khách là **chủ thể dữ liệu cá nhân**. Nhà cung cấp ngoài làm theo hợp đồng có thể là bên xử lý; nhân viên nội bộ không tự trở thành một pháp nhân xử lý độc lập. |
| **Dữ liệu này của ai?** | Đây là tài sản dữ liệu tổng hợp do CaseCo quản lý theo quyền và thỏa thuận áp dụng; phải kiểm tra quyền đối với nguồn của đối tác. Owner nội bộ không có quyền sở hữu cá nhân. | Dữ liệu phản ánh hành khách và giao dịch chuyến đi; hành khách có quyền của chủ thể dữ liệu. Quyền quản trị của CaseCo không phải quyền sử dụng tùy ý thông tin cá nhân. |
| **Ai được dùng, vào mục đích gì?** | Ban điều hành và Marketing xem dashboard tổng hợp đã duyệt để phân tích kinh doanh; Phân tích kinh doanh truy cập phần cần cho đối soát. Không cấp dữ liệu chi tiết chỉ vì có quyền xem tổng hợp. | Vận hành dùng tối thiểu cần thiết cho cung cấp dịch vụ; Phân tích ưu tiên dữ liệu đã giảm nhận dạng. Chưa cấp dữ liệu cho đối tác bảo hiểm khi chưa đánh giá mục đích, căn cứ, phạm vi và thỏa thuận. |
| **Thế nào là đúng? — ngưỡng đề xuất** | Công thức có phiên bản; kỳ chốt và tiền tệ thống nhất; 100% giao dịch trong phạm vi có ánh xạ kênh; chênh tổng với nguồn đối soát cùng phạm vi không quá 0,1%; vượt ngưỡng thì chặn công bố và điều tra. | Mỗi chuyến có mã duy nhất, 0 trùng mã; 0 thiếu thời điểm kết thúc và giá đối với chuyến hoàn thành; giá không âm; thời điểm kết thúc không trước bắt đầu; sửa dữ liệu để lại dấu vết. Ngoại lệ nghiệp vụ phải có quy tắc riêng. |
| **Hỏng thì ai sửa, ai ký?** | Steward xác định sai định nghĩa/ánh xạ; Data Engineering sửa và chạy lại theo ticket; **Trưởng khối Tài chính** ký cho phép công bố lại. | Steward phối hợp đội ứng dụng xác minh dữ liệu nguồn; custodian sửa pipeline/bản lưu theo thẩm quyền; **Trưởng khối Vận hành** ký nghiệm thu nghiệp vụ. Yêu cầu riêng tư được chuyển chức năng phụ trách riêng tư, không tự sửa ngoài quy trình. |
| **Câu chưa trả lời được từ hồ sơ** | Doanh thu gộp hay thuần, ghi nhận khi nào, xử lý hoàn tiền và phí đối tác ra sao? Chuẩn đối soát và ngưỡng 0,1% đã được nghiệp vụ chấp thuận chưa? | Căn cứ cụ thể cho việc chia sẻ bảo hiểm là gì? Lưu từng loại dữ liệu bao lâu? Hợp đồng nào quy định trách nhiệm các bên? Có chuyển dữ liệu ra nước ngoài hay không? |

## Đối chiếu pháp lý trong phạm vi bài học

- Luật 60/2024/QH15, Điều 3 khoản 12–14 và Điều 15: phân biệt chủ thể, chủ quản, chủ sở hữu; phân biệt đặt chính sách với thực hiện. [Bản Công báo chính thức](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/01/luat60.pdf).
- Luật 91/2025/QH15, Điều 2 khoản 5, 7–9: phân biệt chủ thể với các bên quyết định/thực hiện xử lý; Điều 9 và Điều 15 liên quan sự đồng ý/cung cấp; Điều 31 liên quan dữ liệu vị trí. [Bản Công báo chính thức](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf).
- Bản đồ là đề xuất học tập theo hai luật và hai trích đoạn trong repo; không tuyên bố đã đánh giá đầy đủ mọi nghĩa vụ, nghị định hay hợp đồng. Không kết luận mọi dữ liệu có mã giả đều đã khử nhận dạng; còn khả năng liên kết thì phải đánh giá tiếp.

## Tự kiểm

- [x] Mỗi owner là đúng một chức danh nghiệp vụ.
- [x] Data Engineering giữ vai trò thực thi kỹ thuật, không được gán owner.
- [x] Bảng chuyến đi có vai trò theo Luật 91/2025 ở cấp tổ chức.
- [x] Hành khách là chủ thể dữ liệu, không gán thành owner nội bộ, steward hoặc custodian.
- [x] Có câu hỏi chưa đủ dữ kiện và ngưỡng đề xuất được phân biệt với dữ kiện hồ sơ.
