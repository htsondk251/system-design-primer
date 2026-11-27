# Mô phỏng phỏng vấn: Thiết kế Twitter timeline và search

**Trạng thái:** đã xong yêu cầu và ước lượng, đã xong thiết kế chức năng (API, service, dữ liệu, luồng, luồng riêng cho influencer). Vòng 2 đã chốt cursor, sorted set, lưu `tweet_id` kèm cache nội dung, Snowflake, giới hạn `influencer_tweets`. Vòng 3 đã chốt notification influencer qua topic (FCM, opt-in), dung lượng sorted set 7,2 TB. Vòng 4 chốt lại số liệu follow (1.000 influencer, k khoảng 10), `device_tokens`, push cho user thường. Còn mở: số lệnh Redis/s, hot key, query SQL trên đường đọc, cache nội dung tweet, khoảng trống khi `influencer_tweets` hết phần tử, sharding và cache miss, lưu subscription và opt-in của user thường, email digest. Chưa giải quyết phần phi chức năng còn lại. Chưa xem lời giải trong `solutions/system_design/twitter/README.md` (xem sau khi tự thiết kế xong).

## 1. Yêu cầu

Đề bài: thiết kế timeline và tìm kiếm của Twitter (tương tự Facebook feed / Facebook search).

### Yêu cầu chức năng

- User đăng tweet. Hệ thống đẩy tweet tới followers, gửi push notification và email.
- User xem user timeline (hoạt động của chính user đó).
- User xem home timeline (hoạt động của những người user đang follow).
- User tìm kiếm theo từ khóa.
- Tính sẵn sàng cao.

### Ngoài phạm vi

- Đẩy tweet sang Firehose và các stream khác.
- Lọc tweet theo cài đặt hiển thị (ẩn @reply, ẩn retweet).
- Analytics.

### Yêu cầu phi chức năng

| Tiêu chí | Yêu cầu |
|---|---|
| Người dùng hoạt động | 100 triệu |
| Tweet mới | 500 triệu/ngày |
| Fanout trung bình | 10 lượt giao/tweet |
| Lượt đọc | 250 tỷ/tháng |
| Lượt search | 10 tỷ/tháng |
| Phân bố lưu lượng | Không đều |
| Đăng tweet | Phải nhanh, kể cả fanout (trừ user có hàng triệu follower) |
| Xem timeline, search | Phải nhanh |
| Hệ thống | Đọc nhiều hơn ghi nhiều |

### Phạm vi và yêu cầu chốt thêm với interviewer

- Search chỉ tìm tweet (không tìm user).
- Hai loại timeline: user timeline (hoạt động của chính user đó) và home timeline (hoạt động của người mình follow).
- Ứng viên tự mở rộng: đăng ký (`/register`) và xóa tweet nằm ngoài danh sách yêu cầu gốc.

### Yêu cầu phi chức năng bổ sung (interviewer chốt)

| Tiêu chí | Yêu cầu |
|---|---|
| Latency timeline (home và user) | p99 dưới 200 ms, tính phía server |
| Latency search | p99 dưới 500 ms |
| Latency đăng tweet | p99 dưới 500 ms, chỉ tính đến lúc lưu tweet và nhận ack. Fanout, notification, email chạy bất đồng bộ nên không tính |
| Tính nhất quán | Eventual consistency. Tweet hiện trên home timeline của follower trễ vài giây là được. Search index trễ tối đa khoảng 1 phút là được. Tác giả phải thấy tweet của mình ngay (read-your-writes) |
| Tính sẵn sàng | Cao. Khi lỗi, thà trả timeline cũ còn hơn không trả gì |
| Hệ số cao điểm | Gấp 5 lần trung bình |

## 2. Ước lượng

Giả định của ứng viên: 1 năm = 360 ngày, lưu 5 năm, mỗi tweet 1 KB (id, author_id, created_at, text, image_url), 10% tweet có 1 ảnh trung bình 500 KB.

