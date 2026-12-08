# Mint.com: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/mint/README.md](../../solutions/system_design/mint/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User kết nối tài khoản tài chính của mình (ngân hàng, thẻ tín dụng).
- Hệ thống lấy giao dịch từ các tài khoản đó mỗi ngày, rồi phân loại từng giao dịch vào một danh mục. User có thể tự đổi danh mục của giao dịch, và hệ thống không tự phân loại lại sau đó. Hệ thống phân tích chi tiêu hằng tháng theo danh mục.
- Hệ thống đề xuất ngân sách; user cũng có thể tự đặt ngân sách. Hệ thống gửi thông báo khi chi tiêu sắp chạm hoặc vượt ngân sách.
- Tính sẵn sàng cao. Việc tự động cập nhật hằng ngày chỉ áp dụng cho user hoạt động trong 30 ngày gần nhất. Thêm hoặc bớt tài khoản hiếm khi xảy ra. Thông báo ngân sách không cần gửi ngay.
- 10 triệu user, mỗi user 10 danh mục ngân sách, 50.000 seller (dùng để phân loại), 30 triệu tài khoản, 5 tỷ giao dịch/tháng, 500 triệu lượt đọc/tháng. Ghi gấp 10 lần đọc.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| "Sắp chạm ngân sách" | Chi tiêu trong tháng của danh mục đạt 80% ngân sách. Gửi thêm một cảnh báo khi vượt 100% |
| Giao dịch bị sửa, hủy | Có. Giao dịch ở trạng thái "đang chờ" có thể đổi số tiền hoặc bị hủy trong vòng 7 ngày, sau đó chuyển sang "đã ghi sổ" và không đổi nữa |
| Thông báo ngân sách | Gửi trong vòng 24 giờ kể từ khi giao dịch được nhập |
| User hoạt động | Khoảng 50% user (5 triệu) hoạt động trong 30 ngày gần nhất, tương ứng khoảng 15 triệu tài khoản phải cập nhật mỗi ngày |
| Latency xem dữ liệu | p99 dưới 300 ms, tính phía server |
| Tính sẵn sàng | 99,9% |
| Cao điểm (đọc) | Gấp 3 lần trung bình |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Kích thước một giao dịch | Khoảng 50 B | `user_id` 8 B + thời điểm 5 B + seller 32 B + số tiền 5 B |
| Dung lượng mới mỗi tháng | 250 GB | 50 B × 5 tỷ giao dịch |
| Dung lượng sau 3 năm | 9 TB | 250 GB × 36 tháng |
| Giao dịch/s | Trung bình 2.000 | 5 tỷ / 2,5 triệu giây |
| Đọc/s | Trung bình 200, cao điểm 600 | 500 triệu / 2,5 triệu giây |
| Tài khoản cập nhật mỗi ngày | 15 triệu, khoảng 175/s nếu rải đều trong ngày | 15 triệu / 86.400 giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | A2 | Kho lưu trữ, schema, index | Tài khoản, giao dịch, danh mục, ngân sách |
| [ ] | 2 | M1 | Kết nối tài khoản và bảo vệ thông tin đăng nhập | Vấn đề riêng, xem bên dưới |
| [ ] | 3 | C8 | Hệ thống bên ngoài (lõi) | Ngân hàng chậm, lỗi, hoặc giới hạn số request; 30 triệu tài khoản, nhưng mỗi ngày chỉ cập nhật tài khoản của user đã hoạt động trong 30 ngày qua |
| [ ] | 4 | C1 | Việc chậm không chặn request | User vừa kết nối tài khoản thì bao lâu sau thấy giao dịch? |
| [ ] | 5 | C3 | Chống trùng lặp | Lần lấy giao dịch hôm sau có thể trả lại giao dịch đã lấy hôm trước |
| [ ] | 6 | M2 | Phân loại giao dịch | Vấn đề riêng, xem bên dưới |
| [ ] | 7 | C4 | Đếm và tổng hợp | Chi tiêu theo tháng và theo danh mục. Khi user đổi danh mục, tổng phải thay đổi theo |
| [ ] | 8 | M3 | Đề xuất ngân sách và phát hiện sắp vượt | Vấn đề riêng, xem bên dưới |
| [ ] | 9 | C7 | Gửi thông báo | Không cần gửi ngay; không gửi cùng một cảnh báo nhiều lần |
| [ ] | 10 | C2 | Chịu tải ghi cao | Trung bình 2.000 giao dịch/s, nhưng tải có dồn vào một giờ nhất định trong ngày không? |
| [ ] | 11 | A4 | Chia dữ liệu | Dữ liệu giao dịch sau 3 năm |
| [ ] | 12 | A5 | Vòng đời dữ liệu | Giao dịch cũ ít được xem; user không còn hoạt động |
| [ ] | 13 | B3 | Phân trang (phụ) | Danh sách giao dịch của user |
| [ ] | 14 | D3 | Sẵn sàng cao | Lần cập nhật hằng ngày bị lỗi giữa chừng |
| [ ] | 15 | D5 | Giám sát (phụ) | Làm sao biết có ngân hàng nào đang liên tục lỗi? |

## Vấn đề riêng

### M1. Kết nối tài khoản và bảo vệ thông tin đăng nhập

Để lấy giao dịch, hệ thống phải giữ thông tin đăng nhập ngân hàng của user.

- Thông tin này được lưu ở đâu, và ai hoặc thành phần nào được phép đọc nó?
- Nếu database bị lộ thì kẻ tấn công lấy được gì?
- Khi user đổi mật khẩu ngân hàng, hoặc ngân hàng thu hồi quyền truy cập, thì sao?

**Xong khi:** có luồng kết nối tài khoản, cách lưu và giới hạn quyền đọc thông tin đăng nhập, và cách xử lý khi thông tin hết hiệu lực. Có thể dùng D4 làm khung.

### M2. Phân loại giao dịch

- Dựa vào thông tin nào của giao dịch để chọn danh mục? (Đề cho sẵn 50.000 seller.)
- Seller mới, chưa biết thuộc danh mục nào, thì sao?
- User đã tự đổi danh mục thì lần nhập hoặc lần phân loại sau không được ghi đè. Bảo đảm điều đó thế nào?
- Việc phân loại tốn bao nhiêu thời gian, ở tốc độ 2.000 giao dịch/s?

**Xong khi:** có nguồn dữ liệu để phân loại, luồng phân loại, cách xử lý seller lạ, và quy tắc ưu tiên lựa chọn của user.

### M3. Đề xuất ngân sách và phát hiện sắp vượt

- Ngân sách đề xuất được tính từ dữ liệu nào, và bao lâu tính lại một lần?
- Kiểm tra "sắp vượt" vào lúc nào: sau mỗi giao dịch, hay theo chu kỳ? Mỗi cách tốn bao nhiêu với 100 triệu mục ngân sách?
- User tự đặt ngân sách thì đề xuất xử lý thế nào?

**Xong khi:** có cách tính đề xuất, thời điểm và chi phí kiểm tra vượt ngân sách, và cách nối sang C7.
