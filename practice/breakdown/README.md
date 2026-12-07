# Tách đề thiết kế hệ thống thành các vấn đề nhỏ

## Mục đích

Mỗi đề thiết kế trọn một hệ thống được tách thành nhiều vấn đề nhỏ để giải lần lượt. Mỗi vấn đề nên giải xong trong khoảng 20–40 phút và có tiêu chí "xong khi" rõ ràng, để biết lúc nào dừng.

Nhiều vấn đề xuất hiện ở nhiều đề, ví dụ "sinh ID duy nhất" có trong cả Pastebin lẫn Twitter. Những vấn đề này được gom vào **danh mục vấn đề chung** bên dưới và có mã riêng (ví dụ `A1`). Mỗi đề chỉ ghi thêm **ràng buộc riêng** của đề đó, chẳng hạn số liệu hoặc tính chất bắt buộc.

Các file chỉ nêu vấn đề và câu hỏi cần trả lời, **không nêu cách giải**. Chỉ mở lời giải trong `solutions/system_design/<đề>/README.md` sau khi đã tự giải xong vấn đề.

## Cách dùng

1. Chọn một đề trong mục [Danh sách đề](#danh-sách-đề), mở file của đề đó.
2. Giải từng dòng trong bảng theo thứ tự. Mỗi dòng có mã vấn đề chung hoặc mã vấn đề riêng của đề.
3. Với dòng có mã chung, đọc mục tương ứng trong danh mục bên dưới để biết câu hỏi cần trả lời, rồi áp ràng buộc riêng của đề.
4. Khi đạt tiêu chí "xong khi" thì đánh dấu `[x]` và chuyển sang dòng tiếp theo. Không cần làm hết một lượt; có thể dừng sau bất kỳ dòng nào.
5. Bước cuối của mọi đề là `K4`, ghép các phần đã giải thành thiết kế hoàn chỉnh.

Giải một vấn đề chung ở đề thứ hai sẽ nhanh hơn ở đề đầu tiên. Ràng buộc thường khác nhau giữa các đề, nên đáp án cũng có thể khác. So sánh các đáp án đó là một phần của việc học.

## Danh sách đề

Thứ tự gợi ý được sắp để mỗi đề mới chỉ giới thiệu thêm một vài vấn đề chung chưa gặp.

| Thứ tự | Đề | File | Vấn đề chung mới so với các đề trước |
|---|---|---|---|
| 1 | Pastebin / Bit.ly | [01-pastebin.md](01-pastebin.md) | K1–K4, A1–A5, B1, C4, D2, D3, D4 |
| 2 | Key-value cache cho kết quả query | [02-query-cache.md](02-query-cache.md) | B2 |
| 3 | Scale lên hàng triệu user (AWS) | [03-scaling-aws.md](03-scaling-aws.md) | D1, D5, C1, C2 (và các giai đoạn G0–G5) |
| 4 | Sales rank theo danh mục (Amazon) | [04-sales-rank.md](04-sales-rank.md) | C3, C5 |
| 5 | Twitter timeline và search | [05-twitter.md](05-twitter.md) | A6, B3, B4, C6, C7 |
| 6 | Cấu trúc dữ liệu mạng xã hội | [06-social-graph.md](06-social-graph.md) | (chỉ có vấn đề riêng S1, S2) |
| 7 | Mint.com | [07-mint.md](07-mint.md) | C8 (và vấn đề riêng M1–M3) |
| 8 | Web crawler | [08-web-crawler.md](08-web-crawler.md) | (chỉ có vấn đề riêng W1, W2) |

Pastebin và Twitter đã được luyện trong `practice/pastebin.md` và `practice/twitter.md`. Hai file tách vấn đề tương ứng có thể dùng để luyện lại từng phần.

## Ma trận: vấn đề chung × đề

`●` là vấn đề lõi của đề: thiếu nó thì thiết kế không đáp ứng yêu cầu. `○` là vấn đề phụ: nên làm nếu còn thời gian. Ô trống là vấn đề không áp dụng cho đề.

| Mã | Vấn đề | Pastebin | Query cache | Scaling AWS | Sales rank | Twitter | Social graph | Mint | Web crawler |
|---|---|---|---|---|---|---|---|---|---|
| K1 | Làm rõ yêu cầu và phạm vi | ● | ● | ● | ● | ● | ● | ● | ● |
| K2 | Ước lượng quy mô | ● | ● | ● | ● | ● | ● | ● | ● |
| K3 | API và sơ đồ khung | ● | ● | ● | ● | ● | ● | ● | ● |
| K4 | Ghép và rà soát | ● | ● | ● | ● | ● | ● | ● | ● |
| A1 | Sinh ID duy nhất | ● | | | | ● | |  | ○ |
| A2 | Kho lưu trữ, schema và index | ● | | ● | ● | ● |  | ● | ● |
| A3 | Lưu nội dung kích thước lớn | ● | | ○ | | ● | | | ● |
| A4 | Chia dữ liệu ra nhiều máy | ○ | ● | ● |  | ● | ● | ● | ● |
| A5 | Vòng đời dữ liệu: hết hạn, dọn dẹp, dữ liệu cũ | ● | ● | | ● | ○ | | ● | ○ |
| A6 | Lưu và truy vấn quan hệ giữa user | | | | | ● | ● | | |
| B1 | Đường đọc nóng | ● | ● | ● | ● | ● | ● |  | ● |
| B2 | Bộ nhớ có hạn: giữ gì, bỏ gì | | ● | | | ● | ○ | | |
| B3 | Phân trang danh sách lớn theo thời gian | | | | | ● | | ○ | |
| B4 | Tìm kiếm theo từ khóa | | | | | ● | | | ● |
| C1 | Việc chậm không được chặn request |  | | ○ |  | ● | | ● | ● |
| C2 | Chịu tải ghi cao và đột biến | | | ○ |  | ● | | ● | ● |
| C3 | Chống trùng lặp, xử lý lại an toàn | | | | ○ |  | | ● | ● |
| C4 | Đếm và tổng hợp số liệu | ● | | | ● | ○ | | ● | |
| C5 | Xếp hạng Top-K theo cửa sổ thời gian | | | | ● | | | | |
| C6 | Phân phối một sự kiện tới nhiều người nhận | | | | | ● | | | |
| C7 | Gửi thông báo ra kênh ngoài | | | | | ● | | ● | |
| C8 | Làm việc với hệ thống bên ngoài | | | | | | | ● | ● |
| D1 | Tầng web: nhận request, chia tải, co giãn |  | | ● | |  |  | |  |
| D2 | Phục vụ nội dung tĩnh và media cho user ở xa | ○ | | ● | | ○ | | | |
| D3 | Sẵn sàng cao và phục hồi lỗi | ● | ● | ● | ● | ● | ● | ● | ● |
| D4 | Giới hạn tần suất, chống lạm dụng, bảo mật | ○ | | ○ | | ○ | | ● | |
| D5 | Đo lường, giám sát, tìm nút cổ chai |  | | ● | ○ | ○ | ○ | ○ | ○ |

`E1` và `E2` chỉ xuất hiện ở các đề bổ sung, xem [Đề bổ sung](#đề-bổ-sung-trong-readme).

---

## Danh mục vấn đề chung

Mỗi vấn đề gồm: mô tả, các câu hỏi phải trả lời, tiêu chí "xong khi" và các đề có vấn đề đó. Các câu hỏi chỉ giúp xác định phạm vi, không phải gợi ý đáp án.

### Nhóm K: khung bài (đề nào cũng có)

#### K1. Làm rõ yêu cầu và phạm vi

Chốt hệ thống phải làm gì, không làm gì, và tốt đến mức nào.

- Ai dùng hệ thống, và họ làm những thao tác nào?
- Thao tác nào nằm ngoài phạm vi?
- Yêu cầu phi chức năng: latency (p99, đo ở đâu), tính sẵn sàng, tính nhất quán, thời gian lưu dữ liệu.
- Tỷ lệ đọc/ghi là bao nhiêu? Lưu lượng có đều không, có giờ cao điểm không?

**Xong khi:** có danh sách chức năng, danh sách ngoài phạm vi, và bảng yêu cầu phi chức năng có số cụ thể.

#### K2. Ước lượng quy mô

Chuyển yêu cầu thành con số để làm căn cứ cho các quyết định sau.

- Lượt đọc/s và ghi/s, cả trung bình lẫn cao điểm.
- Kích thước một bản ghi. Dung lượng mỗi tháng và sau 3 năm.
- Băng thông vào/ra, nếu nội dung lớn.
- Dữ liệu "nóng" cần giữ trong bộ nhớ là bao nhiêu, nếu có.

**Xong khi:** có bảng ước lượng ghi rõ cách tính, và chỉ ra được con số nào sẽ chi phối thiết kế.

#### K3. API và sơ đồ khung

Liệt kê API và vẽ các khối lớn. Chưa đi sâu vào khối nào.

- Mỗi chức năng ứng với API nào: method, tham số, dữ liệu trả về.
- Request đi qua những khối nào, và dữ liệu nằm ở đâu?

**Xong khi:** có danh sách API và một sơ đồ khoảng 5–8 khối, đi qua được hết các chức năng ở K1. Các điểm chưa rõ được ghi lại để giải ở những bước sau.

#### K4. Ghép và rà soát

Ghép các phần đã giải thành một thiết kế hoàn chỉnh.

- Vẽ lại sơ đồ đầy đủ.
- Đi lại từng luồng chính bằng một ví dụ cụ thể.
- Đối chiếu với K1 và K2: yêu cầu nào chưa được đáp ứng, con số nào không khớp?
- Liệt kê 3–5 trade-off chính và lý do chọn.

**Xong khi:** mỗi yêu cầu ở K1 chỉ ra được phần nào của thiết kế đáp ứng nó.

### Nhóm A: dữ liệu và lưu trữ

#### A1. Sinh ID duy nhất

Mỗi đối tượng mới (paste, tweet, giao dịch, …) cần một ID không trùng.

- ID cần tính chất gì: độ dài, có cho người đọc thấy không, có được đoán ra không, có cần sắp theo thời gian không?
- Không gian ID có đủ cho số đối tượng sau 3 năm không? Dựa vào số liệu ở K2.
- ID được sinh ở đâu? Nhiều máy cùng sinh thì có phải phối hợp với nhau không?
- Nếu trùng ID thì phát hiện và xử lý thế nào? Nếu thành phần sinh ID chết thì sao?

**Xong khi:** có định dạng ID, cách sinh ID, phép tính không gian ID, và cách xử lý khi trùng hoặc khi thành phần sinh ID gặp lỗi.

**Xuất hiện ở:** Pastebin, Twitter, Web crawler; các đề bổ sung Bit.ly, Random ID generation, Instagram, chat.

#### A2. Kho lưu trữ, schema và index

Chọn nơi lưu dữ liệu chính và cách tổ chức dữ liệu.

- Có những thực thể nào và quan hệ giữa chúng ra sao?
- Các truy vấn chính là gì, và truy vấn nào chạy nhiều nhất?
- Loại kho nào phù hợp với các truy vấn đó? Vì sao?
- Cần những index nào, và mỗi index có kích thước bao nhiêu?

**Xong khi:** có schema (bảng/collection, cột, khóa), danh sách index kèm truy vấn mà mỗi index phục vụ, và lý do chọn loại kho.

**Xuất hiện ở:** gần như mọi đề.

#### A3. Lưu nội dung kích thước lớn

Nội dung như text dài, ảnh hay trang web lớn hơn nhiều so với metadata của nó.

- Nội dung lớn đến mức nào: trung bình và tối đa? Tổng dung lượng sau 3 năm là bao nhiêu?
- Nội dung và metadata có nên nằm cùng một chỗ không? Mỗi cách được gì, mất gì?
- Đường ghi: nếu ghi nội dung thành công nhưng ghi metadata thất bại, hoặc ngược lại, thì sao?
- Đường đọc: làm sao đạt latency yêu cầu khi nội dung lớn?

**Xong khi:** có nơi lưu, luồng ghi và đọc, và cách xử lý khi ghi thành công một nửa.

**Xuất hiện ở:** Pastebin, Twitter (media), Web crawler (trang web), Scaling AWS (static content); các đề bổ sung Dropbox, Instagram.

#### A4. Chia dữ liệu ra nhiều máy

Dữ liệu hoặc tải vượt quá sức một máy.

- Có thực sự cần chia không? Chứng minh bằng số liệu từ K2.
- Chia theo khóa nào? Các truy vấn chính có phải đọc nhiều phần không?
- Có phần nào nhận tải lệch hẳn so với phần còn lại không, chẳng hạn một user hay một key rất nóng?
- Khi thêm hoặc bớt máy, bao nhiêu dữ liệu phải di chuyển?
- Làm sao biết một key nằm trên máy nào?

**Xong khi:** có khóa chia, số phần ban đầu, cách tìm vị trí của key, cách xử lý key nóng, và cách mở rộng thêm máy.

**Xuất hiện ở:** Twitter, Social graph, Query cache, Mint, Web crawler, Scaling AWS, Pastebin; các đề bổ sung KV store, Memcached, rate limiter.

#### A5. Vòng đời dữ liệu: hết hạn, dọn dẹp, dữ liệu cũ

Dữ liệu có thể hết hạn, trở nên cũ, hoặc ít được truy cập theo thời gian.

- Dữ liệu nào hết hạn hoặc bị bỏ, và khi nào?
- Dữ liệu hết hạn có bị đọc nhầm trong khoảng thời gian trước khi được dọn không?
- Dọn dẹp vào lúc nào, và việc dọn có ảnh hưởng đến tải đang phục vụ không?
- Dữ liệu cũ, ít truy cập có cần nằm cùng chỗ với dữ liệu mới không?

**Xong khi:** có quy tắc hết hạn, cách bảo đảm không phục vụ dữ liệu hết hạn, cách dọn dẹp kèm chi phí, và nơi đặt dữ liệu cũ.

**Xuất hiện ở:** Pastebin (paste hết hạn), Query cache (kết quả cũ), Sales rank (cửa sổ 7 ngày), Mint (giao dịch cũ, user không hoạt động), Twitter (tweet cũ), Web crawler (phiên bản trang cũ).

#### A6. Lưu và truy vấn quan hệ giữa user

Lưu các quan hệ như follow hay kết bạn, và truy vấn trên các quan hệ đó.

- Quan hệ có hướng hay vô hướng? Mỗi user có trung bình và tối đa bao nhiêu quan hệ?
- Những truy vấn nào cần chạy nhanh: danh sách người theo dõi, danh sách đang theo dõi, đếm số lượng, kiểm tra A có theo dõi B không?
- Khi số quan hệ của một user rất lớn, truy vấn có còn chạy nhanh không?

**Xong khi:** có cách lưu quan hệ, độ phức tạp của từng truy vấn chính, và cách xử lý user có rất nhiều quan hệ.

**Xuất hiện ở:** Twitter, Social graph; các đề bổ sung Facebook news feed, Facebook graph search, Instagram.

### Nhóm B: đọc

#### B1. Đường đọc nóng

Tải đọc cao hơn nhiều so với tải ghi, nhưng latency đọc vẫn phải thấp.

- Đọc gấp bao nhiêu lần ghi? Latency đọc yêu cầu là bao nhiêu?
- Dữ liệu nào được đọc nhiều nhất? Phân bố đọc lệch đến mức nào?
- Dữ liệu đọc được phép cũ tối đa bao lâu? Có yêu cầu "vừa ghi xong phải đọc được ngay" không?
- Một key cực nóng, hoặc nhiều request cùng đọc trúng một key vừa hết hạn, thì xử lý thế nào?

**Xong khi:** đường đọc đạt latency yêu cầu ở tải cao điểm (có số liệu chứng minh), có quy tắc dữ liệu cũ, và có cách xử lý key nóng.

**Xuất hiện ở:** gần như mọi đề.

#### B2. Bộ nhớ có hạn: giữ gì, bỏ gì

Không thể giữ toàn bộ dữ liệu nóng trong bộ nhớ.

- Bộ nhớ có bao nhiêu, và toàn bộ dữ liệu nóng chiếm bao nhiêu?
- Khi đầy, bỏ phần nào? Tiêu chí chọn phần bỏ phải tính được nhanh.
- Mỗi thao tác đọc, ghi và bỏ có độ phức tạp bao nhiêu?
- Trên một máy có nhiều luồng truy cập cùng lúc thì sao?

**Xong khi:** có cấu trúc dữ liệu cụ thể, độ phức tạp của từng thao tác, và ước lượng tỷ lệ đọc trúng.

**Xuất hiện ở:** Query cache (lõi), Twitter (timeline trong bộ nhớ), Social graph; các đề bổ sung Memcached, CDN; đề OOD "LRU cache".

#### B3. Phân trang danh sách lớn theo thời gian

Trả về một danh sách rất dài, sắp theo thời gian, theo từng trang.

- Danh sách dài đến mức nào? User thường đọc sâu tới đâu?
- Trong lúc user đang đọc, có phần tử mới chen vào đầu danh sách không? Trang sau có bị lặp hoặc sót phần tử không?
- Lấy trang thứ N có tốn chi phí tăng theo N không?

**Xong khi:** có định dạng request và response phân trang, cách lấy trang kế tiếp kèm chi phí, và cách xử lý phần tử mới chen vào.

**Xuất hiện ở:** Twitter (home/user timeline), Mint (danh sách giao dịch); các đề bổ sung chat (lịch sử tin nhắn), Instagram, Facebook timeline.

#### B4. Tìm kiếm theo từ khóa

User nhập từ khóa, hệ thống trả về các tài liệu phù hợp trên một lượng văn bản rất lớn.

- Có bao nhiêu tài liệu? Mỗi tài liệu dài bao nhiêu? Tốc độ thêm tài liệu mới là bao nhiêu?
- Tài liệu mới phải tìm thấy được sau bao lâu?
- Kết quả được sắp theo tiêu chí nào?
- Dữ liệu dùng cho tìm kiếm không vừa một máy: một truy vấn phải hỏi bao nhiêu máy?

**Xong khi:** có cách tổ chức dữ liệu cho tìm kiếm, luồng thêm tài liệu, luồng truy vấn, cách sắp kết quả, và latency ước lượng.

**Xuất hiện ở:** Twitter search, Web crawler; các đề bổ sung search engine, Facebook search.

### Nhóm C: ghi và xử lý nền

#### C1. Việc chậm không được chặn request

Một số việc tốn thời gian (gửi cho nhiều người, gọi hệ thống ngoài, xử lý nặng) nhưng user không được phải chờ.

- Trong luồng, việc nào bắt buộc xong trước khi trả lời user, và việc nào làm sau cũng được?
- Việc làm sau bị lỗi giữa chừng thì sao? Có làm lại được không?
- Việc dồn lại nhiều hơn khả năng xử lý thì sao?
- User có cần biết trạng thái của việc đang chạy không?

**Xong khi:** đã tách được việc đồng bộ và bất đồng bộ, và có cách xử lý lỗi, làm lại và tồn đọng.

**Xuất hiện ở:** Twitter, Mint, Web crawler, Scaling AWS.

#### C2. Chịu tải ghi cao và đột biến

Lượng ghi lớn, hoặc tăng vọt trong thời gian ngắn.

- Bao nhiêu lượt ghi/s ở mức trung bình và ở cao điểm? Một máy chịu được bao nhiêu?
- Ghi xong có phải đọc lại được ngay không?
- Khi tải đột biến, nên chấp nhận chậm hay từ chối request?

**Xong khi:** đường ghi chịu được tải cao điểm (có số liệu chứng minh), và có cách xử lý khi tải đột biến.

**Xuất hiện ở:** Twitter, Mint, Web crawler, Scaling AWS.

#### C3. Chống trùng lặp, xử lý lại an toàn

Cùng một thứ có thể đến hai lần: request bị gửi lại, job chạy lại, dữ liệu nhập lại hằng ngày, nội dung giống nhau.

- Trùng lặp có thể xảy ra ở những chỗ nào trong luồng?
- Nếu bị trùng thì hậu quả là gì: đếm sai, gửi hai lần, lưu thừa?
- Thế nào thì coi là "trùng": giống hệt nhau, hay gần giống nhau?
- Việc kiểm tra trùng tốn bao nhiêu bộ nhớ và thời gian ở quy mô của đề?

**Xong khi:** đã liệt kê các điểm có thể trùng lặp, và mỗi điểm có cách phát hiện hoặc làm cho việc chạy lại vô hại, kèm chi phí.

**Xuất hiện ở:** Mint, Web crawler, Sales rank; các đề bổ sung Dropbox, chat, stock exchange.

#### C4. Đếm và tổng hợp số liệu

Tính các con số như lượt xem, tổng chi tiêu theo danh mục hay số lượt bán.

- Cần những con số nào, nhóm theo chiều nào (thời gian, danh mục, user)?
- Con số phải mới đến mức nào: thời gian thực, mỗi giờ, hay mỗi tháng?
- Có cần chính xác tuyệt đối không, hay chấp nhận sai số?
- Dữ liệu đầu vào lớn bao nhiêu, và mỗi lần tính mất bao lâu?
- Có trường hợp nhiều request cùng tăng một bộ đếm không?

**Xong khi:** có nguồn dữ liệu, cách tính, tần suất cập nhật, nơi lưu kết quả, và ước lượng thời gian mỗi lần tính.

**Xuất hiện ở:** Pastebin (thống kê lượt xem), Sales rank, Mint (chi tiêu theo tháng), Twitter (số follower); các đề bổ sung trending topics, top-k requests, recommendation.

#### C5. Xếp hạng Top-K theo cửa sổ thời gian

Tìm K phần tử đứng đầu theo một tiêu chí trong một khoảng thời gian gần nhất.

- K bằng bao nhiêu? Có bao nhiêu nhóm cần xếp hạng riêng (ví dụ theo danh mục)?
- Cửa sổ thời gian là bao lâu, và bao lâu cập nhật một lần?
- Dữ liệu ra khỏi cửa sổ được loại bỏ thế nào?
- Một phần tử thuộc nhiều nhóm thì sao?

**Xong khi:** có cách tính bảng xếp hạng, tần suất cập nhật, cách loại dữ liệu đã ra khỏi cửa sổ, và cách phục vụ đọc.

**Xuất hiện ở:** Sales rank; các đề bổ sung trending topics, top-k requests.

#### C6. Phân phối một sự kiện tới nhiều người nhận

Một hành động của một người phải đến được với nhiều người khác.

- Trung bình và tối đa có bao nhiêu người nhận? Mỗi giây có bao nhiêu lần phân phối?
- Người nhận phải thấy sự kiện sau bao lâu?
- Người gửi có hàng triệu người nhận thì sao?
- Người nhận lâu không hoạt động có cần nhận sự kiện không?

**Xong khi:** có cách phân phối cho user thường, cách riêng cho user có rất nhiều người nhận (nếu cần), và tải phân phối ước lượng.

**Xuất hiện ở:** Twitter; các đề bổ sung Facebook news feed, Instagram, chat nhóm.

#### C7. Gửi thông báo ra kênh ngoài

Gửi push notification, email, hoặc SMS tới user.

- Thông báo được gửi khi nào, cho ai, và qua kênh nào?
- Thông báo cần đến nhanh tới mức nào?
- Gửi thất bại thì sao? Gửi trùng hai lần có được không?
- User có nhiều thiết bị thì sao? Có cần gộp nhiều thông báo thành một không?

**Xong khi:** có điều kiện kích hoạt, luồng gửi, cách xử lý thất bại và trùng lặp, và tải gửi ước lượng.

**Xuất hiện ở:** Twitter, Mint (cảnh báo ngân sách); các đề bổ sung chat.

#### C8. Làm việc với hệ thống bên ngoài

Gọi một hệ thống mà mình không kiểm soát, như API ngân hàng hay website bên ngoài.

- Hệ thống ngoài chậm, lỗi, hoặc giới hạn số request thì sao?
- Mình có được phép gọi họ nhiều đến mức nào?
- Họ trả dữ liệu sai định dạng hoặc dữ liệu đã thay đổi thì sao?
- Gọi tất cả nguồn mất tổng cộng bao lâu? Có xong kịp trong chu kỳ yêu cầu không?

**Xong khi:** có lịch gọi, giới hạn tần suất gọi, cách xử lý chậm và lỗi, và ước lượng thời gian hoàn tất một chu kỳ.

**Xuất hiện ở:** Mint (ngân hàng), Web crawler (website).

### Nhóm D: vận hành và hạ tầng

#### D1. Tầng web: nhận request, chia tải, co giãn

Request từ user đi tới server ứng dụng như thế nào khi có nhiều server?

- Một server chịu được bao nhiêu request/s? Cần bao nhiêu server ở cao điểm?
- Server có giữ trạng thái gì của user không? Nếu một server chết thì sao?
- Tải thay đổi theo giờ trong ngày: có cần tự tăng giảm số server không?

**Xong khi:** có số server, cách chia request, cách xử lý khi server chết, và cách co giãn theo tải.

**Xuất hiện ở:** Scaling AWS (lõi). Các đề khác có thể dùng lại kết quả của Scaling AWS.

#### D2. Phục vụ nội dung tĩnh và media cho user ở xa

Ảnh, file và trang tĩnh cần tải nhanh cho user ở mọi nơi.

- Nội dung tĩnh chiếm bao nhiêu phần băng thông?
- User ở xa server thì latency là bao nhiêu?
- Nội dung thay đổi hoặc hết hạn thì những bản sao ở xa xử lý thế nào?

**Xong khi:** có đường phục vụ nội dung tĩnh, và cách cập nhật hoặc vô hiệu hóa bản sao.

**Xuất hiện ở:** Scaling AWS, Pastebin, Twitter (media); các đề bổ sung CDN, Instagram.

#### D3. Sẵn sàng cao và phục hồi lỗi

Từng thành phần có thể chết. Hệ thống vẫn phải chạy.

- Liệt kê các thành phần. Mỗi thành phần chết thì user thấy gì?
- Thành phần nào là điểm chết duy nhất?
- Dữ liệu có thể bị mất không? Nếu có, mất tối đa bao nhiêu?
- Thời gian phục hồi bao lâu? Trong lúc phục hồi, tải dồn vào đâu?
- Nếu mất cả một trung tâm dữ liệu thì sao?

**Xong khi:** có bảng "thành phần → kiểu lỗi → hậu quả → cách xử lý", không còn điểm chết duy nhất, và có thời gian phục hồi và lượng dữ liệu có thể mất.

**Xuất hiện ở:** mọi đề; các đề bổ sung multi-datacenter, KV store.

#### D4. Giới hạn tần suất, chống lạm dụng, bảo mật

Ngăn user hoặc bot làm quá tải hệ thống, và bảo vệ dữ liệu nhạy cảm.

- Ai có thể lạm dụng, và lạm dụng bằng cách nào: spam, gửi nội dung quá lớn, quét dữ liệu?
- Giới hạn theo đơn vị nào (IP, user, API key), mức giới hạn bao nhiêu, và đếm ở đâu khi có nhiều server?
- Có dữ liệu nhạy cảm nào không? Ai được đọc chúng, và chúng được lưu thế nào?

**Xong khi:** có danh sách mối đe dọa kèm biện pháp, quy tắc giới hạn tần suất, và cách bảo vệ dữ liệu nhạy cảm (nếu có).

**Xuất hiện ở:** Pastebin (user ẩn danh), Mint (thông tin ngân hàng, xem M1), Scaling AWS, Twitter; đề bổ sung API rate limiter.

#### D5. Đo lường, giám sát, tìm nút cổ chai

Biết hệ thống đang khỏe hay yếu ở đâu trước khi user phàn nàn.

- Cần theo dõi những chỉ số nào để biết các yêu cầu ở K1 có được đáp ứng không?
- Khi latency tăng, làm sao tìm ra thành phần gây chậm?
- Ngưỡng nào thì cảnh báo?

**Xong khi:** có danh sách chỉ số gắn với từng yêu cầu ở K1, cách tìm nút cổ chai, và ngưỡng cảnh báo.

**Xuất hiện ở:** Scaling AWS (lõi), phần "Ongoing" của mọi đề.

### Nhóm E: chỉ có ở các đề bổ sung

#### E1. Đẩy dữ liệu thời gian thực tới client đang kết nối

Client đang mở phải nhận dữ liệu mới gần như ngay lập tức, mà không phải hỏi liên tục.

- Có bao nhiêu client đang kết nối cùng lúc? Độ trễ chấp nhận được là bao nhiêu?
- Client mất kết nối rồi kết nối lại thì có bị sót dữ liệu không?
- Người nhận nằm trên server khác với người gửi thì sao?

**Xuất hiện ở:** chat (WhatsApp, Facebook chat), Google Docs, game nhiều người chơi, stock exchange.

#### E2. Ghi đồng thời và xung đột

Nhiều người hoặc nhiều thiết bị cùng sửa một dữ liệu.

- Hai thao tác ghi đồng thời thì kết quả cuối cùng phải là gì?
- Thứ tự các thao tác có quan trọng không?
- Thiết bị offline một thời gian rồi đồng bộ lại thì sao?

**Xuất hiện ở:** Dropbox, Google Docs, game nhiều người chơi, stock exchange.

---

## Đề bổ sung trong README

Các đề này không có lời giải trong repo. Bảng dưới cho biết mỗi đề ghép từ những vấn đề chung nào, cộng với phần lõi riêng của đề (chỉ nêu nhu cầu).

| Đề | Vấn đề chung | Lõi riêng |
|---|---|---|
| File sync (Dropbox) | A3, C3, E2, D2, A4 | Đồng bộ file giữa nhiều thiết bị; tải file lớn khi mạng bị gián đoạn |
| Search engine (Google) | B4, C4, A4, B1 | Xếp hạng mức độ liên quan; xem thêm đề Web crawler |
| Scalable web crawler | Xem [08-web-crawler.md](08-web-crawler.md) | |
| Google Docs | E1, E2, B3 | Nhiều người cùng sửa một tài liệu, ai cũng thấy cùng một kết quả |
| Key-value store (Redis) | A4, B2, A5, D3 | Không mất dữ liệu khi máy khởi động lại |
| Cache system (Memcached) | B2, A4, D3 | Xem [02-query-cache.md](02-query-cache.md) |
| Recommendation (Amazon) | C4, A6, B1 | Tính gợi ý từ lịch sử mua và xem |
| Tinyurl (Bit.ly) | Xem [01-pastebin.md](01-pastebin.md) | Chuyển hướng thay vì lưu nội dung |
| Chat (WhatsApp) | E1, C6, C7, B3, A1, C3 | Giao tin khi người nhận offline; trạng thái đã nhận/đã đọc |
| Picture sharing (Instagram) | A3, D2, C6, B3, A1, A6 | Xem thêm đề Twitter |
| Facebook news feed | Xem [05-twitter.md](05-twitter.md) | |
| Facebook timeline | B3, A2, B1 | Tương tự user timeline của Twitter |
| Facebook chat | E1, C6, B3 | Trạng thái online của bạn bè |
| Graph search (Facebook) | A6, B4, A4 | Xem thêm đề Social graph |
| CDN (CloudFlare) | D2, B2, A4, D3, D4 | Chọn điểm phục vụ gần user |
| Trending topics (Twitter) | C4, C5 | Phát hiện chủ đề tăng đột biến |
| Random ID generation | A1 | Toàn bộ đề là A1 ở quy mô lớn |
| Top-k requests trong một khoảng thời gian | C5, C4 | Toàn bộ đề là C5 |
| Phục vụ dữ liệu từ nhiều data center | D3, A4, E2 | Dữ liệu ở các data center lệch nhau |
| Game bài nhiều người chơi | E1, E2, D3 | Trạng thái ván chơi; người chơi rớt mạng |
| API rate limiter | D4, A4, D3 | Toàn bộ đề là D4 khi có nhiều server |
| Stock exchange | E2, C3, D3, E1 | Khớp lệnh đúng thứ tự; độ trễ cực thấp |
| Garbage collection | | Ngoài phạm vi: thuộc runtime ngôn ngữ, không phải hệ thống phân tán |

Các đề thiết kế hướng đối tượng (OOD) trong `solutions/object_oriented_design/` luyện kỹ năng thiết kế lớp, khác với thiết kế hệ thống, nên không được tách ở đây. Riêng đề OOD "LRU cache" có thể dùng để luyện B2.