| Đại lượng | Cách tính | Kết quả |
|---|---|---|
| Ghi trung bình (tweet/s) | 500 triệu / 86.400 | Khoảng 6.000/s |
| Fanout trung bình (lượt giao/s) | 6.000 × 10 | Khoảng 60.000/s (interviewer tính, ứng viên chưa tự làm) |
| Đọc trung bình (lượt/s) | 250 tỷ / 2,6 triệu giây | Khoảng 100.000/s |
| Search trung bình (lượt/s) | 10 tỷ / 2,6 triệu giây | Khoảng 4.000/s |
| Cao điểm (hệ số 5) | | Khoảng 30.000 tweet/s, 500.000 đọc/s, 20.000 search/s |
| Tweet/năm | 500 triệu × 360 | 180 tỷ |
| Dung lượng text/năm | 180 tỷ × 1 KB | 180 TB (5 năm: 900 TB) |
| Dung lượng ảnh/năm | 18 tỷ ảnh × 500 KB | 9 PB (5 năm: 45 PB) |
| Dung lượng home timeline | 100 triệu user × 600 mục × 1 KB | 60 TB |

Nhận xét: ảnh gấp 50 lần text nên nằm ngoài database (object store, CDN).

## 3. Thiết kế

Đây là thiết kế của ứng viên ở vòng 1 (chỉ thỏa yêu cầu chức năng, phần phi chức năng bàn sau).

### API

- `/register`: tạo user, lưu `(id, user_name)`.
- `/follow`: `follow(follower_id, followee_id)`.
- `/post`: `create(text, images)`, trả về `tweet_id`.
- `/get/timeline/{user_id}` (user timeline): trả tweet của user đó theo thứ tự thời gian giảm dần, phân trang bằng cursor (không dùng offset), tối đa 600 kết quả (30 page).
- `/get/timeline` (home timeline): trả tweet của những người mình follow, mỗi page 20 tweet, giới hạn 600 kết quả. Cursor là `created_at` của tweet cuối page trước. Mỗi lần gọi lấy tối đa 20 phần tử (có `created_at < cursor`) từ `home_timeline_tweet` của user và từ `influencer_tweets` của từng influencer user đang follow, rồi k-way merge, dừng khi đủ 20 tweet. Kết quả merge chỉ dùng để trả về, không ghi ngược vào NoSQL (sửa so với bản đầu).
- `/delete`: ngoài phạm vi, bỏ qua.

### Kiến trúc

- **user-service** kèm một relational database: bảng user và bảng follow.
- **post-service** kèm một relational database cho tweet. Ảnh lưu trên S3, database chỉ giữ URL.
- **Debezium** đọc log của database tweet và publish tweet mới lên message queue.
- **timeline-service** nhận tweet từ queue, tra bảng follow để tìm follower của tác giả, thêm tweet vào home timeline của từng follower. Home timeline lưu trong NoSQL dạng key-value (ví dụ Redis): `user_id` → danh sách tweet của những người user đó follow.
- **search-service** nhận tweet từ queue, xử lý rồi lưu vào Elasticsearch.
- User thường: timeline-service, sau khi lưu xong home timeline, tự publish một message lên một queue dạng topic. **notification-service** và **mail-service** subscribe topic đó để gửi push notification và email.
- Influencer (sửa so với bản đầu): mỗi influencer có một topic riêng, follower subscribe vào topic đó. Khi influencer đăng tweet, publish một notification lên topic của họ, notification-service và mail-service gửi tới các subscriber.
- **influencer_tweets** (key-value): danh sách tweet của influencer, sắp xếp theo thời gian giảm dần. Xem luồng influencer bên dưới.

### Dữ liệu

- `user(id, user_name, is_influencer)`. `is_influencer` là boolean. Tiêu chí chưa cố định (ví dụ từ 1 triệu hoặc 10 triệu follower), ứng viên cho là không quan trọng. Index `(id, is_influencer)`.
- `follow(follower_id, followee_id)`: mỗi dòng là một quan hệ "follower_id follow followee_id". Hai index riêng:
  - `(followee_id)`: trong `/post`, timeline-service (luồng user thường) tìm follower của tác giả bằng điều kiện `followee_id = author_id`.
  - `(follower_id)`: trong `/get/timeline`, tìm các followee của user bằng điều kiện `follower_id = user_id`.
