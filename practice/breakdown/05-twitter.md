# Twitter timeline và search: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/twitter/README.md](../../solutions/system_design/twitter/README.md); chỉ đọc Step 1. Bản yêu cầu đã chốt khi luyện nằm ở mục 1 của [practice/twitter.md](../twitter.md).

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User đăng tweet. Hệ thống đẩy tweet tới follower, kèm push notification và email.
- User xem user timeline (hoạt động của một user) và home timeline (hoạt động của những người mình follow).
- User tìm kiếm theo từ khóa.
- Tính sẵn sàng cao. Đăng tweet phải nhanh. Phân phối tới follower phải nhanh, trừ khi người đăng có hàng triệu follower. Xem timeline và tìm kiếm phải nhanh.
- 100 triệu user hoạt động. 500 triệu tweet/ngày, mỗi tweet trung bình được phân phối tới 10 người. 250 tỷ lượt đọc/tháng. 10 tỷ lượt tìm kiếm/tháng.
- Ngoài phạm vi: firehose, lọc theo cài đặt hiển thị, analytics.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

Chi tiết đầy đủ ở mục 1 của [practice/twitter.md](../twitter.md).

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Home timeline | Tweet mới hiện trên home timeline của follower trễ vài giây là được. Tác giả phải thấy tweet của mình ngay (read-your-writes) |
| Tìm kiếm | Chỉ tìm tweet, không tìm user. Kết quả sắp theo thời gian, mới nhất trước. Tweet mới phải tìm thấy được sau tối đa 1 phút |
| Latency | Timeline p99 dưới 200 ms. Tìm kiếm p99 dưới 500 ms. Đăng tweet p99 dưới 500 ms, chỉ tính đến lúc lưu tweet xong |
| Tính nhất quán | Eventual consistency, trong giới hạn độ trễ ở trên |
| Tính sẵn sàng | Cao. Khi lỗi, thà trả timeline cũ còn hơn không trả gì |
| Cao điểm | Gấp 5 lần trung bình |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Kích thước một tweet | Khoảng 10 KB | `tweet_id` 8 B + `user_id` 32 B + text 140 B + media trung bình 10 KB |
| Dung lượng mới mỗi tháng | 150 TB | 10 KB × 500 triệu tweet × 30 ngày |
| Dung lượng sau 3 năm | 5,4 PB | 150 TB × 36 tháng |
| Tweet/s | Trung bình 6.000, cao điểm 30.000 | 15 tỷ tweet/tháng |
| Lượt phân phối/s | Trung bình 60.000, cao điểm 300.000 | 150 tỷ lượt/tháng (15 tỷ × 10) |
| Đọc/s | Trung bình 100.000, cao điểm 500.000 | 250 tỷ / 2,5 triệu giây |
| Tìm kiếm/s | Trung bình 4.000, cao điểm 20.000 | 10 tỷ / 2,5 triệu giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | A2 | Kho lưu trữ, schema, index | Tweet và user. Truy vấn tweet theo id, và truy vấn tweet của một user theo thời gian |
| [ ] | 2 | A1 | Sinh ID duy nhất | 6.000 tweet/s, sinh trên nhiều máy; timeline cần sắp theo thời gian |
| [ ] | 3 | A6 | Quan hệ giữa user | Follow có hướng; trung bình 10 follower, nhưng có user hàng triệu follower |
| [ ] | 4 | C1 | Việc chậm không chặn request | Đăng tweet phải nhanh: việc nào bắt buộc xong trước khi trả lời user? |
| [ ] | 5 | C6 | Phân phối tới nhiều người nhận (lõi) | 60.000 lượt phân phối/s; người đăng có hàng triệu follower; follower lâu không hoạt động |
| [ ] | 6 | B2 | Bộ nhớ có hạn | Bao nhiêu home timeline cần giữ trong bộ nhớ? Mỗi timeline giữ bao nhiêu tweet? |
| [ ] | 7 | B3 | Phân trang theo thời gian | Cả home timeline lẫn user timeline. Tweet mới chen vào đầu trong lúc user đang cuộn |
| [ ] | 8 | B1 | Đường đọc nóng | 100.000 lượt đọc/s; tweet đang viral; dữ liệu của user có hàng triệu follower |
| [ ] | 9 | A3 | Lưu nội dung lớn | Media trung bình 10 KB mỗi tweet; tổng 5,4 PB sau 3 năm |
| [ ] | 10 | D2 | Media cho user ở xa (phụ) | |
| [ ] | 11 | B4 | Tìm kiếm theo từ khóa | 4.000 lượt tìm kiếm/s; mỗi ngày thêm 500 triệu tweet; tweet mới phải tìm thấy được sau tối đa 1 phút |
| [ ] | 12 | C7 | Gửi thông báo | Push và email. Ai nhận được? Người đăng có hàng triệu follower; user có nhiều thiết bị |
| [ ] | 13 | C2 | Chịu tải ghi cao | 6.000 tweet/s cộng thêm tải phân phối; tải đột biến khi có sự kiện lớn |
| [ ] | 14 | A4 | Chia dữ liệu | Tweet, timeline và dữ liệu tìm kiếm: mỗi loại chia theo khóa nào? |
| [ ] | 15 | C4 | Đếm (phụ) | Số follower và following, nếu có hiển thị |
| [ ] | 16 | A5 | Vòng đời dữ liệu (phụ) | Tweet cũ hiếm khi được đọc |
| [ ] | 17 | D3 | Sẵn sàng cao | |
| [ ] | 18 | D4 | Chống lạm dụng (phụ) | Bot đăng tweet hàng loạt |
| [ ] | 19 | D5 | Giám sát (phụ) | Làm sao biết thời gian từ lúc đăng tới lúc hiện trên timeline đang tăng? |

## Vấn đề riêng

Không có. Đề dài vì có tới ba chức năng lớn: đăng và phân phối, timeline, tìm kiếm. Nếu ngợp, có thể giải theo ba buổi:

- **Buổi 1 (đăng và phân phối):** các bước 1–5.
- **Buổi 2 (đọc timeline):** các bước 6–10.
- **Buổi 3 (tìm kiếm, thông báo, scale):** các bước 11–20.

Đề "Facebook news feed" dùng lại bước 1–10; đề "Facebook search" dùng lại bước 11.
