# Mint.com: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/mint/README.md](../../solutions/system_design/mint/README.md); chỉ đọc Step 1.

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User kết nối tài khoản tài chính của mình (ngân hàng, thẻ tín dụng).
- Hệ thống lấy giao dịch từ các tài khoản đó mỗi ngày, rồi phân loại từng giao dịch vào một danh mục. User có thể tự đổi danh mục của giao dịch, và hệ thống không tự phân loại lại sau đó. Hệ thống phân tích chi tiêu hằng tháng theo danh mục.
- Hệ thống đề xuất ngân sách; user cũng có thể tự đặt ngân sách. Hệ thống gửi thông báo khi chi tiêu sắp chạm hoặc vượt ngân sách.
- Tính sẵn sàng cao. Việc tự động cập nhật hằng ngày chỉ áp dụng cho user hoạt động trong 30 ngày gần nhất. Thêm hoặc bớt tài khoản hiếm khi xảy ra. Thông báo ngân sách không cần gửi ngay.
- 10 triệu user, mỗi user 10 danh mục ngân sách, 50.000 seller (dùng để phân loại), 30 triệu tài khoản, 5 tỷ giao dịch/tháng, 500 triệu lượt đọc/tháng. Ghi gấp 10 lần đọc.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | "Sắp chạm ngân sách" nghĩa là bao nhiêu phần trăm? Một giao dịch có thể bị ngân hàng sửa hoặc hủy sau đó không? |
| [ ] | 2 | K2 | Ước lượng | Kích thước một giao dịch; dung lượng sau 3 năm; giao dịch/s và lượt đọc/s; số tài khoản phải cập nhật mỗi ngày |
| [ ] | 3 | K3 | API và sơ đồ khung | Kết nối tài khoản, xem giao dịch, sửa danh mục, xem và đặt ngân sách |
| [ ] | 4 | A2 | Kho lưu trữ, schema, index | Tài khoản, giao dịch, danh mục, ngân sách |
| [ ] | 5 | M1 | Kết nối tài khoản và bảo vệ thông tin đăng nhập | Vấn đề riêng, xem bên dưới |
| [ ] | 6 | C8 | Hệ thống bên ngoài (lõi) | Ngân hàng chậm, lỗi, hoặc giới hạn số request; 30 triệu tài khoản, nhưng mỗi ngày chỉ cập nhật tài khoản của user đã hoạt động trong 30 ngày qua |
| [ ] | 7 | C1 | Việc chậm không chặn request | User vừa kết nối tài khoản thì bao lâu sau thấy giao dịch? |
| [ ] | 8 | C3 | Chống trùng lặp | Lần lấy giao dịch hôm sau có thể trả lại giao dịch đã lấy hôm trước |
| [ ] | 9 | M2 | Phân loại giao dịch | Vấn đề riêng, xem bên dưới |
| [ ] | 10 | C4 | Đếm và tổng hợp | Chi tiêu theo tháng và theo danh mục. Khi user đổi danh mục, tổng phải thay đổi theo |
| [ ] | 11 | M3 | Đề xuất ngân sách và phát hiện sắp vượt | Vấn đề riêng, xem bên dưới |
| [ ] | 12 | C7 | Gửi thông báo | Không cần gửi ngay; không gửi cùng một cảnh báo nhiều lần |
| [ ] | 13 | C2 | Chịu tải ghi cao | Trung bình 2.000 giao dịch/s, nhưng tải có dồn vào một giờ nhất định trong ngày không? |
| [ ] | 14 | A4 | Chia dữ liệu | Dữ liệu giao dịch sau 3 năm |
| [ ] | 15 | A5 | Vòng đời dữ liệu | Giao dịch cũ ít được xem; user không còn hoạt động |
| [ ] | 16 | B3 | Phân trang (phụ) | Danh sách giao dịch của user |
| [ ] | 17 | D3 | Sẵn sàng cao | Lần cập nhật hằng ngày bị lỗi giữa chừng |
| [ ] | 18 | D5 | Giám sát (phụ) | Làm sao biết có ngân hàng nào đang liên tục lỗi? |
| [ ] | 19 | K4 | Ghép và rà soát | |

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