- `influencer_tweets` (key-value): `influencer_id` → danh sách tweet của influencer đó, sắp xếp theo thời gian giảm dần. Giới hạn số phần tử chưa chốt, ứng viên định giới hạn theo thời gian (giữ 5 hoặc 10 ngày).
- Số liệu interviewer cung cấp: influencer đăng trung bình 10 tweet/ngày, ngày cao điểm tới 50 tweet/ngày. Khoảng 0,1% user là influencer (khoảng 100.000 người).
- `tweet(id, user_id, text, image_url, created_at)`, có index `(user_id, created_at)` (sửa so với bản đầu chỉ có `user_id`): user timeline đọc thẳng theo index, không phải sort.
- Home timeline (NoSQL key-value, ví dụ Redis): `user_id` → danh sách tweet theo thời gian giảm dần, tối đa 600 mục. Ứng viên tính 100 triệu user × 600 × 1 KB = 60 TB nếu mỗi mục là một tweet đầy đủ 1 KB.

### Luồng xử lý

- **Đăng tweet:** `/post` → post-service lưu ảnh lên S3 → lưu tweet và URL ảnh vào database → trả `tweet_id`. Sau khi transaction commit, Debezium đọc log và publish lên queue → timeline-service và search-service xử lý bất đồng bộ. Sau khi lưu tweet vào home timeline của các follower, timeline-service tự publish message lên topic → notification-service gửi push notification, mail-service gửi email.
- **Fanout trong timeline-service:** nhận tweet mới → query xem tác giả có phải influencer không, kèm danh sách follower.
  - User thường: trả về danh sách follower, thêm tweet vào home timeline của từng follower.
  - Influencer: trả về danh sách follower rỗng (không fanout), thêm tweet vào `influencer_tweets`.
- **User timeline:** truy vấn bảng tweet theo `user_id` bằng index, sắp xếp theo thời gian giảm dần, phân trang bằng cursor.
- **Home timeline:** query các followee của user, lấy ra những followee là influencer. Với `home_timeline_tweet` của user và `influencer_tweets` của từng influencer đó, lấy 20 phần tử có `created_at < cursor`, k-way merge, dừng khi đủ 20. Trả về, không ghi lại. Giới hạn 600 mục. Ảnh hưởng tới latency p99 < 200 ms: ứng viên sẽ xử lý ở phần phi chức năng.

### Vấn đề ứng viên đã nêu, chưa giải quyết

- (a) Sinh `tweet_id` không trùng khi có nhiều instance (6.000 tweet/s).
- (b) Một database không chứa hết tweet, cần partition/sharding. (a) và (b) bàn ở phần phi chức năng.
- (c) Xử lý ở timeline-service cho user có nhiều follower: đã có thiết kế (cờ `is_influencer`, `influencer_tweets`, merge khi đọc). Còn mở: giới hạn của `influencer_tweets`.

### Nhận xét của interviewer sau khi ứng viên sửa thiết kế

Bản đầu có ba lỗi: đường đọc có ghi (read-modify-write gây race với fanout), merge lặp lại gây trùng tweet, notification của influencer rỗng. Bản sửa:

- **Đã giải quyết:** k-way merge không ghi ngược, hết race và hết trùng. Index `(user_id, created_at)` đúng hướng.
- **Còn hở ở home timeline:**
  1. Cursor chỉ có `created_at`: hai tweet cùng timestamp (nhất là từ nhiều user khác nhau) có thể bị bỏ sót hoặc lặp ở ranh giới page. Cần cursor dạng `(created_at, tweet_id)` hoặc ID sắp xếp được theo thời gian.
  2. "Lấy 20 phần tử có `created_at < cursor`" cần cấu trúc có truy vấn theo khoảng. Redis list không làm được điều này, sorted set (score = thời gian) thì được. Cần chốt cấu trúc dữ liệu.
  3. Đường đọc vẫn cần danh sách influencer mà user follow (hiện là query SQL theo `follower_id`), và số list cần đọc là k. Chưa ước lượng k, chưa tính số lệnh Redis/s ở 500.000 đọc/s, và `influencer_tweets` của influencer nổi tiếng là hot key.
  4. Chưa nói mục home timeline là tweet đầy đủ hay chỉ `tweet_id` (cần thêm bước lấy nội dung).
- **Notification cho influencer:** "subscribe topic" chuyển bài toán fanout sang notification-service chứ không làm nó biến mất. Chưa rõ subscribe có khác follow không, tức là có opt-in không (xem câu hỏi vòng 2). Luồng user thường vẫn phụ thuộc timeline-service xong mới notify.

### Vòng 2: ứng viên trả lời các điểm còn hở

Quyết định của ứng viên:

