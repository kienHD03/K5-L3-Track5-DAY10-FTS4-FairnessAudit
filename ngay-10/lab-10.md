# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 0.708 (v1) xuống 0.692 (v2). Con số này chỉ đo mức giống với quyết định cũ của nhân viên tuyển dụng, không đo ứng viên có lái xe an toàn hay không. Nhãn cũ duyệt TINH_LAN_CAN ở tỷ lệ 0.38 so với 0.57 của hai khu vực kia, nên mô hình lặp lại chênh lệch đó càng giống thì càng được tính là “chính xác”.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: DI đã đạt ở cả ba thuộc tính, nhưng EO vẫn là 0.12 theo giới tính (TPR nam 0.74, nữ 0.62) và 0.16 theo nhóm tuổi, còn PP theo khu vực là 0.21. Ô số năm kinh nghiệm trống ở 30/122 hồ sơ nữ so với 28/855 hồ sơ nam, có thể là một nguồn của chênh lệch này nhưng nhóm chưa tách riêng để kiểm chứng. Nhóm đề nghị bắt buộc khai và xác minh kinh nghiệm, thu nhãn kết quả thật sau lái thử và để người quyết định cuối.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Ở v2 nhóm này (n = 40) có tỷ lệ duyệt 0.53 so với 0.55 của nhóm dưới 50 (n = 937), nên chưa thấy dấu hiệu bất lợi về tỷ lệ duyệt. Chỉ một người đổi quyết định đã làm tỷ lệ duyệt thay đổi 2,5 điểm phần trăm, còn TPR 0.88 chỉ tính trên 17 người có nhãn duyệt. Vì vậy chưa kết luận được mô hình công bằng hay thiên vị với nhóm này, cần theo dõi thêm.

## Nguồn đã kiểm lại

- `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`: mọi chỉ số trong báo cáo; số ô kinh nghiệm trống đếm từ `du-lieu/ho-so-huan-luyen.csv`.
- `du-lieu/tom-tat-cong-bang-giai-thich.md`: định nghĩa chỉ số, quy tắc bốn phần năm, hạn chế của nhãn lịch sử và nhóm nhỏ, Bộ luật Lao động 2019. Đây là bản tóm tắt dạy học, không phải tư vấn pháp lý.
- Trợ lý AI (Claude Code) đã chạy script và soạn nháp `kiem-dinh.md`, `lab-10.md`.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
