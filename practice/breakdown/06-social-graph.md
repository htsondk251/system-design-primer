# Cấu trúc dữ liệu mạng xã hội: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/social_graph/README.md](../../solutions/system_design/social_graph/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User tìm một người khác và thấy đường đi ngắn nhất (chuỗi bạn bè) tới người đó.
- Tính sẵn sàng cao. Lưu lượng không đều: có những lượt tìm rất phổ biến, có những lượt chỉ chạy một lần.
- Dữ liệu đồ thị không vừa một máy. Cạnh không có trọng số.
- 100 triệu user, trung bình 50 bạn mỗi user, 1 tỷ lượt tìm/tháng.
- Không dùng giải pháp chuyên cho đồ thị như graph database.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

Bản đang luyện nằm ở [practice/social_graph.md](../social_graph.md).

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Quan hệ bạn bè | Hai chiều: A là bạn của B thì B là bạn của A |
| Kết quả tìm | **Một** đường ngắn nhất bất kỳ, dạng danh sách user từ người tìm tới người được tìm; mỗi phần tử gồm `user_id` và tên |
| Không có đường nối | Trả về "không có đường nối" |
| Kết bạn, hủy bạn | Do service khác xử lý. Hệ thống này nhận các thay đổi đó để cập nhật đồ thị |
| Sự kiện kết bạn, hủy bạn | Gửi sang qua message queue, giao ít nhất một lần (có thể lặp), không đảm bảo thứ tự |
| Ngoài phạm vi | Gợi ý kết bạn, danh sách bạn chung, quyền riêng tư, quản lý hồ sơ, đăng nhập, analytics |
| Latency tìm đường | p99 dưới 1 giây, tính phía server |
| Tính sẵn sàng | 99,9% |
| Cao điểm | Gấp 3 lần trung bình |
| Số bạn tối đa | 5.000 mỗi user |
| Độ mới | Kết bạn, hủy bạn phản ánh vào kết quả tìm trong vòng tối đa 10 phút (eventual consistency), như nhau cho cả hai phía |

**Số liệu quan sát về dữ liệu và lưu lượng**

| Tiêu chí | Số liệu |
|---|---|
| Khoảng cách giữa hai user | Khoảng 99% cặp user có đường nối thì nối nhau trong tối đa 6 bước. Trung bình khoảng 4 bước |
| User cô lập | Khoảng 5% user không có đường nối tới phần lớn mạng |
| Phân bố số bạn | Lệch: phần lớn user có dưới 100 bạn; khoảng 1% user có trên 1.000 bạn |
| Phân bố lượt tìm | Khoảng 20% lượt tìm là cặp (người tìm, người được tìm) đã được tìm trong 24 giờ trước. 1% user được tìm nhiều nhất chiếm khoảng 30% lượt tìm |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Số phần tử trong các danh sách bạn | 5 tỷ | 100 triệu user × 50 bạn. Tương ứng 2,5 tỷ cặp bạn, vì mỗi quan hệ nằm trong danh sách của cả hai user |
| Dung lượng danh sách bạn (chỉ ID) | Khoảng 40 GB | 5 tỷ × 8 B |
| Dữ liệu user cần trả về (ID, tên) | Khoảng 6 GB | 100 triệu × khoảng 60 B |
| Lượt tìm/s | Trung bình 400, cao điểm 1.200 | 1 tỷ / 2,5 triệu giây |
| Lượt cập nhật quan hệ/s | Trung bình khoảng 115, cao điểm khoảng 350 | 10 triệu / 86.400 giây |

Con số thô ở trên vừa RAM một máy lớn. Đề vẫn giả định đồ thị **không vừa một máy** (dữ liệu thật kèm overhead và tăng trưởng); giữ nguyên giả định này.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | A6 | Quan hệ giữa user | Vô hướng, trung bình 50 bạn. Truy vấn chính: lấy danh sách bạn của một user |
| [ ] | 2 | S1 | Đường ngắn nhất trên một máy | Vấn đề riêng, xem bên dưới |
| [ ] | 3 | A4 | Chia dữ liệu | Đồ thị không vừa một máy. Chia user theo khóa nào? Làm sao biết user X nằm trên máy nào? |
| [ ] | 4 | S2 | Đường ngắn nhất khi đồ thị nằm trên nhiều máy (lõi) | Vấn đề riêng, xem bên dưới |
| [ ] | 5 | B1 | Đường đọc nóng | Có những cặp được tìm rất thường xuyên. Kết quả được phép cũ tối đa 10 phút khi quan hệ bạn bè thay đổi |
| [ ] | 6 | B2 | Bộ nhớ có hạn (phụ) | Trong một lần tìm, phải giữ bao nhiêu trạng thái trong bộ nhớ? |
| [ ] | 7 | D3 | Sẵn sàng cao | Một máy chứa đồ thị chết thì các lượt tìm đi qua phần đồ thị đó ra sao? |
| [ ] | 8 | D5 | Giám sát (phụ) | Những lượt tìm nào chậm, và vì sao? |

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
