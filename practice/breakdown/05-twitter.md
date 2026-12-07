# Twitter timeline và search: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/twitter/README.md](../../solutions/system_design/twitter/README.md); chỉ đọc Step 1. Bản yêu cầu đã chốt khi luyện nằm ở mục 1 của [practice/twitter.md](../twitter.md).

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User đăng tweet. Hệ thống đẩy tweet tới follower, kèm push notification và email.
- User xem user timeline (hoạt động của một user) và home timeline (hoạt động của những người mình follow).
- User tìm kiếm theo từ khóa.
- Tính sẵn sàng cao. Đăng tweet phải nhanh. Phân phối tới follower phải nhanh, trừ khi người đăng có hàng triệu follower. Xem timeline và tìm kiếm phải nhanh.
- 100 triệu user hoạt động. 500 triệu tweet/ngày, mỗi tweet trung bình được phân phối tới 10 người. 250 tỷ lượt đọc/tháng. 10 tỷ lượt tìm kiếm/tháng.
- Ngoài phạm vi: firehose, lọc theo cài đặt hiển thị, analytics.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | Tweet mới phải xuất hiện trên home timeline sau bao lâu? Khi tìm kiếm, kết quả sắp theo gì? |
| [ ] | 2 | K2 | Ước lượng | Tweet/s, lượt phân phối/s, lượt đọc/s, lượt tìm kiếm/s; dung lượng sau 3 năm, có tính media |
| [ ] | 3 | K3 | API và sơ đồ khung | Đăng tweet, home timeline, user timeline, tìm kiếm |
| [ ] | 4 | A2 | Kho lưu trữ, schema, index | Tweet và user. Truy vấn tweet theo id, và truy vấn tweet của một user theo thời gian |
| [ ] | 5 | A1 | Sinh ID duy nhất | 6.000 tweet/s, sinh trên nhiều máy; timeline cần sắp theo thời gian |
| [ ] | 6 | A6 | Quan hệ giữa user | Follow có hướng; trung bình 10 follower, nhưng có user hàng triệu follower |
| [ ] | 7 | C1 | Việc chậm không chặn request | Đăng tweet phải nhanh: việc nào bắt buộc xong trước khi trả lời user? |
| [ ] | 8 | C6 | Phân phối tới nhiều người nhận (lõi) | 60.000 lượt phân phối/s; người đăng có hàng triệu follower; follower lâu không hoạt động |
| [ ] | 9 | B2 | Bộ nhớ có hạn | Bao nhiêu home timeline cần giữ trong bộ nhớ? Mỗi timeline giữ bao nhiêu tweet? |
| [ ] | 10 | B3 | Phân trang theo thời gian | Cả home timeline lẫn user timeline. Tweet mới chen vào đầu trong lúc user đang cuộn |
| [ ] | 11 | B1 | Đường đọc nóng | 100.000 lượt đọc/s; tweet đang viral; dữ liệu của user có hàng triệu follower |
| [ ] | 12 | A3 | Lưu nội dung lớn | Media trung bình 10 KB mỗi tweet; tổng 5,4 PB sau 3 năm |
| [ ] | 13 | D2 | Media cho user ở xa (phụ) | |
| [ ] | 14 | B4 | Tìm kiếm theo từ khóa | 4.000 lượt tìm kiếm/s; mỗi ngày thêm 500 triệu tweet; tweet mới phải tìm thấy được sau bao lâu? |
| [ ] | 15 | C7 | Gửi thông báo | Push và email. Ai nhận được? Người đăng có hàng triệu follower; user có nhiều thiết bị |
| [ ] | 16 | C2 | Chịu tải ghi cao | 6.000 tweet/s cộng thêm tải phân phối; tải đột biến khi có sự kiện lớn |
| [ ] | 17 | A4 | Chia dữ liệu | Tweet, timeline và dữ liệu tìm kiếm: mỗi loại chia theo khóa nào? |
| [ ] | 18 | C4 | Đếm (phụ) | Số follower và following, nếu có hiển thị |
| [ ] | 19 | A5 | Vòng đời dữ liệu (phụ) | Tweet cũ hiếm khi được đọc |
| [ ] | 20 | D3 | Sẵn sàng cao | |
| [ ] | 21 | D4 | Chống lạm dụng (phụ) | Bot đăng tweet hàng loạt |
| [ ] | 22 | D5 | Giám sát (phụ) | Làm sao biết thời gian từ lúc đăng tới lúc hiện trên timeline đang tăng? |
| [ ] | 23 | K4 | Ghép và rà soát | |

## Vấn đề riêng

Không có. Đề dài vì có tới ba chức năng lớn: đăng và phân phối, timeline, tìm kiếm. Nếu ngợp, có thể giải theo ba buổi:

- **Buổi 1 (đăng và phân phối):** các bước 1–8.
- **Buổi 2 (đọc timeline):** các bước 9–13.
- **Buổi 3 (tìm kiếm, thông báo, scale):** các bước 14–23.

Đề "Facebook news feed" dùng lại bước 1–13; đề "Facebook search" dùng lại bước 14.
