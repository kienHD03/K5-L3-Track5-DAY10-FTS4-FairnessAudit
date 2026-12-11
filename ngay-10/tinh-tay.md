# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có, mô hình công bằng theo tỷ lệ duyệt ngang nhau vì cả hai nhóm Nam (5/10 = 0.50) và Nữ (5/10 = 0.50) đều có cùng tỷ lệ được duyệt là 0.50 (chênh lệch DP = 0.00).
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không, mô hình không công bằng theo cơ hội ngang nhau vì trong số ứng viên thật sự đủ điều kiện, toàn bộ ứng viên Nam đều được duyệt (5/5, TPR = 1.00) trong khi chỉ 5/8 ứng viên Nữ đủ điều kiện được duyệt (TPR = 0.63), khiến 3 ứng viên nữ đạt chuẩn bị từ chối oan.
