# Key-value cache cho kết quả query: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/query_cache/README.md](../../solutions/system_design/query_cache/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User gửi một truy vấn tìm kiếm. Nếu kết quả có sẵn (hit), trả về ngay. Nếu chưa có (miss), lấy kết quả từ hệ thống tìm kiếm phía sau rồi trả về.
- Hệ thống tìm kiếm phía sau đã có sẵn và trả về danh sách title và snippet. Đề không yêu cầu thiết kế nó.
- Tính sẵn sàng cao. Truy vấn phổ biến phải gần như luôn có sẵn. Tra cứu phải nhanh. Latency giữa các máy thấp.
- Bộ nhớ có hạn nhưng cần chứa được hàng triệu truy vấn. Phải quyết định khi nào một kết quả hết hạn hoặc được làm mới, và giữ hay bỏ kết quả nào.
- 10 triệu user, 10 tỷ truy vấn/tháng.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Độ cũ cho phép | Kết quả được phép cũ tối đa 1 giờ so với hệ thống tìm kiếm phía sau |
| Phân bố truy vấn | Lệch: khoảng 1 triệu truy vấn phổ biến nhất chiếm 50% lượt truy vấn; khoảng 30% lượt là truy vấn chỉ xuất hiện một lần |
| Latency | Khi hit: p99 dưới 10 ms, tính phía server. Hệ thống tìm kiếm phía sau: p99 khoảng 500 ms |
| Hệ thống tìm kiếm phía sau | Chịu được tối đa khoảng 3.000 request/s |
| Tính sẵn sàng | 99,9% |
| Cao điểm | Gấp 3 lần trung bình |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Kích thước một mục | Khoảng 270 B | Truy vấn 50 B + kết quả (title 20 B + snippet 200 B), theo cách tính của lời giải gốc |
| Dung lượng nếu lưu mọi truy vấn của một tháng | 2,7 TB | 270 B × 10 tỷ, nếu mọi truy vấn đều khác nhau |
| Request/s | Trung bình 4.000, cao điểm 12.000 | 10 tỷ / 2,5 triệu giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | B2 | Bộ nhớ có hạn (lõi) | Trước tiên giải trên một máy. Khóa là gì: hai truy vấn chỉ khác chữ hoa/thường hoặc khoảng trắng có tính là một không? Mỗi thao tác phải nhanh đến mức nào? |
| [ ] | 2 | A5 | Vòng đời dữ liệu | Kết quả trở nên cũ khi trang web thay đổi. Khi nào làm mới, và ai kích hoạt việc làm mới? |
| [ ] | 3 | A4 | Chia dữ liệu | Bộ nhớ của một máy không đủ. Mở rộng ra nhiều máy thế nào? Khi thêm máy, tỷ lệ hit giảm bao nhiêu? |
| [ ] | 4 | B1 | Đường đọc nóng | Một truy vấn cực phổ biến; nhiều request cùng miss một khóa vừa hết hạn |
| [ ] | 5 | D3 | Sẵn sàng cao | Một máy chứa dữ liệu chết: tải dồn về hệ thống tìm kiếm phía sau là bao nhiêu? |

## Vấn đề riêng

Không có. Bước 1 là phần trọng tâm của đề. Có thể luyện trước bước 1 bằng đề OOD "LRU cache" trong `solutions/object_oriented_design/lru_cache/`, nhưng chỉ nên mở lời giải sau khi đã tự làm.