1. Cursor là `(created_at, tweet_id)`.
2. Home timeline chuyển sang Redis sorted set, score theo `(created_at, tweet_id)`.
3. Giả định mới: mỗi user follow trung bình 100 người, 0,1% là influencer. Ứng viên kết luận trung bình chỉ đọc 1 list `home_timeline_tweet` và 1 list `influencer_tweets`, mỗi list tối đa 20 phần tử (đủ cho k-way merge một page). Hot key: thêm cache để giảm tải DB.
4. Mục home timeline chỉ lưu `tweet_id` (khoảng 8 byte): 100 triệu × 600 × 8 B = 480 GB. Thêm cache `tweet_id` → nội dung tweet. Lý do ứng viên đưa ra: trường hợp xấu 600 bản ghi không nằm trong RAM, đọc từ SATA SSD sẽ vượt 200 ms.
5. Notification cho influencer: ứng viên hỏi lại bối cảnh (chưa trả lời).
- (a) Sinh ID bằng Twitter Snowflake.
- (b) Sharding: mới nghĩ tới shard theo `user_id`, tweet đi theo `user_id` của tác giả. Để sau.
- (c) Giới hạn `influencer_tweets` ở 100 phần tử.

Nhận xét của interviewer:

- **Đạt:** (1), (a), (c) đúng hướng. Đọc tối đa 20 phần tử mỗi list là đúng. Lưu `tweet_id` thay vì tweet đầy đủ là đúng (giảm từ 60 TB xuống khoảng 0,5 TB dữ liệu thô).
- **(1) và (a) chồng nhau:** Snowflake ID có 41 bit timestamp ở đầu nên đã sắp xếp được theo thời gian. Cursor chỉ cần `tweet_id`, không cần `created_at` riêng.
- **(2) Score của sorted set là số thực 64 bit (double):** chỉ biểu diễn chính xác số nguyên tới 2^53. Không gộp được `(created_at, tweet_id)` vào một score, và Snowflake ID 64 bit cũng không vừa. Cách thường dùng: score = timestamp (ms), member = `tweet_id`. Các phần tử cùng score được Redis xếp theo thứ tự từ điển của member.
- **(2) Dung lượng thực của sorted set:** sorted set trên 128 phần tử (mặc định) chuyển sang skiplist, mỗi phần tử tốn vài chục byte overhead chứ không phải 8 byte. 480 GB là dữ liệu thô, dung lượng thật có thể gấp nhiều lần. Cần ước lượng lại hoặc đo.
- **(3) Giả định không nhất quán:** 100 triệu user × 100 followee = 10 tỷ quan hệ follow. 100.000 influencer, mỗi người ít nhất 1 triệu follower, cần ít nhất 100 tỷ quan hệ. Vậy các số liệu đang mâu thuẫn. Influencer chiếm phần lớn quan hệ follow (theo định nghĩa), nên tỷ lệ influencer trong danh sách followee của một user cao hơn nhiều so với 0,1%. k thực tế lớn hơn 1. Cần chốt lại số liệu, ước lượng k, rồi tính số lệnh Redis/s ở 500.000 đọc/s.
- **(3) Vẫn chưa xử lý:** query SQL lấy danh sách influencer user đang follow trên mỗi lần đọc.
- **(3) Hot key:** `influencer_tweets` đã nằm trong Redis. Vấn đề là một shard Redis bị dồn traffic của một key, không phải tải DB. "Cache để giảm tải DB" chưa giải quyết đúng chỗ.
- **(4) Lý do cần cache chưa đúng:** mỗi page chỉ lấy 20 tweet chứ không phải 600. Đọc ngẫu nhiên trên SSD khoảng 0,1 ms/lần, 20 lần chỉ vài ms. Lý do thật là throughput: 500.000 đọc/s × 20 tweet = 10 triệu lượt tra tweet/s lúc cao điểm, DB không chịu nổi. Chưa ước lượng kích thước cache nội dung tweet. Nên dùng MGET để lấy 20 tweet trong một round trip.
- **(4) và (b) phụ thuộc nhau:** nếu shard tweet theo `user_id`, cache miss chỉ có `tweet_id` thì không biết tweet nằm ở shard nào. Cần lưu kèm `author_id` hoặc chọn khóa shard khác.
- **(c) Cần tính hệ quả:** 100 phần tử là khoảng 2 ngày (lúc cao điểm 50 tweet/ngày) tới 10 ngày (trung bình 10 tweet/ngày). User cuộn sâu (gần 600 mục) có thể đi quá phạm vi đó. Chưa nói khi đó thì đọc từ đâu. Bộ nhớ không phải vấn đề: 100.000 × 100 × 8 B = 80 MB.

