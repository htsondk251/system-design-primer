# Scale lên hàng triệu user (AWS): tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/scaling_aws/README.md](../../solutions/system_design/scaling_aws/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User gửi request đọc hoặc ghi. Hệ thống xử lý, lưu dữ liệu của user, rồi trả kết quả.
- Hệ thống phát triển dần từ 1 user lên hàng chục triệu user. Cách làm là lặp lại vòng: đo tải, tìm nút cổ chai, xử lý nút cổ chai, rồi đo lại.
- Tính sẵn sàng cao. Cần dữ liệu quan hệ. Lưu lượng không đều.
- Đích cuối: 10 triệu user, 1 tỷ lượt ghi/tháng, 100 tỷ lượt đọc/tháng, 1 KB mỗi lượt ghi.
- Không bắt buộc biết dịch vụ AWS cụ thể; các nguyên tắc áp dụng cho mọi hạ tầng.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Tỷ lệ đọc/ghi | 100:1, hệ thống đọc nhiều |
| Dữ liệu | Có quan hệ, cần database quan hệ |
| Latency | p99 dưới 200 ms, tính phía server |
| Tính sẵn sàng | 99,9% ở đích cuối |
| Cao điểm | Gấp 3 lần trung bình |

**Ước lượng (ở đích cuối)**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Dung lượng mới mỗi tháng | 1 TB | 1 KB × 1 tỷ lượt ghi |
| Dung lượng sau 3 năm | 36 TB | 1 TB × 36 tháng |
| Ghi/s | Trung bình 400, cao điểm 1.200 | 1 tỷ / 2,5 triệu giây |
| Đọc/s | Trung bình 40.000, cao điểm 120.000 | 100 tỷ / 2,5 triệu giây |

## Cách giải đề này

Đề này khác các đề còn lại: các vấn đề con là các **giai đoạn tăng trưởng**. Mỗi giai đoạn mô tả một triệu chứng, tức nút cổ chai mà phép đo đã chỉ ra. Ở mỗi giai đoạn, cần làm bốn việc:

1. Diễn đạt nút cổ chai bằng con số: thành phần nào, quá tải bao nhiêu.
2. Đưa ra thay đổi **nhỏ nhất** giải quyết được nút cổ chai đó, không làm trước cho giai đoạn sau.
3. Vẽ lại sơ đồ.
4. Ghi trade-off: tốn thêm gì, và vấn đề nào mới phát sinh.

Mỗi giai đoạn **xong khi** làm đủ bốn việc trên. Các mã chung ở cột cuối là những vấn đề có thể cần xem lại trong giai đoạn đó.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Triệu chứng hoặc ràng buộc | Vấn đề chung liên quan |
|---|---|---|---|---|---|
| [ ] | 1 | G0 | Khởi đầu: vài user | Mọi thứ chạy trên một máy. User phải vào được bằng tên miền, máy phải có địa chỉ cố định, và chỉ được mở những gì thật sự cần | A2, D4 |
| [ ] | 2 | G1 | Users+ | Database ngày càng chiếm nhiều CPU và RAM; nội dung của user lấp đầy ổ đĩa. Nâng cấp máy thì đắt, và không scale riêng được database và web server | A3, D2, D4 |
| [ ] | 3 | G2 | Users++ | Web server duy nhất bị nghẽn giờ cao điểm: phản hồi chậm, có lúc sập. Muốn tăng tính sẵn sàng và có dự phòng | D1, D2, D3 |
| [ ] | 4 | G3 | Users+++ | Tỷ lệ đọc/ghi là 100:1, database chậm vì quá nhiều lượt đọc | B1 |
| [ ] | 5 | G4 | Users++++ | Tải tăng mạnh trong giờ hành chính ở Mỹ và giảm hẳn ngoài giờ. Muốn giảm chi phí. Đội nhỏ, muốn tự động hóa vận hành | D1, D5 |
| [ ] | 6 | G5 | Users+++++ | Tiến tới đích cuối ở mục ước lượng; tiếp tục đo để tìm nút cổ chai mới | A4, C1, C2, B1 |
| [ ] | 7 | D5 | Đo lường và giám sát | Ở mỗi giai đoạn, đo cái gì để biết nút cổ chai nằm ở đâu? | |
| [ ] | 8 | D3 | Sẵn sàng cao | Rà lại toàn bộ sơ đồ cuối: còn điểm chết duy nhất nào không? | |

## Vấn đề riêng

G0–G5 là vấn đề riêng của đề này. Nên giải từng giai đoạn trong một buổi riêng, và không đọc trước triệu chứng của giai đoạn sau.
