# Mô phỏng phỏng vấn: Thiết kế cấu trúc dữ liệu cho mạng xã hội

**Trạng thái:** đã giao đề bài. Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): interviewer chốt sẵn yêu cầu (mục 1) và ước lượng (mục 2). Đang ở bước 1 (A6, quan hệ giữa user): chờ ứng viên trình bày. Chưa xem lời giải trong `solutions/system_design/social_graph/README.md` (xem sau khi tự thiết kế xong).

Bài này giải theo các vấn đề nhỏ trong [breakdown/06-social-graph.md](breakdown/06-social-graph.md). Câu hỏi và tiêu chí "xong khi" của mỗi mã chung (A, B, D) nằm trong [breakdown/README.md](breakdown/README.md#danh-mục-vấn-đề-chung).

## Tiến độ

| Xong | # | Mã | Vấn đề | Mục ghi chép |
|---|---|---|---|---|
| [ ] | 1 | A6 | Quan hệ giữa user | [3](#3-thiết-kế-ứng-viên-trình-bày) |
| [ ] | 2 | S1 | Đường ngắn nhất trên một máy | |
| [ ] | 3 | A4 | Chia dữ liệu | |
| [ ] | 4 | S2 | Đường ngắn nhất khi đồ thị nằm trên nhiều máy (lõi) | |
| [ ] | 5 | B1 | Đường đọc nóng | |
| [ ] | 6 | B2 | Bộ nhớ có hạn (phụ) | |
| [ ] | 7 | D3 | Sẵn sàng cao | |
| [ ] | 8 | D5 | Giám sát (phụ) | |

## 1. Yêu cầu

Đề bài: thiết kế cấu trúc dữ liệu cho một mạng xã hội, phục vụ chức năng tìm đường ngắn nhất giữa hai người.

### Yêu cầu chức năng

- User tìm một người khác và thấy đường đi ngắn nhất (chuỗi bạn bè) từ mình tới người đó.
- Tính sẵn sàng cao.

### Yêu cầu phi chức năng

| Tiêu chí | Yêu cầu |
|---|---|
| Số user | 100 triệu |
| Số bạn mỗi user | Trung bình 50 |
| Lượt tìm | 1 tỷ/tháng |
| Phân bố lưu lượng | Không đều: có lượt tìm rất phổ biến, có lượt chỉ chạy một lần |
| Kích thước đồ thị | Không vừa một máy |
| Cạnh | Không có trọng số |

### Ràng buộc

- Dùng các hệ thống truyền thống. Không dùng giải pháp chuyên cho đồ thị như graph database (Neo4j) hay GraphQL.

### Yêu cầu đã chốt (interviewer chốt sẵn, bỏ qua bước làm rõ)

**Chức năng:**

| Tiêu chí | Yêu cầu |
|---|---|
| Quan hệ bạn bè | Hai chiều: A là bạn của B thì B là bạn của A |
| Kết quả tìm | Trả về **một** đường ngắn nhất bất kỳ (không cần tất cả), dạng danh sách user từ người tìm tới người được tìm, mỗi phần tử gồm `user_id` và tên |
| Không có đường nối | Trả về "không có đường nối" |
| Kết bạn / hủy bạn | Do service khác xử lý. Hệ thống này nhận các thay đổi đó để cập nhật dữ liệu đồ thị |

**Ngoài phạm vi:** gợi ý kết bạn, danh sách bạn chung, cài đặt quyền riêng tư (ẩn danh sách bạn), quản lý hồ sơ user, đăng nhập và xác thực, analytics.

**Phi chức năng:**

| Tiêu chí | Yêu cầu |
|---|---|
| Latency tìm đường | p99 dưới 1 giây, tính phía server |
| Tính sẵn sàng | 99,9% |
| Giờ cao điểm | Khoảng 3 lần trung bình. Tính tròn 30 ngày/tháng |
| Số bạn tối đa mỗi user | 5.000 |
| Kết bạn / hủy bạn | Khoảng 10 triệu lượt/ngày |
| Độ mới | Kết bạn / hủy bạn được phản ánh vào kết quả tìm trong vòng tối đa 10 phút |
| Tính nhất quán | Eventual consistency, trong giới hạn độ mới ở trên |

**Số liệu quan sát về dữ liệu và lưu lượng:**

| Tiêu chí | Số liệu |
|---|---|
| Khoảng cách giữa hai user | Khoảng 99% cặp user có đường nối thì nối nhau trong tối đa 6 bước. Trung bình khoảng 4 bước |
| User cô lập | Khoảng 5% user không có đường nối tới phần lớn mạng (ít bạn, nhóm nhỏ tách biệt) |
| Phân bố số bạn | Lệch: phần lớn user có dưới 100 bạn; khoảng 1% user có trên 1.000 bạn |
| Phân bố lượt tìm | Khoảng 20% lượt tìm là cặp (người tìm, người được tìm) đã được tìm trong 24 giờ trước. Người được tìm tập trung vào một nhóm nhỏ: 1% user được tìm nhiều nhất chiếm khoảng 30% lượt tìm |

## 2. Ước lượng (interviewer chốt sẵn, bỏ qua bước ước lượng)

Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Số phần tử trong các danh sách bạn | 5 tỷ | 100 triệu user × 50 bạn. Tương ứng 2,5 tỷ cặp bạn, vì mỗi quan hệ nằm trong danh sách của cả hai user |
| Dung lượng danh sách bạn (chỉ ID) | Khoảng 40 GB | 5 tỷ × 8 B |
| Dữ liệu user cần trả về (ID, tên) | Khoảng 6 GB | 100 triệu × khoảng 60 B |
| Lượt tìm/s | Trung bình 400, cao điểm 1.200 | 1 tỷ / 2,5 triệu giây |
| Lượt cập nhật quan hệ/s | Trung bình khoảng 115, cao điểm khoảng 350 | 10 triệu / 86.400 giây |

Con số thô ở trên vừa RAM một máy lớn. Đề vẫn giả định đồ thị **không vừa một máy** (dữ liệu thật kèm overhead và tăng trưởng); giữ nguyên giả định này.

## 3. Thiết kế (ứng viên trình bày)

(ghi theo từng bước trong bảng tiến độ)