### Vòng 3

Bối cảnh interviewer cung cấp về notification:

- Follow chỉ làm tweet hiện trên home timeline, không tự gửi push cho từng tweet.
- Muốn nhận push mỗi khi một người đăng tweet, user phải tự bật (opt-in, ví dụ bấm chuông) cho từng người. Số người bật ít hơn nhiều so với số follower, nhưng influencer lớn vẫn có thể có hàng trăm nghìn tới vài triệu người bật.
- Email là bản tóm tắt định kỳ (digest), không gửi theo từng tweet, không cần real-time.
- Push trễ vài giây tới vài chục giây là chấp nhận được.

Quyết định của ứng viên:

1. Notification cho influencer: follower đã opt-in subscribe vào một topic (ví dụ Firebase Cloud Messaging). Khi influencer đăng tweet, publish một notification lên topic, Firebase tự push tới các subscriber. Trễ vài chục giây, hoặc 100 đến 200 người trên 1 triệu không nhận được, là chấp nhận được. Opt-in giảm tải cho việc push.
2. Ứng viên chưa hiểu vì sao số liệu follow mâu thuẫn (interviewer giải thích bên dưới).
3. Ứng viên cho rằng 500.000 lượt đọc/s thường dồn vào một shard (một tweet viral), nên coi như toàn bộ đọc từ cache.
4. Sorted set trên 128 phần tử dùng skiplist, mỗi phần tử khoảng 120 byte: 100 triệu × 600 × 120 B = 7,2 TB cho home timeline.
5. User cuộn hết 600 tweet (30 page) là hiếm. Khi đó hiển thị "không còn bài mới".
6. Ứng viên hỏi cụ thể vấn đề sharding và cache miss là gì (interviewer giải thích bên dưới).

Interviewer giải thích:

- **Mâu thuẫn số liệu follow:** tổng số quan hệ follow tính được theo hai cách và hai cách phải bằng nhau. Tính từ phía người follow: 100 triệu user × 100 followee = 10 tỷ quan hệ. Tính từ phía người được follow: riêng 100.000 influencer × ít nhất 1 triệu follower đã là 100 tỷ quan hệ, lớn hơn tổng. Không thể cùng đúng.
- **Ảnh hưởng tới k:** số influencer trung bình một user follow = (số quan hệ trỏ tới influencer) / (số user). Với 100 tỷ quan hệ trỏ tới influencer: 100 tỷ / 100 triệu = 1.000 influencer mỗi user, lớn hơn cả 100 followee. Giả định "0,1% followee là influencer" (k khoảng 0,1) không đứng được. Influencer là người có nhiều follower nhất, nên họ chiếm tỷ lệ lớn trong danh sách followee của mỗi user. Phải chỉnh lại ít nhất một con số (ngưỡng influencer, số influencer, hoặc số followee trung bình) rồi tính lại k.
- **Sharding và cache miss:** tweet shard theo `user_id` của tác giả, home timeline chỉ chứa `tweet_id`. Khi cache nội dung bị miss với một `tweet_id`, service phải tìm tweet trong DB, nhưng không biết shard nào chứa tweet. Shard được chọn theo `author_id`, mà `author_id` không suy ra được từ `tweet_id`. 10 bit machine id trong Snowflake là id của máy sinh ID, không phải shard chứa tweet. Nếu không có thêm thông tin, phải hỏi tất cả shard (scatter-gather). Ví dụ có 100 shard thì một lần miss thành 100 query, và ở lưu lượng cao điểm số query này nhân lên rất lớn.

Nhận xét của interviewer:

- **(1) Đạt:** dùng dịch vụ có sẵn để fanout notification là hợp lý, trade-off "best effort" phù hợp yêu cầu. Còn mở:
  - Đồng bộ subscription: bật/tắt chuông, unfollow, user có nhiều thiết bị (mỗi thiết bị một token). Thông tin này lưu ở đâu, ai gọi subscribe/unsubscribe.
  - FCM giới hạn số topic một app instance subscribe được (2.000 topic theo tài liệu FCM, cần kiểm tra lại).
  - Chưa nói user thường dùng cơ chế nào. Luồng hiện tại vẫn notify sau khi timeline-service fanout xong, và vẫn chưa có luồng gửi email digest.
