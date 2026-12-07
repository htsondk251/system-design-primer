# Key-value cache cho kết quả query: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/query_cache/README.md](../../solutions/system_design/query_cache/README.md); chỉ đọc Step 1.

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- User gửi một truy vấn tìm kiếm. Nếu kết quả có sẵn (hit), trả về ngay. Nếu chưa có (miss), lấy kết quả từ hệ thống tìm kiếm phía sau rồi trả về.
- Hệ thống tìm kiếm phía sau đã có sẵn và trả về danh sách title và snippet. Đề không yêu cầu thiết kế nó.
- Tính sẵn sàng cao. Truy vấn phổ biến phải gần như luôn có sẵn. Tra cứu phải nhanh. Latency giữa các máy thấp.
- Bộ nhớ có hạn nhưng cần chứa được hàng triệu truy vấn. Phải quyết định khi nào một kết quả hết hạn hoặc được làm mới, và giữ hay bỏ kết quả nào.
- 10 triệu user, 10 tỷ truy vấn/tháng.

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | Kết quả được phép cũ bao lâu? Phân bố truy vấn lệch đến mức nào? |
| [ ] | 2 | K2 | Ước lượng | Kích thước một mục; dung lượng nếu lưu toàn bộ truy vấn của một tháng; số request/s |
| [ ] | 3 | K3 | API và sơ đồ khung | Luồng hit và luồng miss: request đi qua những khối nào? |
| [ ] | 4 | B2 | Bộ nhớ có hạn (lõi) | Trước tiên giải trên một máy. Khóa là gì: hai truy vấn chỉ khác chữ hoa/thường hoặc khoảng trắng có tính là một không? Mỗi thao tác phải nhanh đến mức nào? |
| [ ] | 5 | A5 | Vòng đời dữ liệu | Kết quả trở nên cũ khi trang web thay đổi. Khi nào làm mới, và ai kích hoạt việc làm mới? |
| [ ] | 6 | A4 | Chia dữ liệu | Bộ nhớ của một máy không đủ. Mở rộng ra nhiều máy thế nào? Khi thêm máy, tỷ lệ hit giảm bao nhiêu? |
| [ ] | 7 | B1 | Đường đọc nóng | Một truy vấn cực phổ biến; nhiều request cùng miss một khóa vừa hết hạn |
| [ ] | 8 | D3 | Sẵn sàng cao | Một máy chứa dữ liệu chết: tải dồn về hệ thống tìm kiếm phía sau là bao nhiêu? |
| [ ] | 9 | K4 | Ghép và rà soát | |

## Vấn đề riêng

Không có. Bước 4 là phần trọng tâm của đề. Có thể luyện trước bước 4 bằng đề OOD "LRU cache" trong `solutions/object_oriented_design/lru_cache/`, nhưng chỉ nên mở lời giải sau khi đã tự làm.
