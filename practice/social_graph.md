# Mô phỏng phỏng vấn: Thiết kế cấu trúc dữ liệu cho mạng xã hội

**Trạng thái:** đã giao đề bài. Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): interviewer chốt sẵn yêu cầu (mục 1) và ước lượng (mục 2). Đang ở bước 1 (A6, quan hệ giữa user): đã qua ba vòng hỏi sâu, đang chờ ứng viên trả lời vòng 4 (mục 3.1). Chưa xem lời giải trong `solutions/system_design/social_graph/README.md` (xem sau khi tự thiết kế xong).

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
| Sự kiện kết bạn / hủy bạn | (chốt thêm ở bước 1) Gửi sang qua message queue, giao ít nhất một lần: một sự kiện có thể tới nhiều lần. Không đảm bảo thứ tự giao |

**Ngoài phạm vi:** gợi ý kết bạn, danh sách bạn chung, cài đặt quyền riêng tư (ẩn danh sách bạn), quản lý hồ sơ user, đăng nhập và xác thực, analytics.

**Phi chức năng:**

| Tiêu chí | Yêu cầu |
|---|---|
| Latency tìm đường | p99 dưới 1 giây, tính phía server |
| Tính sẵn sàng | 99,9% |
| Giờ cao điểm | Khoảng 3 lần trung bình. Tính tròn 30 ngày/tháng |
| Số bạn tối đa mỗi user | 5.000 |
| Kết bạn / hủy bạn | Khoảng 10 triệu lượt/ngày |
| Độ mới | Kết bạn / hủy bạn được phản ánh vào kết quả tìm trong vòng tối đa 10 phút. (chốt thêm ở bước 1) Áp dụng như nhau cho cả hai phía và cho cả kết bạn lẫn hủy bạn: không có yêu cầu người chủ động hủy bạn phải thấy ngay |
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

### 3.1. Bước 1 (A6): Quan hệ giữa user

**Ý tưởng ban đầu của ứng viên:**

- Lưu vào NoSQL dạng key-value. Key là `(user_id, username)`, value là danh sách bạn của `user_id`.
- Truy vấn chính (lấy danh sách bạn của một user): O(1).
- User có tối đa 5.000 bạn, nên danh sách có tối đa 5.000 phần tử.
- Kết bạn / hủy bạn do service khác gửi sang: tìm theo hai `user_id` rồi thêm hoặc xóa phần tử tương ứng trong danh sách.

**Câu hỏi của interviewer, vòng 1:**

1. Khi duyệt đồ thị, từ một danh sách bạn bạn chỉ có các `user_id`. Với key là `(user_id, username)`, làm sao lấy danh sách bạn của một `user_id`? Mỗi phần tử trong danh sách chứa gì?
2. "O(1)" ở đây tính cái gì? Lấy danh sách của user có 50 bạn và của user có 5.000 bạn có cùng chi phí không? Thêm, xóa một phần tử thì độ phức tạp là bao nhiêu? Mỗi value lớn tối đa bao nhiêu byte?
3. Một lần kết bạn giữa A và B thay đổi những gì trong kho lưu trữ? Nếu bước sửa của A thành công còn bước sửa của B thất bại thì sao?
4. Hai thay đổi cùng lúc trên danh sách của cùng một user (ví dụ A kết bạn với B và với C gần như đồng thời) thì có mất cập nhật nào không?
5. Service khác có thể gửi lặp lại hoặc gửi sai thứ tự một sự kiện (ví dụ "hủy bạn" tới trước "kết bạn"). Kết quả có còn đúng không?
6. Tiêu chí "xử lý user có rất nhiều bạn": giới hạn 5.000 phần tử đã đủ chưa, hay còn vấn đề gì với user có 1.000 đến 5.000 bạn?

**Trả lời của ứng viên, vòng 1:**

1. Giữ key `(user_id, username)` để không phải thêm một map `user_id -> username`.
2. "O(1)" nghĩa là chỉ cần đọc ra set có sẵn. Đổi value từ list sang set để kiểm tra tồn tại dễ hơn.
3. Khi A kết bạn với B: thêm B vào set bạn của A và thêm A vào set bạn của B. Hai việc này phải cùng thành công hoặc cùng không: dùng Redis lock hoặc Lua script.
4. Giống câu 3: dùng Redis lock để tách hai lần ghi. Lock chậm, nên có thể chuyển sang ConcurrentHashSet.
5. Sự kiện sai thứ tự (hủy bạn tới trước kết bạn) và sự kiện lặp: kiểm tra phần tử có tồn tại trong set hay không rồi mới xử lý.
6. (chưa trả lời)

