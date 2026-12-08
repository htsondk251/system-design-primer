# Web crawler: tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/web_crawler/README.md](../../solutions/system_design/web_crawler/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- Hệ thống crawl một danh sách URL. Từ nội dung các trang, nó tạo chỉ mục cho phép tìm từ khóa ra các trang chứa từ đó, và tạo title cùng snippet cho mỗi trang. Title và snippet cố định, không đổi theo truy vấn.
- User nhập từ khóa và thấy danh sách trang kèm title và snippet. Phần này chỉ cần phác thảo ở mức khối lớn.
- Tính sẵn sàng cao. Lưu lượng không đều: có từ khóa rất phổ biến, có từ khóa chỉ được tìm một lần. User đều ẩn danh. Kết quả tìm kiếm phải nhanh.
- Crawler không được kẹt trong vòng lặp vô hạn.
- 1 tỷ link. Trang được crawl lại trung bình mỗi tuần một lần, trang phổ biến thì thường xuyên hơn, tổng cộng 4 tỷ lượt crawl/tháng. Mỗi trang trung bình 500 KB. 100 tỷ lượt tìm kiếm/tháng.
- Ngoài phạm vi: analytics, cá nhân hóa kết quả, page rank. Không dùng các hệ thống có sẵn như Solr hay Nutch.

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

Chi tiết đầy đủ (title, snippet, phân bố tìm kiếm, các loại thay đổi của trang và URL) ở mục 1 của [practice/web_crawler.md](../web_crawler.md).

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| Danh sách URL ban đầu | 1 tỷ link cho sẵn, kèm điểm phổ biến theo site |
| Link mới trong trang | Có crawl |
| Trang phổ biến | Khoảng 1% (10 triệu trang) crawl lại mỗi ngày; còn lại khoảng mỗi 8 ngày. Tổng khoảng 4 tỷ lượt/tháng |
| Tìm kiếm | Nhiều từ, trả về trang chứa tất cả các từ (AND), không phân biệt hoa thường. 10 kết quả mỗi trang |
| Latency tìm kiếm | p99 dưới 200 ms, tính phía server |
| Phân bố tìm kiếm | Khoảng 1 triệu câu phổ biến nhất chiếm 50% lượt; khoảng 20% lượt là câu chưa từng gặp |
| Cao điểm tìm kiếm | Gấp 3 lần trung bình |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Nội dung trang mỗi tháng | 2 PB | 500 KB × 4 tỷ lượt crawl |
| Nội dung trang sau 3 năm | 72 PB | 2 PB × 36 tháng |
| Lượt crawl/s | Khoảng 1.600 | 4 tỷ / 2,5 triệu giây |
| Băng thông tải trang | Khoảng 800 MB/s (6,4 Gbit/s) | 1.600 × 500 KB |
| Lượt tìm kiếm/s | Trung bình 40.000, cao điểm 120.000 | 100 tỷ / 2,5 triệu giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | W1 | Danh sách URL chờ crawl (lõi) | Vấn đề riêng, xem bên dưới |
| [ ] | 2 | C8 | Hệ thống bên ngoài | Tải trang từ website: website chậm hoặc lỗi; không được làm quá tải một website; tôn trọng quy định crawl của website |
| [ ] | 3 | C3 | Chống trùng lặp | Hai loại trùng: URL trùng, và hai URL khác nhau nhưng nội dung giống hệt hoặc gần giống nhau. Ở quy mô 1 tỷ trang thì tốn bao nhiêu bộ nhớ? |
| [ ] | 4 | A3 | Lưu nội dung lớn | 500 KB mỗi trang; 2 PB mỗi tháng |
| [ ] | 5 | A2 | Kho lưu trữ, schema, index | Metadata của trang và link: URL, lần crawl gần nhất, … |
| [ ] | 6 | W2 | Lịch crawl lại | Vấn đề riêng, xem bên dưới |
| [ ] | 7 | B4 | Tìm kiếm theo từ khóa (lõi) | Tạo chỉ mục từ nội dung trang; tạo title và snippet; luồng truy vấn |
| [ ] | 8 | B1 | Đường đọc nóng | 40.000 lượt tìm kiếm/s; một số từ khóa rất phổ biến |
| [ ] | 9 | C1 | Việc chậm không chặn request | Crawl, tạo chỉ mục và tìm kiếm chạy với tốc độ khác nhau. Nối các phần đó thế nào? |
| [ ] | 10 | C2 | Chịu tải ghi cao | 1.600 lượt ghi/s và 2 PB mỗi tháng |
| [ ] | 11 | A4 | Chia dữ liệu | Nội dung trang, chỉ mục và danh sách chờ: mỗi loại chia theo khóa nào? |
| [ ] | 12 | A5 | Vòng đời dữ liệu (phụ) | Phiên bản cũ của trang; trang không còn tồn tại |
| [ ] | 13 | A1 | Sinh ID (phụ) | ID cho trang hoặc tài liệu |
| [ ] | 14 | D3 | Sẵn sàng cao | Máy crawl chết giữa chừng thì URL đang crawl dở xử lý ra sao? |
| [ ] | 15 | D5 | Giám sát (phụ) | Tốc độ crawl có đạt khoảng 1.600 lượt/s không? |

Đề này lớn. Nếu ngợp, có thể giải theo ba buổi: **crawl** (bước 1–6), **tìm kiếm** (bước 7–8), **scale và vận hành** (bước 9–16).

## Vấn đề riêng

### W1. Danh sách URL chờ crawl

- URL nào được crawl trước? Tiêu chí ưu tiên là gì?
- URL mới phát hiện trong trang vừa crawl được đưa vào đâu?
- Đồ thị link có chu trình: làm sao không crawl vô hạn?
- Danh sách chờ có bao nhiêu phần tử? Có vừa bộ nhớ không?
- Nhiều máy cùng crawl: mỗi máy lấy việc thế nào để không crawl trùng một URL?

**Xong khi:** có cách tổ chức danh sách chờ, quy tắc ưu tiên, cách tránh vòng lặp, và cách chia việc giữa các máy.

### W2. Lịch crawl lại

- Làm sao biết một trang đã thay đổi kể từ lần crawl trước?
- "Trang phổ biến" đo bằng gì, và được crawl lại thường xuyên đến mức nào?
- Tổng lịch crawl lại có vượt năng lực crawl (khoảng 4 tỷ lượt/tháng, 1.600 lượt/s) không?

**Xong khi:** có quy tắc quyết định thời điểm crawl lại từng trang, và phép tính cho thấy lịch đó nằm trong năng lực crawl.
