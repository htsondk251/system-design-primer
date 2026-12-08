# Pastebin / Bit.ly: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/pastebin/README.md](../../solutions/system_design/pastebin/README.md); chỉ đọc Step 1. Bản yêu cầu đã chốt khi luyện nằm ở mục 1 của [practice/pastebin.md](../pastebin.md).

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User ẩn danh dán text vào và nhận về một link ngẫu nhiên. Ai có link đều xem được nội dung.
- Mặc định paste không hết hạn; user có thể đặt thời hạn. Hệ thống xóa paste đã hết hạn.
- Hệ thống thống kê lượt xem theo tháng; số liệu không cần thời gian thực.
- Tính sẵn sàng cao. Lưu lượng không đều. Mở link phải nhanh.
- 10 triệu user, 10 triệu lượt ghi/tháng, 100 triệu lượt đọc/tháng.
- Ngoài phạm vi: đăng ký và đăng nhập, sửa paste, đặt quyền xem, user tự đặt link.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

Chi tiết đầy đủ ở mục 1 của [practice/pastebin.md](../pastebin.md).

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Kích thước paste | Trung bình khoảng 1 KB, tối đa 10 MB |
| Hết hạn | Paste hết hạn không xem được nữa (trả 404), kể cả khi chưa bị dọn khỏi kho |
| Sửa, xóa | Không sửa, không xóa thủ công. Paste chỉ biến mất khi hết hạn |
| Tính nhất quán | Read-after-write: nhận link xong phải mở được ngay, không bị 404 |
| Latency | Đọc p99 dưới 100 ms, ghi p99 dưới 500 ms, tính phía server |
| Tính sẵn sàng | 99,9% |
| Cao điểm | Gấp 3 lần trung bình |
| Thời gian lưu | Hệ thống chạy ổn định trong 3 năm |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Kích thước một paste | Khoảng 1 KB | Nội dung trung bình 1 KB; metadata chỉ vài chục byte nên bỏ qua |
| Dung lượng mới mỗi tháng | Khoảng 10 GB | 1 KB × 10 triệu paste |
| Dung lượng sau 3 năm | Khoảng 360 GB | 10 GB × 36 tháng |
| Số paste sau 3 năm | 360 triệu | 10 triệu × 36 tháng |
| Ghi/s | Trung bình 4, cao điểm 12 | 10 triệu / 2,5 triệu giây |
| Đọc/s | Trung bình 40, cao điểm 120 | 100 triệu / 2,5 triệu giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | A1 | Sinh ID duy nhất | ID là phần cuối của link: phải ngắn, không đoán được, đủ cho số paste sau 3 năm, và không trùng |
| [ ] | 2 | A2 | Kho lưu trữ, schema, index | Truy vấn chính là tra cứu theo link; còn có truy vấn tìm các paste đã hết hạn |
| [ ] | 3 | A3 | Lưu nội dung lớn | Trung bình khoảng 1 KB, tối đa có thể tới 10 MB (theo bản luyện) |
| [ ] | 4 | B1 | Đường đọc nóng | Đọc gấp 10 lần ghi; mở link phải nhanh; paste vừa tạo phải mở được ngay |
| [ ] | 5 | A5 | Vòng đời dữ liệu | Paste hết hạn không được hiển thị, kể cả khi chưa được dọn; việc dọn không được ảnh hưởng đường đọc |
| [ ] | 6 | C4 | Đếm và tổng hợp | Lượt xem theo tháng, không cần thời gian thực |
| [ ] | 7 | D3 | Sẵn sàng cao | Mỗi thành phần của thiết kế chết thì việc tạo và xem paste bị ảnh hưởng thế nào? |
| [ ] | 8 | D4 | Chống lạm dụng (phụ) | User ẩn danh: spam, paste rất lớn, quét lần lượt các link |
| [ ] | 9 | D2 | Nội dung cho user ở xa (phụ) | Bản sao ở xa không được phục vụ paste đã hết hạn |
| [ ] | 10 | A4 | Chia dữ liệu (phụ) | Dùng số liệu ở mục ước lượng để quyết định có cần chia không |

## Vấn đề riêng

Không có. Đề này ghép hoàn toàn từ các vấn đề chung, nên phù hợp để luyện chúng lần đầu.

Biến thể Bit.ly giữ nguyên các bước trên, chỉ khác ở bước 3 và 4: hệ thống lưu URL gốc thay vì nội dung, và khi user mở link thì chuyển hướng sang URL gốc thay vì hiển thị nội dung.