- **(3) Chưa đúng:** 500.000 lượt đọc/s là tổng lượt đọc home timeline của mọi user lúc cao điểm, không phải lượt đọc một tweet. Các lượt đọc này trải trên nhiều shard theo `user_id`. Mọi dữ liệu đường đọc đã nằm trong Redis, nên "đọc từ cache" không giảm được gì. Câu hỏi là số lệnh Redis/s tổng cộng (500.000 × (1 sorted set + k list influencer + 1 MGET nội dung)), và tải dồn lên shard chứa key nóng (`influencer_tweets` của influencer lớn, nội dung của tweet viral). Một instance Redis chịu cỡ 100.000 lệnh/s. Vẫn chưa xử lý query SQL lấy danh sách influencer mà user follow trên mỗi lần đọc.
- **(4) Đạt về số học:** 7,2 TB đúng theo giả định 120 B/phần tử. Chưa ước lượng kích thước cache nội dung tweet.
- **(5) Chấp nhận** với trường hợp cuộn hết 600 mục. Nhưng vấn đề nằm ở chỗ khác: `influencer_tweets` giữ 100 phần tử, tức chỉ 2 đến 10 ngày, trong khi 600 mục của home timeline có thể trải dài hơn. Khi cursor cũ hơn phần tử cuối của `influencer_tweets` mà home timeline vẫn còn tweet, merge vẫn trả kết quả bình thường nhưng thiếu tweet của influencer trong khoảng thời gian đó. User không thấy "không còn bài mới" mà thấy timeline bị thiếu bài, không có thông báo gì. Cuộn ngược 2 ngày (influencer đăng 50 tweet/ngày) không hiếm.

### Vòng 4

Quyết định của ứng viên (chốt tạm, các mục còn lại xem sau):

1. **Số liệu follow:** giữ ngưỡng influencer là 1 triệu follower, giảm số influencer từ 100.000 xuống 1.000 người. Kết luận: k khoảng 10 influencer mỗi user.
2. **Notification:**
   - User thường (ít follower): query danh sách follower, duyệt từng người và gửi push.
   - Token thiết bị lưu trong bảng `device_tokens(user_id, token)`.
   - Influencer: không lưu subscription phía hệ thống. Khi user bật/tắt chuông hoặc unfollow thì gọi subscribe/unsubscribe FCM topic.

Nhận xét của interviewer:

- **(1) Đạt về số học:** 1.000 × 1 triệu = 1 tỷ quan hệ trỏ tới influencer, nằm trong tổng 10 tỷ. Trung bình 1 tỷ / 100 triệu = 10 influencer mỗi user. Lưu ý: 1 triệu là ngưỡng dưới, nên 10 là cận dưới của k. Influencer có nhiều follower hơn ngưỡng sẽ làm k tăng. Với k = 10, mỗi lần đọc home timeline phải đọc 1 sorted set và khoảng 10 list `influencer_tweets`. Số lệnh Redis/s vẫn chưa tính (mục mở).
- **(2) Mâu thuẫn với bối cảnh vòng 3:** follow không tự gửi push cho từng tweet, push chỉ gửi cho người đã bật chuông. Luồng user thường đang push cho mọi follower. Cần làm rõ: lấy danh sách người đã bật chuông của user thường từ đâu?
- **(2) Không lưu subscription của influencer, còn các câu hỏi sau:**
  - User đăng nhập trên thiết bị mới (token mới) thì subscribe lại những topic nào? Lấy danh sách đó từ đâu?
  - App hiển thị trạng thái chuông (bật hay tắt) trên nhiều thiết bị bằng dữ liệu nào?
  - Một user vượt ngưỡng 1 triệu follower (trở thành influencer) thì những người đã bật chuông với họ được chuyển sang topic như thế nào?
  - Token hết hạn hoặc bị thu hồi thì `device_tokens` được dọn thế nào?
- **(2) Chưa có luồng email digest.**

## 4. Câu hỏi cần tự trả lời

- Search index xây thế nào (inverted index), cập nhật gần real-time ra sao?
- Tính nhất quán: chấp nhận eventual consistency ở đâu?
- Nếu một node cache/DB chết thì chuyện gì xảy ra?

## 5. Chấm điểm

(Điền sau khi xong, so sánh với lời giải.)
