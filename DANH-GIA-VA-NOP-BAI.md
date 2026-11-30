# Rà soát và hướng dẫn nộp

## Bộ tệp

- `TEAM.md`: thông tin cá nhân, phân công và phần INDIVIDUAL, có công khai hỗ trợ AI.
- `capstone/PhiHoangNam/REPORT.md`: báo cáo London Whale, timeline, bảy câu phân tích, ba thẻ và so sánh chi phí/rủi ro.
- `capstone/PhiHoangNam/cam-ket-nhom.md`: tổ chức làm một mình và lịch đề xuất.
- `capstone/PhiHoangNam/ban-do-vai-tro.md`: bản đồ hai bảng CaseCo và đối chiếu pháp lý trong bài học.
- `capstone/PhiHoangNam/phieu-ra-lop.md`: ví dụ liên hệ trường học, ghi rõ là minh họa.
- `capstone/PhiHoangNam/trinh-bay-2-phut.md`: dàn ý ôn trình bày.

## Chấm tham khảo bản biên soạn

Đây là tự đánh giá thận trọng của trợ lý đối với bản viết có hỗ trợ AI, không phải đánh giá năng lực cá nhân hoặc cam kết điểm giảng viên.

| Tiêu chí | Điểm tham khảo | Căn cứ |
|---|---:|---|
| Quyết định bị thiếu | 20/20 | Nêu quyết định nghiệm thu/tiếp tục sử dụng khi chưa đóng điều kiện; phân biệt với phê duyệt phương pháp. |
| Bằng chứng | 8/15 | Có nguồn sơ cấp và trang cho các sự kiện chính. Chi phí làm lại, cơ hội và hiệu quả kiểm soát chỉ là giả định; chưa có dữ liệu thực nghiệm để kiểm chứng các kết luận định lượng này. Chấm mức một phần để không coi mô hình giả định là bằng chứng thực tế. |
| Vai trò | 15/15 | Một chức danh nghiệp vụ, có lý do, tách đề xuất với quyền hạn lịch sử. |
| Kiểu hỏng | 10/10 | Có kiểu, bằng chứng hỗ trợ và chỉ số đo được. |
| Chi phí | 10/10 | Tách ba loại, số có nguồn với khoảng giả định; không cộng trùng hoặc tuyên bố tổng lịch sử giả. |
| Thẻ kiểm soát | 20/20 | Ba thẻ đều có ngưỡng, một người ký, cách tự động và bằng chứng. |
| Đáng làm không | 10/10 | Cùng kỳ, tính phần rủi ro giảm, có độ nhạy và cảnh báo chồng lấn. |
| **Tổng** | **93/100** | **Mức vững theo rubric; chỉ là điểm tham khảo.** |

Phiếu ra lớp có quyết định cụ thể, chức danh nghiệp vụ và lý do; chưa chấm trải nghiệm cá nhân vì không biết quy trình thực tế tại trường/nơi làm việc của người học. Nếu giảng viên chỉ chấp nhận tình huống thực tế cá nhân, cần thay bối cảnh minh họa bằng điều đã được xác nhận.

## Kiểm tra cá nhân trước khi tự nộp

1. Kiểm tra mã `03435` và lớp `K5-L3`, hiện lấy từ tên repo.
2. Đọc lịch đề xuất trong cam kết, đổi thành lịch bạn có thể thực hiện nếu cần.
3. Đối chiếu tình huống phiếu ra lớp với trường/nơi làm việc; giữ nhãn minh họa nếu chưa có xác nhận.
4. Bảo đảm có thể giải thích các giả định và câu hỏi trong dàn ý trình bày. Bản nộp không khẳng định người học đã tự biên soạn toàn bộ.
5. Xác nhận kênh nộp và việc làm cá nhân theo yêu cầu giảng viên. Không có việc tạo repo từ xa hoặc gửi bài ra ngoài trong tác vụ này.

## Kiểm tra bằng công cụ của project

Từ gốc repo, dùng Python trong môi trường của bạn:

```powershell
.\.venv\Scripts\python.exe -B check_setup.py
.\.venv\Scripts\python.exe -B -c "import labkit as L; assert L.check_submission('capstone/PhiHoangNam')"
```

Nếu giải nén bộ đóng gói sang máy khác thì tạo lại `.venv` và cài `requirements.txt`; gói không mang theo `.venv` hoặc lịch sử `.git`. Không sửa `data/MANIFEST.json` để làm cảnh báo biến mất.

Notebook `starter.ipynb` là lab mở rộng không tính điểm theo Rubric.md; được giữ nguyên trong gói, không trình bày là phần thực nghiệm đã hoàn thành.
