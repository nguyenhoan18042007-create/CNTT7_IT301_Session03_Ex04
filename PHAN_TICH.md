# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng của mã cũ
| Tầng | balance | Gọi tiếp với balance | Kết quả thực tế |
|---|---:|---:|---|
| 1 | 1.000.000 | 1.800.000 | Không trả bình thường: ngoại lệ lan tới |
| 2 | 1.800.000 | 2.600.000 | Không trả bình thường: ngoại lệ lan tới |
| 3 | 2.600.000 | 3.400.000 | Không trả bình thường: ngoại lệ lan tới |
| 4 | 3.400.000 | 4.200.000 | TypeError khi tính None + 1 |
| 5 | 4.200.000 | 5.000.000 | Tính được 0 + 1 nhưng không return, ngầm trả None |
| 6 | 5.000.000 | Không gọi | return 0 |

Cơ sở tầng 6 trả 0. Tầng 5 đánh giá biểu thức đệ quy + 1 thành 1 nhưng bỏ kết quả do thiếu return, đi hết hàm và trả None. Tầng 4 cộng None với số nguyên 1 nên TypeError; các tầng 1–3 không có giá trị trả về bình thường vì ngoại lệ lan ngược. Nếu sửa return và các điều kiện, kết quả các tầng 6 về 1 lần lượt là 0, 1, 2, 3, 4, 5.

## 2. Điều kiện balance == goal và cơ sở đúng
Với (0, 1000000, 300000), dãy số dư là 0, 300000, 600000, 900000, 1200000, ... Không giá trị nào bằng đúng 1000000. Mã cũ tiếp tục tăng và cuối cùng RecursionError. Cơ sở đúng là balance >= goal, trả 0; tháng góp vượt mục tiêu cũng phải dừng. Ví dụ này cần 4 tháng.

## 3. Góp 0đ: kiểm tra cần thêm
monthly = 0 làm lời gọi lặp nguyên trạng; monthly âm làm số dư giảm, không tiến tới mục tiêu nếu còn thiếu. Sau kiểm tra đã đạt mục tiêu, nếu monthly <= 0 thì trả None ngay. Đặt cơ sở đã đạt trước để trường hợp số dư đã đủ luôn trả 0 kể cả mức góp không dương.

## 4. Số tầng với mục tiêu 100 triệu
Sau khi sửa cơ sở, mức góp và return, từ 0 tới 100000000 với mức góp 50000 cần 2000 tháng: 2000 bước đệ quy và 2001 khung hàm tính cả lời gọi ban đầu và cơ sở. Giới hạn đệ quy Python thông thường khoảng 1000 nên vẫn RecursionError. Giá trị thực tế xem bằng sys.getrecursionlimit(); còn có các khung của chương trình gọi bên ngoài.

## 5. Cách vòng lặp và bộ nhớ
Mã đã sửa dùng months = 0; khi balance < goal thì tăng balance thêm monthly và months thêm 1. Sau mỗi vòng, balance bằng số dư ban đầu cộng months × monthly. monthly > 0 bảo đảm tiến tới mục tiêu; trả về số vòng nhỏ nhất đủ tiền. Không thay tên, tham số hoặc dạng kết quả.

| Cách | Thời gian với n tháng | Bộ nhớ phụ |
|---|---|---|
| Đệ quy một nhánh | O(n) | O(n) khung call stack |
| Vòng lặp | O(n) | O(1) biến, không giữ lịch sử |

Độ phức tạp theo mô hình phép toán số nguyên chi phí cố định. Vòng lặp tính được hàng chục nghìn tháng mà không phụ thuộc giới hạn đệ quy.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)
Tăng giới hạn không sửa thiếu return, điều kiện dừng sai hay bước không tiến tới cơ sở. Ngay cả với đệ quy đúng, vẫn giữ O(n) khung, tốn bộ nhớ và chi phí lời gọi; tăng quá cao có thể làm tràn stack hoặc khiến tiến trình lỗi tùy môi trường. Không cần thay cấu hình toàn cục khi bài toán có vòng lặp O(1) bộ nhớ.

## 7. Dữ liệu biên
| balance | goal | monthly | Mong đợi |
|---:|---:|---:|---|
| 6000000 | 5000000 | 800000 | 0 |
| 0 | 1000000 | 300000 | 4 |
| 1000000 | 5000000 | 0 | None |
| 0 | 1000000000 | 50000 | 20000 |
| 1000000 | 5000000 | -50000 | None |
| 5000000 | 5000000 | 0 | 0 |
