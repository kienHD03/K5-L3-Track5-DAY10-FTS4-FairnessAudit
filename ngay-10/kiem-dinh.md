# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: Khu vực sống, nhóm TINH_LAN_CAN (n = 192) có tỷ lệ duyệt 0.29 so với 0.60 ở hai khu vực còn lại, DI 0.47, DP 0.32, EO 0.21; ngoài ra nhóm từ 50 tuổi (n = 40, nhóm nhỏ) có DI 0.78 và theo giới tính TPR của nữ (n = 122) thấp hơn nam (EO 0.13).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: Đây là quyết định tuyển dụng ảnh hưởng trực tiếp đến cơ hội việc làm, còn nhãn là quyết định cũ của nhân viên tuyển dụng nên có thể đã thiên lệch; EO, EODDS và PP đều so với nhãn đó nên dễ che thiên lệch cũ (v1 có PP theo khu vực chỉ 0.01), trong khi DI đo thẳng trên kết quả duyệt và có mốc bốn phần năm để đối chiếu; EO vẫn được theo dõi như chỉ số phụ.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI theo khu vực: 0.47 và 0.99; DI theo giới tính: 0.85 và 0.91; DI theo nhóm tuổi: 0.78 và 0.95 (ngưỡng 0.80)
- Độ chính xác v2: 0.692
- Đánh đổi: Cả ba thuộc tính đạt DI từ 0.80, nhưng độ chính xác so với quyết định cũ giảm từ 0.708 xuống 0.692; một số chỉ số xấu đi: EO theo nhóm tuổi tăng từ 0.03 lên 0.16 (nhóm từ 50 tuổi chỉ có n = 40), PP theo khu vực tăng từ 0.01 lên 0.21 (PPV của TINH_LAN_CAN, n = 192, giảm từ 0.73 xuống 0.54 so với nhãn cũ), PP theo giới tính tăng từ 0.10 lên 0.14 và FPR của nữ (n = 122) tăng từ 0.33 lên 0.41.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00902
- Hai lý do chính, viết cho ứng viên: Thứ nhất, hồ sơ của bạn có ghi nhận một lần vi phạm giao thông trong ba năm gần đây, đây là điều ảnh hưởng nhiều nhất; thứ hai, điểm bài kiểm tra lái xe và luật của bạn còn hơi thấp so với mức cần để được đề xuất duyệt.
- Điều gì sẽ đổi kết quả: Bạn có thể thi lại bài kiểm tra và đạt cao hơn ít nhất 3 điểm; hồ sơ không còn lần vi phạm nào trong thời gian xét, hoặc có thêm 2 năm kinh nghiệm lái xe được khai kèm giấy tờ, cũng sẽ đổi kết quả. Bạn có quyền đề nghị nhân viên tuyển dụng xem xét lại.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Sửa cách thu số năm kinh nghiệm: ô này trống ở 30/122 hồ sơ nữ so với 28/855 hồ sơ nam, cần bắt buộc khai và xác minh; (2) thu nhãn kết quả thật sau thời gian lái thử thay cho quyết định cũ rồi huấn luyện và kiểm định lại; (3) nhân viên tuyển dụng quyết định cuối cùng, ứng viên bị từ chối nhận lý do bằng lời thường và có kênh khiếu nại; (4) kiểm định DI, EO theo giới tính, tuổi, khu vực định kỳ và báo cáo Ủy ban Quản trị AI, theo dõi riêng nhóm từ 50 tuổi; thuộc tính được bảo vệ chỉ dùng để kiểm định, câu hỏi về căn cứ lưu và xử lý chúng gửi Pháp chế.
