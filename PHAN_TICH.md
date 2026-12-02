# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| Xem toàn bộ | Lựa chọn 1 | Danh sách và tổng giá trị voucher | Lô voucher trống |
| Xem gần nhất | k (int) | k voucher mới nhất | k không phải số nguyên dương |
| Phát voucher | Mã (str), giá trị (int) | Thêm voucher thành công | Sai mã hoặc giá trị |
| Kiểm tra trùng | Giải pháp 1 hoặc 2 | Các mã trùng và số lần xuất hiện | Lựa chọn không hợp lệ |
| Đo so sánh | Không nhập thêm | Bảng thời gian chạy | Không có |
| Thoát | Lựa chọn 5 | Kết thúc chương trình | Không có |

## 2. Luồng chương trình
- Khởi tạo danh sách voucher mẫu
- Hiển thị menu và nhập lựa chọn
- Kiểm tra dữ liệu và thực hiện chức năng
- Nếu nhập sai thì thông báo lỗi
- Quay lại menu cho đến khi người dùng chọn 5

## 3. Hai giải pháp tìm mã trùng

### Giải pháp 1
Dùng hai vòng lặp để đếm số lần xuất hiện của từng mã.
Nếu mã xuất hiện nhiều hơn 1 lần và chưa có trong kết quả thì thêm vào danh sách kết quả
Mã giả:
    Duyệt từng voucher:
        Đếm số lần xuất hiện của mã
        Nếu count > 1 và chưa có trong kết quả:
            Thêm vào kết quả
    Sắp xếp và trả về kết quả
Độ phức tạp: O(n²)

### Giải pháp 2
Sắp xếp danh sách mã để các mã giống nhau nằm cạnh nhau.
Sau đó duyệt và đếm số lần xuất hiện liên tiếp.
Mã giả:
    Sắp xếp danh sách mã
    Duyệt từng nhóm mã giống nhau:
        Đếm số lần xuất hiện
        Nếu count > 1:
            Thêm vào kết quả
    Trả về kết quả

Độ phức tạp: O(n log n)

Ví dụ: Cả hai giải pháp đều tìm được:
- LZ3M9P0B: 2 lần
- LZ8K2Q1A: 3 lần

## 4. So sánh
| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ | O(n²), chậm | O(n log n), nhanh hơn |
| Bộ nhớ phụ | O(n) trong trường hợp xấu nhất | O(n) |
| Độ dễ đọc | Dễ hiểu | Khó hơn một chút |
| Dễ bảo trì | Đơn giản | Cần chú ý chỉ số |
| Phù hợp 200.000 mã | Không | Có |

Phiên bản Python, máy đo: Python 3.13.13, MacBook Intel.

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 48.43 | 0.40 |
| 2.000 | 186.30 | 0.60 |
| 4.000 | 898.27 | 2.18 |

Lựa chọn và lý do:
Em chọn giải pháp 2 vì thời gian xử lý nhanh hơn, phù hợp với số lượng voucher lớn và không làm thay đổi danh sách ban đầu

