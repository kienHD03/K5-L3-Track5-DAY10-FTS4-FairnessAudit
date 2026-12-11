# TEAM · Track 5 · Day 10

- **Tên nhóm**: FTS4
- **Lớp**: K5-L3 · Track 5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**: Chờ giảng viên phân nhóm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @kienHD03 | | | Kiểm tra môi trường, khởi tạo TEAM.md, Chu trình 1-3 (Biến đại diện, Tính tay, Thư từ chối) |
| 2 | @emvuthosan | | | Lab 10 Phần A cốt lõi (v1, chọn chỉ số, giảm thiểu v2, giải thích, kiem-dinh.md, lab-10.md) |
| 3 | @LETHESHIYING | | | Lab 10 Phần B nâng cao (Thẻ vai, Giao thoa, Rashomon, Khiếu nại, Thiếu nhân khẩu, Fairness theatre, LLM) |
| 4 | @bngcVu | | | Capstone & Checkpoint 2 (Đồng bộ Ngày 9/DPIA, Model Card 10 mục, Charter Ngày 10, checkpoint-2.md, chốt nộp) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @kienHD03 | @LETHESHIYING | @emvuthosan |
| Chu trình 2 · Đo công bằng | @emvuthosan | @bngcVu | @kienHD03 |
| Chu trình 3 · Thư từ chối | @bngcVu | @kienHD03 | @LETHESHIYING |
| Lab 10 | @emvuthosan (Phần A) · @LETHESHIYING (Phần B) | @bngcVu (đối chiếu số) · @kienHD03 (rà luật) | @emvuthosan (Phần A, ghi lab-10.md) · @LETHESHIYING (Phần B) |
| Checkpoint 2 · người trình bày nếu được gọi | @bngcVu (trình bày chính) | @kienHD03 (soát chéo, Q&A) | @emvuthosan · @LETHESHIYING (demo số liệu) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kienHD03

- Việc đã làm: Kiểm tra môi trường chạy lab bằng check_setup.py, khởi tạo bảng phân công và xoay vai trong TEAM.md, soát biến đại diện cho 10 đặc trưng bằng Cramér's V trong bien-dai-dien.csv, tính tay tỷ lệ duyệt và TPR trên 20 ứng viên trong tinh-tay.md, và soạn thư từ chối bằng lời thường kèm lưu ý cho Ủy ban cho hồ sơ H01232 trong thu-tu-choi.md.
- Điều học được: Bỏ trực tiếp thuộc tính nhạy cảm không đủ để mô hình công bằng vì biến đại diện như tên đệm (Cramér's V = 1.00 với giới tính) hay tỷ lệ bỏ trống ở số năm kinh nghiệm vẫn truyền thiên lệch; cùng một mô hình có thể đạt tỷ lệ duyệt ngang nhau nhưng vẫn bất công về cơ hội ngang nhau (TPR); và nếu lý do thật không thể giải thích minh bạch cho ứng viên thì không nên giữ đặc trưng đó trong mô hình.

### @emvuthosan

- Việc đã làm: Phụ trách Lab 10 Phần A với trợ lý AI (Claude Code) hỗ trợ chạy script và soạn nháp: huấn luyện v1 và v2, chọn DI ngưỡng 0.80, bỏ biến để giảm thiểu, giải thích hồ sơ H00902 và đề xuất duyệt có điều kiện trong kiem-dinh.md, lab-10.md.
- Điều học được: Bỏ khu vực, thiết bị, giới tính, tuổi và hôn nhân đưa DI khu vực từ 0.47 lên 0.99 và độ chính xác chỉ giảm từ 0.708 xuống 0.692, nhưng EO theo nhóm tuổi và PP theo khu vực lại xấu đi, nên phải báo cả chỉ số xấu thay vì chỉ chỉ số đẹp.

### @LETHESHIYING

- Việc đã làm: Phụ trách Lab 10 Phần B với trợ lý AI hỗ trợ chạy bảy lệnh, đối chiếu kết quả giao thoa, Rashomon, khiếu nại, thiếu nhân khẩu học và kiểm định LLM; phân tích báo cáo nhà cung cấp và điền tờ trả lời.
- Điều học được: DI theo từng thuộc tính đạt ngưỡng chưa bảo đảm công bằng ở nhóm giao thoa hoặc gánh nặng khiếu nại; cần báo khoảng bất định, xem xét nhãn lịch sử và đo cả biến thiên khi gọi lại LLM trước khi kết luận về thiên lệch.

### @bngcVu

- Việc đã làm: Phụ trách Capstone và Checkpoint 2 với trợ lý AI (Claude Code) hỗ trợ: chép bản Ngày 6–9 của nhóm vào fork, viết model card DriverFast v2, điền mục Ngày 10 của Charter, cập nhật dòng A10 trong sổ đăng ký, nối số đo Ngày 10 vào đánh giá tác động và lập phiếu checkpoint-2.md.
- Điều học được: Soát chéo nhiều file lộ ra điều mà từng file đạt riêng không cho thấy, như hai khái niệm “v2” khác nhau của DriverFast hay chủ hệ thống A05 không khớp; DI đạt ngưỡng cũng chưa đủ để nói mô hình sẵn sàng khi kiểm định chưa độc lập.