**Nhận xét và câu hỏi của interviewer, vòng 2:**

1. **Key:** Set bạn của A chứa gì: chỉ `user_id`, hay cả `(user_id, username)`?
   - Nếu chỉ chứa `user_id`: khi duyệt sang bạn của bạn, bạn ghép key `(user_id, username)` thế nào khi chưa biết `username`?
   - Nếu chứa cả `username`: user đổi tên thì phải sửa những gì, và sửa bao nhiêu chỗ?
2. **Độ phức tạp:** Câu trả lời mới tính số lần tra key. Số byte phải đọc và truyền về khi lấy set của user 50 bạn so với user 5.000 bạn là bao nhiêu? Thêm và xóa một phần tử trong set có độ phức tạp bao nhiêu?
3. **Nơi lưu:** Ý tưởng ban đầu là "NoSQL key-value", giờ là Redis. Redis là nơi lưu chính hay chỉ là bản sao? (Độ bền khi máy chết để sang bước 7, D3.)
4. **Tính nguyên tử:** Lua script và lock trên một instance Redis hoạt động được khi set của A và set của B nằm trên cùng một máy. Đến bước 3 (chia dữ liệu), hai set này có thể nằm trên hai máy khác nhau. Khi đó cách này còn dùng được không? (Có thể trả lời đầy đủ ở bước 3.) Ngoài ra, yêu cầu nào trong đề buộc hai thao tác phải nguyên tử?
5. **Ghi đồng thời:** Hãy mô tả chuỗi thao tác chính xác khi thêm B vào set của A. Đó là đọc, sửa rồi ghi lại, hay chỉ một lệnh? Race xảy ra ở đâu? ConcurrentHashSet nằm ở đâu: trong process của service hay trong kho lưu trữ? Nếu chạy nhiều instance service thì sao?
6. **Sai thứ tự, phản ví dụ:** Thực tế A kết bạn với B lúc t1, rồi hủy bạn lúc t2. Hệ thống nhận "hủy bạn" trước: B không có trong set nên bỏ qua. Sau đó nhận "kết bạn": B chưa có nên thêm vào. Kết quả cuối cùng là A và B vẫn là bạn, sai so với thực tế. Cách kiểm tra tồn tại xử lý được sự kiện lặp, nhưng chưa xử lý được sai thứ tự. Bạn sửa thế nào?
7. **User nhiều bạn:** Câu 6 vòng 1 vẫn còn mở.

**Trả lời của ứng viên, vòng 2:**

1. Ý tưởng ban đầu: mỗi phần tử chứa `(user_id, username)`, tiện trả luôn danh sách bạn kèm tên, nhưng cập nhật thông tin một user phải sửa nhiều chỗ. **Quyết định:** key chỉ là `user_id`, set chỉ chứa `user_id`. Thêm một map `user_id -> username` để lấy tên sau khi đã có `user_id`.
2. Set chỉ chứa `user_id`, mỗi `user_id` 4 byte: 50 bạn là 200 B, 5.000 bạn là 20 KB. Dùng hash set nên thêm, xóa một phần tử là O(1).
3. Trung bình 200 B mỗi set, 100 triệu user là 20 GB. Tùy yêu cầu p99 latency mà lưu vào Redis hoặc một NoSQL key-value trên đĩa như DynamoDB.
4. Yêu cầu quan hệ hai chiều: chỉ thêm được vào set của A mà không thêm được vào set của B thì thành quan hệ một chiều, sai yêu cầu. Vì thay đổi chỉ cần phản ánh trong 10 phút, chuyển sang CDC: thêm B vào set của A thành công thì bắn một sự kiện để job nền thêm A vào set của B. Không cần Redis lock hay Lua script.
5. Dùng set nên ghi thẳng vào set, không cần kiểm tra tồn tại trước: phần tử đã có thì set không thêm nữa. Xóa cũng idempotent.
6. Chưa hình dung ra tình huống nào xảy ra sai thứ tự.
7. Chưa hiểu câu hỏi "giới hạn 5.000 bạn đã đủ chưa".

**Nhận xét và câu hỏi của interviewer, vòng 3:**

