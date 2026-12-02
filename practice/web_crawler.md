# Mô phỏng phỏng vấn: Thiết kế web crawler

**Trạng thái:** đã giao đề bài, đã trả lời các câu hỏi làm rõ (title, snippet, search, tần suất crawl, phân bố search chi tiết, latency, các loại thay đổi của trang và URL). Ứng viên đang trình bày thiết kế lần lượt (đã ghi nhận phần 1; chưa nhận xét cho đến khi ứng viên yêu cầu hoặc kết thúc phần trình bày). Chưa xem lời giải trong `solutions/system_design/web_crawler/README.md` (xem sau khi tự thiết kế xong).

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

### Phân bố lượt search, làm rõ thêm (100 tỷ/tháng)

| Góc nhìn | Phân bố |
|---|---|
| Theo câu search | Long tail. Khoảng 1 triệu câu phổ biến nhất chiếm 50% lượt. Khoảng 30% là các câu lặp lại nhưng ít phổ biến. Khoảng 20% là câu chưa từng gặp |
| Theo thời gian | Theo giờ trong ngày. Giờ cao điểm khoảng 3 lần trung bình. Tính tròn 30 ngày/tháng |
| Đột biến | Khi có sự kiện nóng, một câu search có thể lọt vào top trong vài phút (trending) |
| Số từ mỗi câu | Trung bình 2–3 từ, tối đa 10 từ |
| Theo từ trong index | Rất lệch. Từ thông dụng (ví dụ "là", "và", "the") có trong phần lớn các trang. Từ hiếm chỉ có ở vài trang |
| Theo trang kết quả | Khoảng 90% lượt search chỉ xem trang kết quả đầu tiên (10 kết quả đầu) |

### "Trang thay đổi" gồm những gì, làm rõ thêm

**Thế nào là thay đổi (dùng để điều chỉnh tần suất crawl lại):**

- Chỉ tính thay đổi ở nội dung chính, tức phần dùng cho index, title và snippet.
- Thay đổi chỉ ở phần phụ thì không tính: quảng cáo, giờ hiện tại, bộ đếm lượt xem, gợi ý bài viết. Cách nhận ra thay đổi thật là việc của ứng viên.
- Số liệu quan sát được:

| Mức độ thay đổi | Tỷ lệ trang |
|---|---|
| Đổi ít nhất 1 lần/ngày (tin tức, trang chủ lớn) | khoảng 10% |
| Đổi trong vòng 1 tuần | khoảng 30% |
| Gần như không đổi trong cả tháng | khoảng 60% |

- Tổng lượt crawl vẫn giữ khoảng 4 tỷ/tháng. Điều chỉnh tần suất chỉ phân bổ lại số lượt này, không tăng tổng.

**Các trường hợp về link và URL:**

| Trường hợp | Hành vi cần đạt |
|---|---|
| Trang có thêm link mới | Đưa link mới vào danh sách cần crawl (như đã mô tả) |
| Link cũ bị xóa khỏi trang | Trang đích không bị ảnh hưởng. Nó vẫn tồn tại độc lập và vẫn được crawl theo lịch riêng |
| 404 / 410 (trang bị xóa) | Loại khỏi kết quả search ngay sau lần crawl phát hiện ra |
| 301 / 308 (redirect vĩnh viễn) | URL đích là trang chính thức. Không để cả URL cũ lẫn URL mới cùng xuất hiện trong kết quả |
| 302 / 307 (redirect tạm thời) | Giữ URL gốc là trang chính thức |
| Lỗi tạm thời (5xx, timeout, lỗi DNS) | Giữ bản cũ trong index và thử lại sau. Nếu lỗi kéo dài liên tục hơn 7 ngày thì loại khỏi kết quả search |
| Nhiều URL cùng một nội dung (tham số tracking `utm_*`, session id, thứ tự tham số khác nhau, http/https, có hoặc không `www`, dấu `/` cuối, `#fragment`) | Không crawl và index trùng lặp. Kết quả search không hiển thị trùng |
| Nội dung trùng hoặc gần trùng giữa các site khác nhau (mirror, bản sao, bản in) | Khoảng 30% trang thuộc loại này. Kết quả search không hiển thị trùng |
| Site sinh URL vô hạn (lịch có link "tháng sau" mãi mãi, các tổ hợp bộ lọc) | Đây là một dạng bẫy, thuộc yêu cầu "không rơi vào vòng lặp vô hạn" |

## 2. Ước lượng

(ứng viên điền)

## 3. Thiết kế (ứng viên trình bày)

### Phần 1: Cấu trúc API, phân loại link và phát hiện thay đổi nội dung

- **Cấu trúc tổng quan:**
  - 1 job chạy nền thực hiện crawl danh sách link cần crawl.
  - 1 API search.
- **Phân loại danh sách link cần crawl:**
  - Chia thành 2 list:
    - List **phổ biến**: crawl 1 lần/ngày.
    - List **thông thường**: crawl 1 lần/tuần.
  - 1 tỷ link ban đầu: phân chia dựa vào độ phổ biến có sẵn.
  - Link mới phát hiện: trước hết đưa vào list **phổ biến** (crawl hàng ngày); nếu sau 1 ngày không có cập nhật thì đẩy xuống list **thông thường**.
- **Phát hiện thay đổi nội dung trang web:**
  - Hash nội dung trang web bằng MD5 (thuật toán hash đơn giản chỉ để so sánh, không cần bảo mật) và so sánh mã hash ở mỗi lần crawl.
