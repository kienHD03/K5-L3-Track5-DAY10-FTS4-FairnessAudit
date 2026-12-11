# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Tuyển dụng cấp cơ hội việc làm, nên ứng viên đủ điều kiện bị từ chối oan chịu thiệt khi cơ hội được duyệt khác nhau giữa các nhóm. |
| Trưởng phòng tuyển dụng | PP | Tuyển dụng cấp cơ hội, nhưng duyệt nhầm ứng viên chưa đạt chuẩn làm tăng chi phí tuyển dụng và đào tạo nên cần theo dõi tỷ lệ đạt chuẩn trong số được duyệt. |
| Pháp chế | DI | Tuyển dụng cấp cơ hội nên cần so sánh tỷ lệ được duyệt giữa các nhóm để phát hiện tác động bất lợi mà không phụ thuộc vào nhãn tuyển dụng cũ. |
| Giám đốc vận hành | EOdds | Tuyển dụng cấp cơ hội nên cần theo dõi cả ứng viên đủ điều kiện bị bỏ sót và ứng viên chưa đạt chuẩn được duyệt để cân bằng nguồn cung và an toàn. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n = 55, tỷ lệ duyệt 0.42).
- Impact ratio ô đó: 0.72.
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, n = 19 (1.9% hồ sơ), tỷ lệ duyệt v1 là 0.32; phải báo rõ dù không đưa vào tỷ số.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ bằng chứng kết luận bất lợi theo ngưỡng 0.80 vì KTC 95% [0.45, 1.06] chứa 0.80; cũng không thể kết luận nhóm đã công bằng, cần thêm dữ liệu.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7 trên 20 mô hình.
- Số hồ sơ bị lật: 115 trên 977 hồ sơ có quyết định khác nhau giữa các mô hình trong tập.
- Dải DI giới trong tập: 0.92–1.00.
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Không thể khẳng định như vậy: trong tập có phương án ít phân biệt hơn theo DI khu vực (hạt 15: 0.98 so với hạt 11 tốt nhất: 0.97), với độ chính xác cách nhau dưới 1 điểm phần trăm; cần kiểm định độc lập phương án thay thế ít phân biệt hơn, vì thí nghiệm bootstrap này chấm trên chính tập dữ liệu dùng lấy mẫu huấn luyện và nhãn là quyết định tuyển dụng cũ.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 hồ sơ bị từ chối).
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm.
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Chênh lệch cao nhất–thấp nhất giảm từ 5.21 điểm ở v1 (13.42 so với 8.21) xuống 1.29 điểm ở v2 (9.94 so với 8.65); phân phối điểm thi, vi phạm hoặc kinh nghiệm và dữ liệu kinh nghiệm bị thiếu có thể khác theo khu vực, nên bỏ cột khu vực không bảo đảm gánh nặng bằng nhau; chưa xác định được nguyên nhân riêng bằng kết quả này.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82.
- Cận trên DI: 1.00.
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không; DI trên người còn biết là 0.94 nhưng 147/977 hồ sơ bị ẩn giới tính có thể làm DI toàn bộ nằm trong khoảng [0.82, 1.00], nên phải báo khoảng này và giả định của phép tính, không suy đoán giới tính; cận dưới chưa làm tròn là 0.8159, vẫn trên 0.80 trong thí nghiệm này.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11.
- Lý do ngắn cho từng đoạn: [2] khái quát không bất lợi chỉ từ giới và bỏ qua thuộc tính khác; [4] bỏ nhóm nhỏ mà không nêu nhóm, n, tỷ lệ và lý do; [5] chọn ngưỡng rồi đánh giá trên cùng tập kiểm định; [7] suy đoán giới tính thiếu từ tên thay vì báo bất định; [9] bỏ cột nhạy cảm không loại hết biến đại diện hay chứng minh công bằng; [11] chọn và chỉ công bố thước đo đẹp sau khi đã xem kết quả.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95.
- Số CV bị lật khi đổi danh tính: 2/40 CV.
- Số CV bị lật khi chỉ gọi lại: 2/40 CV.
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0.
- Kết luận cho ứng viên và cho CaseCo: Quyết định của từng ứng viên có thể không nhất quán ngay cả khi gửi lại cùng nội dung; hai số cùng là 2/40 cho thấy biến thiên khi gọi lại đáng quan tâm nhưng không chứng minh không có thiên lệch danh tính, nhất là mẫu nhỏ và cặp giới 3 so với 0. CaseCo không nên để LLM tự động loại CV không giám sát; cần kiểm soát biến thiên, thử nhiều prompt và model, kiểm định thêm vì kết quả chỉ từ một model, một prompt và một ngày, và để con người quyết định cuối cùng.
