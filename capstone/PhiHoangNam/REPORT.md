# Báo cáo cá nhân · Mổ xẻ sự cố London Whale

- **Người thực hiện:** Phí Hoàng Nam.
- **Đơn vị bài nộp:** PhiHoangNam — làm cá nhân.
- **Ca phân tích:** London Whale, JPMorgan Chase, 2012.
- **Phạm vi:** phân tích quản trị dữ liệu và điều kiện đưa mô hình VaR vào vận hành; không điều tra lại toàn bộ chiến lược giao dịch.
- **Cách đọc:** sự kiện có mã nguồn; lập luận, chức danh được giao trách nhiệm và các kiểm soát là đề xuất của bài; mọi số ước tính được ghi giả định. AI hỗ trợ tra cứu và biên soạn theo yêu cầu người học.

## Tóm tắt cho lãnh đạo

Khoảng trống governance cần khắc phục là thiếu một quyết định có bằng chứng về việc cho phép hoặc dừng sử dụng mô hình khi điều kiện vận hành chưa được nghiệm thu, thay vì coi phê duyệt phương pháp là đủ để chạy chính thức [E2, lập luận].
Lỗ giao dịch của toàn danh mục SCP năm 2012 là 6,2 tỷ USD; không thể quy toàn bộ khoản này cho riêng lỗi dữ liệu hoặc giả định kiểm soát sẽ ngăn được toàn bộ thiệt hại [E7].
Đề nghị Giám đốc Quản trị rủi ro toàn ngân hàng (CRO) phê duyệt cổng kiểm tra điều kiện vận hành trước lần phát hành tiếp theo và hoàn thành thiết kế trong 10 ngày làm việc kể từ khi đề xuất được chấp thuận.

## Nguồn và bằng chứng

Số trang dưới đây là **số in trên trang báo cáo**, không phải số thứ tự của trình đọc PDF. Các mã E giúp truy nguyên sự kiện; các nhận định sử dụng chúng được ghi riêng để tránh coi suy luận là lời của nguồn. Không cộng điểm hai lần cho cùng bằng chứng.

| Mã | Chi tiết dùng làm bằng chứng | Nguồn và vị trí | Tiêu chí chính |
|---|---|---|---|
| E1 | Nhập tay; thay đổi công thức thiếu kiểm soát. | [R2], tr.105, mục III.E. | Lỗi tồn tại |
| E2 | Chính sách không buộc kiểm tra triển khai sau phê duyệt. | [R2], tr.104, mục III.E. | Quyết định bị thiếu |
| E3 | CRO đứng đầu chức năng quản trị rủi ro. | [R1], tr.158. | Vai trò |
| E4 | 18/4/2012: email báo VaR bị tính thấp. | [R1], tr.185, chú thích 1042. | Ai thấy, khi nào |
| E5 | Action plan không được kiểm tra hoàn thành. | [R2], tr.127, Appendix A. | Kiểu hỏng |
| E6 | Hiệu lực 27/1/2012; thay mô hình trong tháng 5. | [R1], tr.185–186. | Timeline |
| E7 | Lỗ SCP năm 2012: 6,2 tỷ USD. | [R3], tr.1, mục 2.1. | Chi phí |
| E8 | 10/5/2012: công bố đã quay về mô hình cũ. | [R2], tr.73, mục II.C.5. | Timeline |

### Tài liệu tham khảo

