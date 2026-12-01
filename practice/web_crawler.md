# Mô phỏng phỏng vấn: Thiết kế web crawler

**Trạng thái:** đã giao đề bài, đã trả lời lượt câu hỏi làm rõ đầu tiên (title, snippet, search, tần suất crawl, phân bố search, latency). Chờ ứng viên hỏi thêm hoặc ước lượng. Chưa xem lời giải trong `solutions/system_design/web_crawler/README.md` (xem sau khi tự thiết kế xong).

## 1. Yêu cầu

Đề bài: thiết kế một web crawler phục vụ một công cụ tìm kiếm.

### Yêu cầu chức năng

- Service crawl một danh sách URL:
  - Tạo inverted index (reverse index) từ từ khóa tới các trang chứa từ đó.
  - Tạo title và snippet cho mỗi trang. Title và snippet là tĩnh, không đổi theo câu search.
- User nhập từ khóa tìm kiếm và thấy danh sách trang liên quan kèm title và snippet. Phần này chỉ cần phác thảo high-level (component và tương tác), không đi sâu.
- Tính sẵn sàng cao.

### Ngoài phạm vi

- Analytics cho search.
- Cá nhân hóa kết quả search.
- Page rank.

### Yêu cầu phi chức năng

| Tiêu chí | Yêu cầu |
|---|---|
| Số link cần crawl | 1 tỷ |
| Độ mới | Mỗi trang được crawl lại trung bình khoảng 1 lần/tuần, trang phổ biến crawl thường xuyên hơn |
| Lượt crawl | 4 tỷ/tháng |
| Dung lượng lưu mỗi trang | Trung bình 500 KB. Để đơn giản, bản thay đổi tính như trang mới |
| Lượt search | 100 tỷ/tháng |
| Phân bố lưu lượng | Không đều: có câu search rất phổ biến, có câu chỉ chạy một lần |
| Search | Phải nhanh |
| Người dùng | Chỉ người dùng ẩn danh |
| An toàn khi crawl | Crawler không được rơi vào vòng lặp vô hạn (đồ thị link có chu trình) |

### Ràng buộc

- Không dùng hệ thống có sẵn như Solr hoặc Nutch.
- Interviewer làm rõ:
  - Không dùng: search engine có sẵn (Solr, Elasticsearch, OpenSearch, Lucene) và framework crawler có sẵn (Nutch, Scrapy, StormCrawler).
  - Được dùng: các khối nền chung như SQL/NoSQL database, key-value store (Redis, Cassandra...), message queue (Kafka, RabbitMQ...), object store (S3), cache, MapReduce/Spark, thư viện HTTP và thư viện parse HTML.
  - Ứng viên tự thiết kế inverted index ở mức high-level: cấu trúc dữ liệu, lưu ở đâu, shard thế nào, cập nhật khi crawl lại ra sao, query nhiều từ (AND) thực hiện thế nào. Không cần chi tiết nội bộ như nén posting list hay merge segment.

### Crawler hoạt động thế nào (interviewer giải thích theo câu hỏi của ứng viên)

Đây là mô tả hành vi bên ngoài, chưa phải thiết kế:

1. Có một danh sách URL cần crawl. Ban đầu là danh sách 1 tỷ link cho sẵn.
2. Crawler lấy một URL, gửi HTTP GET, nhận về HTML (trung bình 500 KB).
3. Phân tích HTML, lấy ra: nội dung chữ, title, và các link trong trang (thẻ `<a href>`).
4. Nội dung được xử lý tiếp:
   - Tách từ, cập nhật inverted index: từ → danh sách trang chứa từ đó (giống mục lục cuối sách). Ví dụ `"nhà kho"` → `[url_1, url_7, ...]`.
   - Tạo title và snippet để hiển thị trong kết quả search.
5. Link mới tìm thấy trong trang được thêm vào danh sách cần crawl.
6. Lặp lại. Trang đã crawl đến hạn thì được crawl lại để cập nhật.

Khi search: user nhập từ khóa → tra inverted index ra danh sách trang → lấy title và snippet của các trang đó → trả về.

Vòng lặp vô hạn: trang A link tới B, B link lại A. Nếu crawler không nhớ gì thì sẽ crawl A, B, A, B... mãi. Cách chống là việc của ứng viên.

### Phạm vi và yêu cầu chốt thêm với interviewer

| Tiêu chí | Yêu cầu |
|---|---|
| Title | Lấy từ thẻ `<title>` (không có thì lấy `<h1>`). Tối đa 100 ký tự |
| Snippet | Đoạn trích đầu của nội dung chính (hoặc meta description nếu có). Tối đa 300 ký tự. Tĩnh, tạo một lần khi crawl |
| Câu search | Có thể nhiều từ. Trả về trang chứa **tất cả** các từ (AND). Không phân biệt hoa thường. Không cần sửa lỗi chính tả, không cần tìm theo từ đồng nghĩa |
| Thứ tự kết quả | Page rank ngoài phạm vi. Ứng viên tự đề xuất cách xếp hạng đơn giản (ví dụ theo số lần từ xuất hiện), không cần đi sâu |
| Phân trang kết quả | 10 kết quả mỗi trang |
| Trang phổ biến | Khoảng 1% (10 triệu trang), crawl lại mỗi ngày: khoảng 300 triệu lượt/tháng |
| Trang thường | Khoảng 99% (990 triệu trang), crawl lại khoảng mỗi 8 ngày: khoảng 3,7 tỷ lượt/tháng. Tổng hai loại khoảng 4 tỷ/tháng, khớp đề bài |
| Phân loại phổ biến | Danh sách link ban đầu có kèm điểm phổ biến theo site. Link mới phát hiện, hoặc cách điều chỉnh theo thời gian (ví dụ theo tần suất trang thay đổi), do ứng viên đề xuất |
| Phân bố search | Khoảng 1 triệu câu search phổ biến nhất chiếm 50% lượt search. Khoảng 20% lượt search là câu chưa từng gặp |
| Latency search | p99 dưới 200 ms, tính phía server |

## 2. Ước lượng

(ứng viên điền)