Đã chốt: key `user_id`, set chứa `user_id`, map riêng `user_id -> username` (câu 1). Thêm, xóa O(1) và lệnh thêm, xóa trên set là idempotent, không cần đọc, sửa, ghi lại nên không có race (câu 2, câu 5).

1. **Số học:** `long` là 8 byte; 4 byte là `int` (32 bit, đủ cho 100 triệu ID). Với 4 byte: 200 B, 20 KB, 20 GB như bạn tính. Với 8 byte: 400 B, 40 KB, 40 GB (con số ở mục 2). Bạn chọn kiểu nào? 20 GB là dữ liệu thô. Khi lưu thành set trong Redis hay DynamoDB, mỗi phần tử tốn thêm bao nhiêu?
2. **Redis hay DynamoDB:** Bạn cần biết thêm con số nào để chọn? Có thể chốt sau khi có số lần đọc set trong một lần tìm (bước 2 và bước 4).
3. **CDC:** "Bắn một sự kiện" do ai làm? Nếu service ghi xong set của A rồi mới gửi sự kiện, process chết giữa hai việc đó thì sao? Job nền thêm A vào set của B thất bại thì sao? Trong khoảng thời gian set của A đã có B mà set của B chưa có A, kết quả tìm có bị ảnh hưởng không?
4. **Sai thứ tự xảy ra khi nào:** Interviewer chốt thêm: sự kiện kết bạn, hủy bạn được gửi qua message queue, giao ít nhất một lần, không đảm bảo thứ tự (đã thêm vào mục 1). Một vài tình huống:
   - Consumer xử lý "kết bạn" bị timeout nên sự kiện được retry. Trong lúc chờ retry, "hủy bạn" của cùng cặp đã được xử lý. Lần retry "kết bạn" tới sau.
   - Hai sự kiện của cùng một cặp nằm ở hai partition khác nhau, hoặc do hai consumer khác nhau xử lý.
   - Trong chính thiết kế CDC của bạn: sự kiện "thêm A vào set của B" xếp hàng chờ job nền, trong khi "hủy bạn" giữa A và B tới và được xử lý trước.
   - Hành vi người dùng: bấm kết bạn rồi hủy ngay trong vài giây, hoặc kết bạn, hủy rồi kết bạn lại.

   Với phản ví dụ ở vòng 2 (hủy bạn tới trước kết bạn), set cuối cùng phải đúng với thực tế. Bạn làm thế nào?
5. **User nhiều bạn, nói rõ câu hỏi:** Tiêu chí của bước này là "khi số quan hệ của một user rất lớn, truy vấn có còn chạy nhanh không". Giới hạn 5.000 chỉ chặn trường hợp xấu nhất; câu hỏi là với cách lưu của bạn, khoảng 1% user có 1.000 đến 5.000 bạn có gây vấn đề gì không. Có thể xét:
   - Đọc set của một user như vậy tốn bao nhiêu, so với p99 1 giây?
   - Set của những user này có bị đọc thường xuyên hơn set của user trung bình không? Vì sao?

   Trả lời "không có vấn đề vì ..." kèm con số cũng được.

**Trả lời của ứng viên, vòng 3:**

1. (chưa trả lời)
2. (để sau, khi có số lần đọc set ở bước 2 và bước 4)
3. - **Kết bạn:** hai phía phải thấy như nhau. Bỏ cách "ghi set của A rồi bắn sự kiện". Dùng một sự kiện kết bạn, hai consumer cùng xử lý: một consumer thêm B vào set của A, consumer kia thêm A vào set của B.
   - **Hủy bạn:** người chủ động hủy bắt buộc phải thấy, người còn lại không bắt buộc. Xử lý lần lượt: xóa khỏi set của người chủ động trước, sau đó mới xóa khỏi set của người còn lại. (Ứng viên viết "thêm vào set", hiểu là xóa khỏi set.)
   - Với cách lưu hiện tại, không phân biệt được một cặp lệch đang thêm dở hay đang xóa dở. **Quy tắc:** A và B chỉ là bạn khi set của A có B **và** set của B có A. Nếu lệch (một set có, một set không) thì không coi là bạn: đang thêm dở thì chưa là bạn, đang xóa dở thì coi như đã xóa xong.
