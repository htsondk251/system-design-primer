# Pastebin / Bit.ly: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/pastebin/README.md](../../solutions/system_design/pastebin/README.md); chỉ đọc Step 1. Bản yêu cầu đã chốt khi luyện nằm ở mục 1 của [practice/pastebin.md](../pastebin.md).

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User ẩn danh dán text vào và nhận về một link ngẫu nhiên. Ai có link đều xem được nội dung.
- Mặc định paste không hết hạn; user có thể đặt thời hạn. Hệ thống xóa paste đã hết hạn.
- Hệ thống thống kê lượt xem theo tháng; số liệu không cần thời gian thực.
- Tính sẵn sàng cao. Lưu lượng không đều. Mở link phải nhanh.
- 10 triệu user, 10 triệu lượt ghi/tháng, 100 triệu lượt đọc/tháng.
- Ngoài phạm vi: đăng ký và đăng nhập, sửa paste, đặt quyền xem, user tự đặt link.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | Chốt kích thước paste tối đa, hành vi khi hết hạn, và có cần "tạo xong mở được ngay" không |
| [ ] | 2 | K2 | Ước lượng | Số paste và dung lượng sau 3 năm; lượt đọc/s và ghi/s, trung bình và cao điểm |
| [ ] | 3 | K3 | API và sơ đồ khung | Tạo paste, xem paste, và đường đi của dữ liệu thống kê |
| [ ] | 4 | A1 | Sinh ID duy nhất | ID là phần cuối của link: phải ngắn, không đoán được, đủ cho số paste sau 3 năm, và không trùng |
| [ ] | 5 | A2 | Kho lưu trữ, schema, index | Truy vấn chính là tra cứu theo link; còn có truy vấn tìm các paste đã hết hạn |
| [ ] | 6 | A3 | Lưu nội dung lớn | Trung bình khoảng 1 KB, tối đa có thể tới 10 MB (theo bản luyện) |
| [ ] | 7 | B1 | Đường đọc nóng | Đọc gấp 10 lần ghi; mở link phải nhanh; paste vừa tạo phải mở được ngay |
| [ ] | 8 | A5 | Vòng đời dữ liệu | Paste hết hạn không được hiển thị, kể cả khi chưa được dọn; việc dọn không được ảnh hưởng đường đọc |
| [ ] | 9 | C4 | Đếm và tổng hợp | Lượt xem theo tháng, không cần thời gian thực |
| [ ] | 10 | D3 | Sẵn sàng cao | Mỗi thành phần ở K3 chết thì việc tạo và xem paste bị ảnh hưởng thế nào? |
| [ ] | 11 | D4 | Chống lạm dụng (phụ) | User ẩn danh: spam, paste rất lớn, quét lần lượt các link |
| [ ] | 12 | D2 | Nội dung cho user ở xa (phụ) | Bản sao ở xa không được phục vụ paste đã hết hạn |
| [ ] | 13 | A4 | Chia dữ liệu (phụ) | Dùng số liệu K2 để quyết định có cần chia không |
| [ ] | 14 | K4 | Ghép và rà soát | |

## Vấn đề riêng

Không có. Đề này ghép hoàn toàn từ các vấn đề chung, nên phù hợp để luyện chúng lần đầu.

Biến thể Bit.ly giữ nguyên các bước trên, chỉ khác ở bước 6 và 7: hệ thống lưu URL gốc thay vì nội dung, và khi user mở link thì chuyển hướng sang URL gốc thay vì hiển thị nội dung.