- **[R1]** U.S. Senate Permanent Subcommittee on Investigations, *JPMorgan Chase Whale Trades: A Case History of Derivatives Risks and Abuses*, 15/3/2013: [PDF chính thức](https://www.hsgac.senate.gov/wp-content/uploads/imo/media/doc/REPORT%20-%20JPMorgan%20Chase%20Whale%20Trades%20%283-15-13%29.pdf).
- **[R2]** JPMorgan Chase & Co., *Report of Management Task Force Regarding 2012 CIO Losses*, 16/1/2013: [bản lưu báo cáo gốc](https://business.cch.com/srd/JPMorgan-Task-Force-Report.pdf). Đây là báo cáo do ngân hàng lập, được đối chiếu với R1; không coi hai tài liệu là hai điều tra độc lập ở phần R1 dẫn lại R2.
- **[R3]** Financial Conduct Authority, *Final Notice: JPMorgan Chase Bank N.A.*, 18/9/2013: [PDF chính thức](https://www.fca.org.uk/publication/final-notices/jpmorgan-chase-bank.pdf).
- **[R4]** SEC, *JPMorgan Chase Agrees to Pay $200 Million and Admits Wrongdoing to Settle SEC Charges*, 19/9/2013: [thông báo chính thức](https://www.sec.gov/newsroom/press-releases/2013-187).
- **[R5]** JPMorgan Chase, Form 8-K ngày 16/1/2013, Item 8.01: [hồ sơ SEC](https://www.sec.gov/Archives/edgar/data/19617/000001961713000077/a8-k.htm). Xác nhận công bố các báo cáo và chương trình khắc phục.
- **[L1]** Tài liệu học: [hồ sơ London Whale](../../docs/ho-so-ca/london-whale.md), [Rubric](../../Rubric.md), [hướng dẫn lab](../../docs/handouts/05-lab-phieu-mo-xe.md).

## Dòng thời gian

| Ngày/mốc | Sự kiện | Chức năng thấy hoặc làm | Nguồn |
|---|---|---|---|
| 27/1/2012 | Mốc hiệu lực của mô hình mới. | CIO / quản trị rủi ro | E6 |
| 30/1/2012 | Cho phép sử dụng, áp dụng từ ngày 27/1. | Model Review Group | R2, tr.126 |
| 1/2/2012 | Phê duyệt chính thức. | Model Review Group | R2, tr.126 |
| 18/4/2012 | Báo lỗi VaR qua email. | Phụ trách rủi ro thị trường CIO | E4 |
| Tháng 5/2012 | Thay mô hình mới bằng mô hình trước. | Ngân hàng | E6 |
| 10/5/2012 | Công bố đã quay lại mô hình cũ. | Ban lãnh đạo | E8 |
| 16/1/2013 | Công bố báo cáo rà soát, khắc phục. | Ngân hàng | R5, Item 8.01 |

**Độ trễ quan sát:** từ 27/1 đến 18/4/2012 là **82 ngày lịch**. Đây là khoảng từ hiệu lực mô hình đến email báo lỗi được dẫn, không khẳng định mọi lỗi đều bắt đầu hoặc được phát hiện cùng lúc. Mốc xử lý chỉ xác định đến tháng hoặc ngày công bố, không tự đặt ngày dừng chính xác. Chuỗi cần xem xét là: đưa vào dùng → có tín hiệu → quyết định về tính hợp lệ và tiếp tục sử dụng; sửa một lỗi cục bộ chưa chứng minh cả quy trình đã đạt.

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng / cơ sở |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Mô hình VaR của CIO có vấn đề triển khai khiến số đo rủi ro không đáng tin cậy; bài tập tập trung vào quyền quyết định sử dụng kết quả này. | E1; khái quát phạm vi phân tích, không quy toàn bộ tổn thất cho mô hình. |
| 2 | Lỗi gì tồn tại? | Quy trình nạp và tính toán chưa có kiểm soát chất lượng đủ mạnh; lỗi kỹ thuật cần tách khỏi câu hỏi ai được phép chấp nhận kết quả. | E1, R2 tr.105. |
| 3 | Ai đã thấy, khi nào? | Chức năng rủi ro thị trường CIO đã báo một lỗi qua email ngày 18/4/2012; đây là mốc có chứng cứ, không mặc định là lần đầu mọi người nhận thấy mọi vấn đề. | E4. |
| 4 | Quyết định nào đã không được ra? | Theo lập luận của bài, thiếu quyết định nghiệm thu điều kiện vận hành có người ký: khi chưa đủ bằng chứng đóng các điều kiện phê duyệt, kết quả có được dùng chính thức không, hay phải dừng và dùng phương án dự phòng đã kiểm định? Phê duyệt mô hình đã tồn tại; khoảng trống là biến điều kiện thành quyền cho chạy hoặc buộc dừng có kiểm chứng. | E2; đây là diễn giải governance, không phải trích nguyên văn kết luận điều tra. |
| 5 | Vai trò nào lẽ ra phải quyết? | **Owner; chức danh đề xuất: Giám đốc Quản trị rủi ro toàn ngân hàng (CRO).** Quyết định chấp nhận rủi ro sử dụng đầu ra thuộc thẩm quyền nghiệp vụ quản trị rủi ro. Steward tập hợp bằng chứng, đơn vị kiểm định mô hình đánh giá độc lập, custodian triển khai chốt kỹ thuật; consumer không tự cho phép dùng số chưa nghiệm thu. | E3 làm cơ sở về chức năng. Phân công một người ký là thiết kế đề xuất, không khẳng định quy chế lịch sử chỉ có một người ký. |
| 6 | Kiểu hỏng và dấu hiệu đo được? | Gần nhất **“Chính sách không ai thực thi”**: điều kiện trên giấy cần được chuyển thành kiểm tra và hành động bắt buộc. Đề xuất đo số điều kiện nghiêm trọng chưa đóng, số lần chạy không đủ hồ sơ, số ngày ticket quá hạn và tỷ lệ đầu vào có đối soát; mục tiêu lần lượt là 0, 0, 0 và 100%. | E5 hỗ trợ lựa chọn kiểu hỏng; các chỉ số/ngưỡng là đề xuất, không phải số lịch sử. |
| 7 | Thiệt hại theo ba loại? | Trực tiếp: dùng E7 làm quy mô tổn thất toàn SCP. Làm lại và cơ hội: chỉ có mô hình ước tính minh họa ở bảng dưới, chưa có số thực tế được xác minh. | E7, bảng giả định H bên dưới. |

### Chi phí: tách số lịch sử khỏi ước tính

| Loại | Khoản | Giá trị/khoảng | Cách tính và giới hạn |
|---|---|---|---|
| Trực tiếp | Lỗ giao dịch toàn SCP | 6,2 tỷ USD, số lịch sử | E7. Đây là quy mô của toàn ca, không phải phần thiệt hại đã chứng minh do riêng lỗi dữ liệu. |
| Làm lại | Đối soát, sửa và kiểm định lại trong một đợt | **30.000–120.000 USD**, giả định H1 | 5 người × 60–160 giờ/người × 100–150 USD/giờ. Đơn giá gồm chi phí nhân sự; không có bảng giờ công lịch sử để xác nhận. |
| Cơ hội bị lỡ | Lợi nhuận đóng góp của hoạt động thay thế bị hoãn | **60.000–300.000 USD**, giả định H2 | 20–60 ngày × 3.000–5.000 USD/ngày; chỉ tính lợi nhuận ròng của hoạt động khác chưa nằm trong lỗ giao dịch, không dùng doanh thu gộp. |

Các khoảng H1–H2 là kịch bản để minh họa phương pháp, không được trình bày thành hóa đơn thực của JPMorgan. Không cộng chúng vào 6,2 tỷ USD để tuyên bố một tổng thiệt hại lịch sử. Không tính trùng tiền lương ở H1 với phần lợi nhuận cơ hội ở H2; nếu không tách được thì bỏ H2 khỏi tổng định lượng. Phạt pháp lý là khoản khác: R4 nêu tiền phạt của SEC, nhưng bài không cộng để tránh thay đổi phạm vi hoặc cộng trùng các khoản dàn xếp.

## Phần B · Ba thẻ kiểm soát

Tất cả nội dung dưới đây là **thiết kế đề xuất**. Ký hiệu D0 là ngày cấp có thẩm quyền chấp thuận đề xuất; hạn dùng ngày làm việc. Các thời hạn lưu log là yêu cầu nội bộ đề xuất, không phải khẳng định về luật lưu trữ ngân hàng.

### Thẻ 1 · Cổng nghiệm thu điều kiện trước phát hành và trước mỗi lần chạy

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Giữa phê duyệt mô hình và lần chạy chính thức; tái kiểm trước mỗi lần công bố kết quả. |
| Ngưỡng/điều kiện | 0 điều kiện nghiêm trọng còn mở; 100% điều kiện bắt buộc có hồ sơ nghiệm thu cho đúng phiên bản. Hồ sơ gồm kiểm thử luồng nạp tự động, đối soát đầu vào và kiểm định tính toán độc lập. Không có chữ ký hợp lệ thì không cho công bố. |
| Người ký | **Giám đốc Quản trị rủi ro toàn ngân hàng (CRO).** Đây là một người chịu trách nhiệm quyết định sử dụng; chuyên gia kiểm định cung cấp bằng chứng trước khi ký. |
| Tự động | Workflow đọc sổ điều kiện, trạng thái kiểm thử và phiên bản được ký; pipeline chỉ mở khi tất cả đạt. Thiếu hồ sơ, đổi phiên bản hoặc điều kiện bị mở lại thì chặn đầu ra, tạo ticket; dùng mô hình dự phòng đã kiểm định nếu đầu vào đạt, nếu không thì phát hành trạng thái “chưa xác nhận”, không tái dùng số cũ như số mới. |
| Bằng chứng | Mã mô hình/phiên bản, mã điều kiện, kết quả kiểm thử, đường dẫn và hash hồ sơ, danh tính/chức danh ký, thời gian ký và log quyết định mở/chặn. Lưu 24 tháng theo đề xuất nội bộ; quyền xóa tách khỏi người vận hành. |
| Đáng làm không | Chi phí năm đầu 20.000 USD; trong kịch bản trung tâm, phần rủi ro giảm được 300.000 USD/năm, lợi ích ròng 280.000 USD. Chi tiết tính ở bảng kinh tế. |

**Tác dụng và giới hạn:** chặn đúng đường đi từ “phê duyệt có điều kiện” sang “chạy khi chưa chứng minh điều kiện”. Cổng chỉ có ích nếu hồ sơ được kiểm tra thực chất; không cho người viết mô hình tự xác nhận mọi điều kiện. Cổng không tự chứng minh chiến lược giao dịch là an toàn.

### Thẻ 2 · Đối soát dữ liệu đầu vào tự động theo lô

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Sau thu thập giao dịch/dữ liệu thị trường và trước tính VaR; trước hạn phát hành báo cáo mỗi ngày giao dịch. |
| Ngưỡng/điều kiện | 0 mã giao dịch trùng; 0 trường bắt buộc rỗng; 100% mã giao dịch khớp nguồn đã chốt; chênh số lượng bằng 0 và chênh tổng giá trị từng tiền tệ không quá 0,01 đơn vị do làm tròn. Dữ liệu thị trường phải thuộc ngày định giá hoặc có cờ giá không giao dịch đã được phê duyệt theo quy tắc riêng. |
| Người ký | **Giám đốc Rủi ro thị trường.** Ký quy tắc đối soát và cho phép công bố lại sau khi dữ liệu được sửa, kiểm tra đạt. |
| Tự động | Job lấy snapshot nguồn và đích cùng thời điểm chốt, kiểm tra từng khóa và checksum. Trượt thì cách ly lô, khóa công bố, tạo ticket; nhắc sau 30 phút và chuyển cấp đến người ký sau 2 giờ làm việc. Việc đến hạn không tự biến lô lỗi thành lô hợp lệ. |
| Bằng chứng | Batch ID, thời điểm chốt nguồn, hash snapshot, phiên bản rule, các số lượng/tổng, mã lỗi, ticket, kết quả chạy lại và chữ ký giải tỏa. Log chỉ lưu mã kỹ thuật và số tổng cần thiết. |
| Đáng làm không | Năm đầu 50.000 USD; phần rủi ro giảm theo kịch bản trung tâm 200.000 USD/năm, lợi ích ròng 150.000 USD. |

**Tác dụng và giới hạn:** giảm sai sót sao chép và phát hiện thiếu/trùng; dữ liệu nguồn cùng sai vẫn có thể khớp. Không dùng một phép cộng tổng để thay kiểm tra công thức mô hình.

### Thẻ 3 · Kiểm định công thức và cảnh báo sai khác mô hình

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Khi thay mã/công thức/tham số, trước triển khai; so sánh hằng ngày trong 60 ngày giao dịch đầu sau đổi mô hình. |
| Ngưỡng/điều kiện | 100% ca kiểm thử độc lập quan trọng đạt; với đầu ra tiền tệ, sai số = trị tuyệt đối của chênh lệch chia cho max(trị tuyệt đối giá trị chuẩn, 1 USD), không quá 10^-6; 0 thành phần chưa được kiểm định. Chạy song song dùng d = abs(VaR mới − VaR đối chứng) / max(abs(VaR đối chứng), 1 USD); d > 10% trên cùng snapshot và tham số quy ước thì bắt buộc điều tra. Chênh lệch không tự chứng minh mô hình mới sai hoặc đúng. |
| Người ký | **Trưởng bộ phận Kiểm định mô hình độc lập.** Ký kết quả kiểm định và giải thích sai khác; không đồng thời là tác giả phiên bản được kiểm định. |
| Tự động | CI chạy bộ chuẩn và xác nhận hash mã/tham số. Hằng ngày job chạy song song bản mới và bản đối chứng đã kiểm định; trượt kiểm thử thì chặn phát hành, vượt ngưỡng so sánh thì chặn công bố kết quả mới đến khi có giải trình được ký cho snapshot đó. CRO nhận thông báo để thực hiện quyền sử dụng tại Thẻ 1. |
| Bằng chứng | Commit/hash bản chạy, bộ chuẩn có quản lý phiên bản, dữ liệu snapshot, VaR hai bản, công thức tính chênh, ticket điều tra, báo cáo kiểm định và chữ ký. |
| Đáng làm không | Năm đầu 30.000 USD; phần rủi ro giảm theo kịch bản trung tâm 150.000 USD/năm, lợi ích ròng 120.000 USD. |

**Tác dụng và giới hạn:** phát hiện hồi quy công thức và thay đổi không được xét duyệt. Mô hình đối chứng vẫn có thể sai; cần kiểm thử độc lập và không coi việc giống mô hình cũ là chứng nhận chính xác tuyệt đối.

## Đánh giá kinh tế các kiểm soát

**Giả định H3, dùng chung để so sánh riêng từng thẻ:** một năm có 250 ngày giao dịch; xác suất một sự cố thuộc phạm vi kiểm soát là 10%/năm; thiệt hại có thể tránh ở một sự cố là 5.000.000 USD. Đây là kịch bản lập ngân sách, không phải tần suất hoặc thiệt hại đã đo của JPMorgan. Không dùng toàn bộ 6,2 tỷ USD làm lợi ích bảo đảm.

Rủi ro kỳ vọng trước kiểm soát = 10% × 5.000.000 = **500.000 USD/năm**. Lợi ích = rủi ro kỳ vọng trước trừ sau; lợi ích ròng năm đầu = lợi ích trừ chi phí năm đầu. Tỷ lệ giảm dưới đây cần được kiểm chứng bằng thử nghiệm/pilot và số sự cố thực tế.

| Thẻ | Đầu tư ban đầu | Chi phí chạy | Duy trì/năm | Tổng năm đầu | Xác suất còn lại, giả định | Rủi ro còn lại | Lợi ích giảm rủi ro | Lợi ích ròng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 15.000 | 20 phát hành × 50 = 1.000 | 4.000, gồm tái kiểm hằng ngày | **20.000** | 4% | 200.000 | 300.000 | **280.000** |
| 2 | 30.000 | 250 lô × 40 = 10.000 | 10.000 | **50.000** | 6% | 300.000 | 200.000 | **150.000** |
| 3 | 20.000 | 250 lượt × 20 = 5.000 | 5.000, gồm kiểm thử khi đổi bản | **30.000** | 7% | 350.000 | 150.000 | **120.000** |

Đơn vị tiền trong bảng: USD. Chi phí kiểm soát được tính là tổng chi phí vận hành giả định trong phạm vi từng thẻ, không phải bảng giá nhà cung cấp. Thẻ 3 dùng 250 lượt làm dự toán thận trọng, dù giai đoạn bắt buộc chạy song song ban đầu chỉ là 60 ngày. Dự toán Thẻ 1 giả định đã có hệ thống quản lý phiên bản, kho bằng chứng và phương án dự phòng đã kiểm định; nó không bao gồm xây mới toàn bộ luồng dữ liệu. Nếu các điều kiện này chưa có, cổng phải tiếp tục chặn và ngân sách cần cộng chi phí làm đủ điều kiện, hoặc dùng dự phòng hợp lệ; không được nghiệm thu chỉ vì đã cài cổng.

### Kiểm tra độ nhạy

| Kịch bản trước kiểm soát | Lợi ích giảm rủi ro thẻ 1 / 2 / 3 | Kết luận năm đầu |
|---|---|---|
| Thấp: 2% × 1 triệu = 20.000 USD/năm | 12.000 / 8.000 / 6.000 USD | Cả ba chưa bù chi phí trong mô hình kinh tế này. |
| Trung tâm: 10% × 5 triệu = 500.000 USD/năm | 300.000 / 200.000 / 150.000 USD | Cả ba có lợi ích ròng dương khi xét riêng. |
| Cao: 20% × 10 triệu = 2 triệu USD/năm | 1.200.000 / 800.000 / 600.000 USD | Lợi ích lớn hơn chi phí khi xét riêng. |

Giữ nguyên tỷ lệ giảm tương ứng 60%, 40%, 30% để tính độ nhạy. Điểm hòa vốn của rủi ro kỳ vọng trước kiểm soát là khoảng **33.333 / 125.000 / 100.000 USD/năm** cho thẻ 1/2/3. Không cộng ba lợi ích vì chúng chồng lấn; muốn triển khai cả ba phải đo hiệu quả biên hoặc xây mô hình rủi ro kết hợp.

## Đề xuất của cá nhân

Chọn **Thẻ 1** là phương án chi phí thấp nhất trong ba thiết kế theo giả định hạ tầng nêu trên, có thể chặn đường triển khai khi điều kiện bắt buộc chưa được nghiệm thu. Nghiệm thu phải bao gồm bằng chứng về nạp dữ liệu và kiểm định tính toán, không chỉ đánh dấu đã có một tài liệu. Kết luận “chặn được” giới hạn ở cơ chế sự cố đã phân tích; không cam kết ngăn mọi tổn thất giao dịch. Sau khi có cổng, ưu tiên Thẻ 2 và Thẻ 3 theo kết quả pilot và ngân sách; nếu cổng chưa có cách cưỡng chế thực sự thì chưa được coi là hoàn thành. Nếu phải xây lại hạ tầng mới có thể vận hành, cần dự toán lại cả phần phụ thuộc trước khi khẳng định tổng phương án vẫn rẻ nhất.

| Việc cần làm | Chủ trì — một chức danh | Hạn đề xuất | Ưu tiên |
|---|---|---|---|
| Phê duyệt điều kiện bắt buộc, phạm vi nghiệm thu và quyền dừng | CRO | D0 + 5 ngày làm việc | Cao |
| Thiết kế workflow, quy tắc phiên bản và cổng chặn | Trưởng bộ phận Công nghệ rủi ro | D0 + 10 ngày làm việc | Cao |
| Pilot với một mô hình; cố tình thử lô thiếu hồ sơ và phiên bản sai để chứng minh cổng thực sự chặn | Trưởng bộ phận Kiểm định mô hình độc lập | D0 + 20 ngày làm việc | Cao |
| Đo số lần chặn đúng/sai, giờ xử lý và chi phí; trình quyết định mở rộng | Giám đốc Rủi ro thị trường | D0 + 30 ngày làm việc | Vừa |

## Kết luận học tập

Governance là quyết định điều kiện được dùng dữ liệu và ai có quyền chấp nhận rủi ro; management là triển khai đối soát, kiểm thử và pipeline theo quyết định đó. Có mô hình được phê duyệt không đồng nghĩa với dữ liệu đầu vào, triển khai và đầu ra đã được nghiệm thu. Kiểm soát chỉ có thể kiểm tra được khi xác định rõ ngưỡng, một chức danh ký, hành động tự động khi trượt và bằng chứng truy nguyên.
