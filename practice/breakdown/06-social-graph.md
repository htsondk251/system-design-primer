# Cấu trúc dữ liệu mạng xã hội: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/social_graph/README.md](../../solutions/system_design/social_graph/README.md); chỉ đọc Step 1.

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User tìm một người khác và thấy đường đi ngắn nhất (chuỗi bạn bè) tới người đó.
- Tính sẵn sàng cao. Lưu lượng không đều: có những lượt tìm rất phổ biến, có những lượt chỉ chạy một lần.
- Dữ liệu đồ thị không vừa một máy. Cạnh không có trọng số.
- 100 triệu user, trung bình 50 bạn mỗi user, 1 tỷ lượt tìm/tháng.
- Không dùng giải pháp chuyên cho đồ thị như graph database.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | Quan hệ bạn bè có hai chiều không? Trả về một đường hay tất cả đường ngắn nhất? Nếu không có đường thì trả gì? |
| [ ] | 2 | K2 | Ước lượng | Số quan hệ; dung lượng để lưu toàn bộ đồ thị; lượt tìm/s |
| [ ] | 3 | K3 | API và sơ đồ khung | API tìm đường giữa hai user |
| [ ] | 4 | A6 | Quan hệ giữa user | Vô hướng, trung bình 50 bạn. Truy vấn chính: lấy danh sách bạn của một user |
| [ ] | 5 | S1 | Đường ngắn nhất trên một máy | Vấn đề riêng, xem bên dưới |
| [ ] | 6 | A4 | Chia dữ liệu | Đồ thị không vừa một máy. Chia user theo khóa nào? Làm sao biết user X nằm trên máy nào? |
| [ ] | 7 | S2 | Đường ngắn nhất khi đồ thị nằm trên nhiều máy (lõi) | Vấn đề riêng, xem bên dưới |
| [ ] | 8 | B1 | Đường đọc nóng | Có những cặp được tìm rất thường xuyên. Kết quả tìm được phép cũ bao lâu khi quan hệ bạn bè thay đổi? |
| [ ] | 9 | B2 | Bộ nhớ có hạn (phụ) | Trong một lần tìm, phải giữ bao nhiêu trạng thái trong bộ nhớ? |
| [ ] | 10 | D3 | Sẵn sàng cao | Một máy chứa đồ thị chết thì các lượt tìm đi qua phần đồ thị đó ra sao? |
| [ ] | 11 | D5 | Giám sát (phụ) | Những lượt tìm nào chậm, và vì sao? |
| [ ] | 12 | K4 | Ghép và rà soát | |

## Vấn đề riêng

### S1. Đường ngắn nhất trên một máy

Tạm giả định toàn bộ đồ thị nằm trên một máy.

- Tìm đường ngắn nhất giữa hai user thế nào?
- Độ phức tạp thời gian và bộ nhớ là bao nhiêu, theo số user và số bạn trung bình?
- Theo ước lượng, một lần tìm phải duyệt bao nhiêu user trong trường hợp xấu?

**Xong khi:** có thuật toán, độ phức tạp, và ước lượng số user phải duyệt với số liệu của đề.

### S2. Đường ngắn nhất khi đồ thị nằm trên nhiều máy

Dùng kết quả của S1 và A4.

- Một lần tìm phải gọi qua mạng bao nhiêu lần? Ước lượng latency của một lần tìm.
- Có thể giảm số lần gọi qua mạng bằng cách nào?
- Hai user không có đường nối thì khi nào dừng tìm?
- User có rất nhiều bạn thì sao?

**Xong khi:** có luồng tìm kiếm qua nhiều máy, số lần gọi mạng và latency ước lượng, và điều kiện dừng.