4. Thêm timestamp vào sự kiện để biết sự kiện nào xảy ra trước, sự kiện nào xảy ra sau. Nếu đã xử lý sự kiện xảy ra sau thì khi gặp sự kiện xảy ra trước sẽ bỏ qua.
5. - Thực tế thêm một bạn vào set phải đọc toàn bộ set để so sánh, nên là O(n), không phải O(1).
   - Set của user có nhiều bạn bị đọc thường xuyên hơn, vì khi tìm đường thường sẽ đi qua họ.

**Nhận xét và câu hỏi của interviewer, vòng 4 (chờ ứng viên trả lời):**

Làm rõ yêu cầu: đề không yêu cầu người chủ động hủy bạn phải thấy ngay. Cả kết bạn lẫn hủy bạn, cho cả hai phía, chỉ cần phản ánh trong 10 phút (đã thêm vào mục 1).

Đã chốt: một sự kiện kết bạn, mỗi phía một consumer ghi vào set của phía đó. Quy tắc: A và B chỉ là bạn khi hai set đều chứa nhau, cặp lệch không coi là bạn. Set của user nhiều bạn bị đọc thường xuyên hơn vì nhiều đường đi qua họ.

1. **Số học (vòng 3, câu 1) vẫn mở:** `int` hay `long`? Khi lưu thành set, mỗi phần tử tốn thêm bao nhiêu?
2. **Quy tắc "hai set đều chứa nhau":**
   - Khi duyệt đồ thị, từ set của X bạn thấy Y. Làm sao biết cạnh X–Y có bị lệch không? Phải đọc thêm gì, và mỗi lần tìm phải đọc thêm bao nhiêu lần? (Con số cụ thể có thể đặt ở bước 2 và bước 4, nhưng ghi nhận chi phí này ở đây.)
   - Với quy tắc này, khi hủy bạn, thứ tự "xóa phía người chủ động trước" có còn cần không?
   - Message queue giao một sự kiện cho hai consumer bằng cách nào? Consumer phía A xử lý xong và xác nhận, còn consumer phía B chưa xong thì queue có giao lại cho phía B không?
   - Consumer phía B lỗi lặp lại, không ghi được: cặp lệch mãi, A và B không bao giờ là bạn dù thực tế là bạn. Bạn phát hiện và xử lý thế nào? Yêu cầu 10 phút có bị vi phạm không?
3. **Timestamp:**
   - Timestamp do ai gán, theo đồng hồ của máy nào? Hai sự kiện của cùng một cặp do hai máy khác nhau tạo ra, đồng hồ hai máy lệch nhau thì sao?
   - Thông tin "đã xử lý sự kiện xảy ra sau" lưu ở đâu? Set hiện chỉ chứa `user_id`. Chạy lại phản ví dụ vòng 2: "hủy bạn" (t2) tới trước, set của A không có B nên không có gì để xóa. Sau đó "kết bạn" (t1) tới: dựa vào đâu để biết đã có một sự kiện t2 > t1?
   - Kết bạn, hủy bạn, rồi kết bạn lại (t1 < t2 < t3), ba sự kiện tới theo thứ tự t3, t1, t2. Set cuối cùng có đúng không?
   - Chuỗi thao tác bây giờ là: đọc timestamp đã lưu, so sánh, rồi ghi. Hai sự kiện của cùng một cặp được xử lý cùng lúc trên cùng một set thì sao? (Vòng 2, câu 5 không có race vì chỉ có một lệnh ghi.)
   - Lưu thêm timestamp thì dung lượng ở mục 2 thay đổi thế nào?
4. **O(1) hay O(n):** Hash set kiểm tra tồn tại và thêm phần tử trong O(1) trung bình, không so sánh lần lượt từng phần tử; đó là lý do đổi từ list sang set ở vòng 1. Hãy tách hai thứ: số phép so sánh, và số byte kho lưu trữ phải đọc, ghi. Kho bạn chọn, khi thêm một phần tử vào value, chỉ ghi phần tử đó hay đọc rồi ghi lại toàn bộ value? Với set 5.000 phần tử, một lần kết bạn tốn bao nhiêu byte?
5. **User nhiều bạn, cần con số:**
   - Đọc set của user 5.000 bạn tốn bao nhiêu byte và bao nhiêu thời gian, nếu đọc từ RAM, qua mạng, hoặc từ đĩa? So với p99 1 giây thì sao?
   - "Đọc thường xuyên hơn" là bao nhiêu? Một lần tìm có khả năng đọc set của bao nhiêu user như vậy?
   - Kết luận: cách lưu hiện tại có vấn đề với nhóm user này hay không?
