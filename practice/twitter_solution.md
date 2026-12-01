# Lời giải hoàn chỉnh: Thiết kế Twitter timeline và search

Tài liệu này tổng hợp thiết kế của ứng viên (từ `practice/twitter.md`, vòng 1 đến 6), kèm phần bổ sung cho các mục còn thiếu hoặc chưa triệt để. Mỗi mục ghi rõ **[giữ]** (giữ nguyên thiết kế của ứng viên), **[sửa]** (sửa lại) hoặc **[mới]** (bổ sung). Các con số ước lượng là điểm xuất phát, cần đo lại bằng benchmark.

Lời giải tham chiếu của sách: `solutions/system_design/twitter/README.md`.

## 1. Yêu cầu

### Chức năng
- User đăng tweet, hệ thống đẩy tới follower, gửi push và email.
- User timeline (tweet của chính user).
- Home timeline (tweet của người mình follow).
- Search từ khóa (chỉ tìm tweet).
- Sẵn sàng cao.

Ngoài phạm vi: Firehose, lọc theo visibility, analytics, xóa tweet.

### Phi chức năng

| Tiêu chí | Yêu cầu |
|---|---|
| Quy mô | 100 triệu user hoạt động thường xuyên, 500 triệu tweet/ngày, fanout trung bình 10 |
| Đọc / search | 250 tỷ đọc/tháng, 10 tỷ search/tháng |
| Cao điểm | Gấp 5 lần trung bình |
| Latency | Timeline p99 dưới 200 ms, search p99 dưới 500 ms, đăng tweet p99 dưới 500 ms (đến lúc ack) |
| Nhất quán | Eventual. Home timeline trễ vài giây, search trễ tối đa 1 phút. Tác giả thấy tweet của mình ngay |
| Sẵn sàng | Khi lỗi, thà trả timeline cũ còn hơn không trả gì |

## 2. Ước lượng

| Đại lượng | Trung bình | Cao điểm |
|---|---|---|
| Tweet ghi | 6.000/s | 30.000/s |
| Lượt fanout (tweet của user thường) | 60.000/s | 300.000/s |
| Lượt đọc timeline | 100.000/s | 500.000/s |
| Search | 4.000/s | 20.000/s |

Dung lượng:

| Dữ liệu | Cách tính | Kết quả |
|---|---|---|
| Tweet (text) mỗi năm | 180 tỷ × 1 KB | 180 TB (5 năm: 900 TB) |
| Ảnh mỗi năm | 18 tỷ ảnh × 500 KB | 9 PB, nằm ở object store và CDN |
| Home timeline (thô) | 100 triệu × 600 × 8 B | 480 GB |
| Home timeline (thực, listpack, khoảng 20 B/phần tử) | 100 triệu × 600 × 20 B | khoảng 1,2 TB |
| `influencer_tweets` | 1.000 × 600 × 8 B | 4,8 MB |
| Quan hệ follow | 100 triệu user × 100 followee | 10 tỷ dòng, 2 bản (xem mục 4.2) |

**Số liệu follow nhất quán [giữ, đã sửa ở vòng 3, 4]:** ngưỡng influencer là 1 triệu follower, khoảng 1.000 influencer, tổng 1 tỷ quan hệ trỏ tới influencer, mỗi user follow trung bình k = 10 influencer. 10 là cận dưới vì ngưỡng 1 triệu là ngưỡng dưới.

## 3. Kiến trúc tổng thể

```
Client -> CDN (ảnh) / Load Balancer -> Web Server (reverse proxy)
  -> Write API / Read API / Search API
        |
        +-> post-service  --(shard theo author_id)--> SQL tweet shards (master + replica)
        |        |                                  \-> S3 (ảnh)
        |        \-> Debezium -> Kafka (topic `tweets`, partition theo author_id)
        |                          |-> timeline-service (fanout)  -> Redis home timeline
        |                          |-> search-service            -> Elasticsearch
        |                          \-> notification-service      -> FCM
        +-> user-service -> SQL user, follow_by_follower, follow_by_followee
        +-> timeline-service (đọc) -> Redis timeline + cache nội dung tweet + RAM app
```

Thành phần chính [giữ]: user-service, post-service, Debezium + Kafka, timeline-service, search-service, notification-service, mail-service. Federation (tách DB theo chức năng) đã có sẵn ở thiết kế này.

## 4. Dữ liệu và sharding

### 4.1 Tweet ID kèm shard (Snowflake kiểu Instagram) [sửa]

Vòng 2 ứng viên chọn Snowflake chuẩn (10 bit machine id), nhưng machine id là id của máy sinh ID, không cho biết tweet nằm ở shard nào. Vòng 6 ứng viên đề xuất lưu thêm `author_id`. Cách gọn hơn và đúng với ý nghĩ của ứng viên: **thay 10 bit machine id bằng 10 bit logical shard id**. Tra shard từ một dải bit trong `tweet_id`: đúng.

```
 63      62                      22 21        12 11          0
+----+-------------------------+------------+--------------+
| 0  |  41 bit: ms từ epoch    | 10 bit:    | 12 bit:      |
|    |  (khoảng 69 năm)        | logical    | sequence     |
|    |                         | shard id   | (0..4095)    |
+----+-------------------------+------------+--------------+
```

- `logical_shard = hash(author_id) mod 1024` (ví dụ dùng `author_id mod 1024`).
- `sequence` lấy từ **sequence của chính DB shard đó** (`nextval mod 4096`). Như vậy ID duy nhất theo (ms, shard, sequence) dù có nhiều Write API instance cùng ghi một shard. Nếu dùng bộ đếm trong từng instance như Snowflake gốc thì hai instance cùng ghi vào một shard sẽ đụng ID.
- ID tăng dần theo thời gian (41 bit timestamp nằm trên cùng), nên sắp xếp theo `tweet_id` cũng là sắp xếp theo thời gian. Cursor chỉ cần `tweet_id`, không cần `created_at` riêng.
- Công thức: `ts = id >> 22`, `logical_shard = (id >> 12) & 0x3FF`, `seq = id & 0xFFF`.

**Logical shard và physical shard.** Có 1.024 logical shard, ánh xạ sang các DB vật lý qua một bảng `shard_map(logical_shard -> db_host)` (lưu ở config service/ZooKeeper, cache ở app). Ví dụ 256 DB vật lý, mỗi DB giữ 4 logical shard liền nhau. Khi cần mở rộng thì chuyển logical shard sang DB mới và sửa `shard_map`, **`tweet_id` không đổi**. Đây là lý do không nhúng thẳng số DB vật lý vào ID.

**Ví dụ cụ thể** (epoch 2020-01-01, đăng tweet khoảng 6,8 năm sau epoch):
- `author_id = 123456789`, `logical_shard = 123456789 mod 1024 = 277`.
- `shard_map[277] = db-069` (277 chia 4 làm tròn xuống = 69).
- DB `db-069` sinh `seq = 5`. ms từ epoch `T = 215.000.000.000`.
- `tweet_id = (T << 22) | (277 << 12) | 5 = 901775360001134597`.
- Giải ngược: `(id >> 12) & 1023 = 277`, tra `shard_map` ra `db-069`. Không cần biết `author_id`.

Tại sao không cần `author_id` trong sorted set: chỉ lưu `tweet_id` (8 byte) là đủ để tìm shard khi cache miss. Việc này cũng giữ dung lượng sorted set không tăng gấp đôi (xử lý (5) của vòng 6).

### 4.2 Các bảng

**Tweet DB** (1.024 logical shard, shard theo `author_id`) [giữ, sửa nhẹ]:
```
tweet(id BIGINT PK, author_id, text, image_url, created_at)
INDEX (author_id, id DESC)    -- user timeline: đọc thẳng theo index, id thay cho created_at
```
Dung lượng 900 TB (5 năm) chia 256 DB vật lý khoảng 3,5 TB mỗi DB, mỗi DB có 1 master và 1 replica (khác AZ).

**User DB** (user-service):
```
user(id, user_name, is_influencer, follower_count, email, email_opt_in, last_digest_at)
```

**Follow: lưu hai bản (denormalization)** [mới]. Một bảng không phục vụ được cả hai hướng truy vấn khi đã shard:
```
follow_by_follower(follower_id, followee_id)  -- shard theo follower_id: đường đọc, tìm followee
follow_by_followee(followee_id, follower_id)  -- shard theo followee_id: fanout, tìm follower
```
Mỗi lần follow/unfollow ghi cả hai bản (qua outbox hoặc event, eventual consistency là chấp nhận được). Index `(follower_id, followee_id)` và `(followee_id, follower_id)` làm khóa chính, đã là covering index.

**Redis (home timeline)** [sửa]:
- Key `home:{user_id}`, kiểu sorted set. Score = timestamp ms (`id >> 22`), member = `tweet_id`. Tối đa 600 phần tử.
- Giữ listpack bằng cách tăng `zset-max-listpack-entries` lên 600 (mặc định 128), `zset-max-listpack-value` giữ 64. Thực tế khoảng 20 B/phần tử, tổng khoảng 1,2 TB (đo lại bằng `MEMORY USAGE`). Thao tác listpack là O(n) trên khoảng 12 KB, cỡ vài chục micro giây, cần benchmark CPU.
- Cursor: `tweet_id`. Score chỉ là ms nên nhiều tweet có thể cùng score. Truy vấn lấy phần tử có score `<= ts(cursor)` rồi lọc ở app những phần tử có `tweet_id >= cursor`. Số tweet cùng ms trong một timeline rất ít nên chi phí không đáng kể.
- Redis Cluster: 64 master, mỗi master khoảng 19 GB dữ liệu (nằm trong khoảng 20 đến 30 GB mỗi instance để fork và resync an toàn), mỗi master có 1 replica. Tải lệnh: 500.000 `ZRANGE` đọc + 300.000 fanout/s (cao điểm) chia 64 master là khoảng 12.500 lệnh/s mỗi master, rất thấp so với giới hạn khoảng 100.000. **Bộ nhớ quyết định số instance, không phải throughput** (vòng 5 đã nhận ra).

**`influencer_tweets`** [giữ]: ứng viên đã chọn sorted set 600 phần tử cho mỗi influencer (12 ngày với 50 tweet/ngày cao điểm). Nguồn sự thật nằm trong Redis. Mỗi app server giữ một bản trong RAM (4,8 MB):
- Làm mới bằng event: mỗi app server tiêu thụ topic Kafka `influencer_tweets` (khoảng 10.000 tweet/ngày, tải rất thấp).
- Đồng bộ lại toàn bộ mỗi 60 giây phòng mất event (1.000 key pipeline, 500 server tạo khoảng 8.000 lệnh/s).
- Staleness vài giây, phù hợp yêu cầu nhất quán. Hot key `influencer_tweets` không còn chạm Redis.

**Cache danh sách influencer của user** [giữ, bổ sung]: key `inf:{user_id}` -> danh sách khoảng 10 id, lưu ở một cache cluster riêng (không đặt trong cụm timeline). Dung lượng thô 8 GB, thực tế vài chục GB (hash/set mỗi key tốn nhiều hơn dữ liệu thô).
- Điền khi miss bằng query `follow_by_follower` kết hợp tập 1.000 influencer id trong RAM app (bỏ partial index, vì chỉ 1.000 dòng).
- Invalidate khi user follow/unfollow một influencer. TTL 10 phút làm lưới an toàn.
- Tính thêm 1 lệnh cache mỗi request (500.000 lệnh/s cao điểm, chia cho cụm này).

**Cache nội dung tweet** [mới, chưa làm ở vòng nào]:
- Key `tweet:{id}` -> nội dung (khoảng 1 KB, kèm `author_id` và URL ảnh).
- Chỉ cần giữ tweet gần đây. Đọc lệch rất mạnh về tweet mới. Giả định giữ khoảng 1 ngày: 500 triệu × 1 KB × 1,3 = khoảng 650 GB.
- **Vấn đề số lệnh:** cao điểm 500.000 request/s × 20 tweet = 10 triệu lượt tra/s. 20 `tweet_id` rải trên S shard cho ra khoảng `S × (1 - (1 - 1/S)^20)` lệnh MGET mỗi request. Với S = 64 là khoảng 16 lệnh, với S lớn tiến về 20. Vậy hệ số tăng không phải 25% như vòng 6 giả định mà là hàng chục lần (≈ 8 đến 16 MGET thay cho 1).
- Cách giảm:
  1. **Cache L1 trong RAM app (TTL 30 đến 60 giây, LRU).** Tweet nóng/viral được phục vụ ở đây, đồng thời gỡ hot key. Giả định tỷ lệ hit 50% (cần đo), còn khoảng 10 tweet/request đi xuống L2.
  2. **L2 dùng Memcached** (đa luồng, hàng trăm nghìn ops/s mỗi node) thay vì Redis (một luồng chính), vì chỉ cần get/mget đơn giản. Với 5 triệu lượt tra/s sau L1, mỗi request khoảng 8 đến 10 lệnh mget, tổng khoảng 4 đến 5 triệu lệnh/s, chia 40 đến 48 node (chạy khoảng 100.000 đến 150.000 lệnh/s mỗi node, có headroom).
- Cache miss: giải `logical_shard` từ `tweet_id`, **gom các id cùng shard** rồi `WHERE id IN (...)` một query cho mỗi shard. Không còn scatter-gather 100 shard như vòng 3 lo ngại. Dùng single-flight để chống nhiều request cùng miss một key.

### 4.3 Bảng subscription cho notification [sửa]

```
subscription(followee_id, user_id, device_token, created_at)
  PK (followee_id, user_id, device_token)   -- tìm người bật chuông của một followee
  INDEX (user_id)                            -- app hiển thị trạng thái chuông, thiết bị mới đăng nhập
device_token(token PK, user_id, platform, updated_at)
```

Thay đổi so với vòng 6: bỏ cột `topic` (suy ra từ `followee_id`, ví dụ `inf_{followee_id}`). Bảng này chỉ chứa user **đã bật chuông** (opt-in), nên "toàn bộ follower" trong ý ứng viên phải hiểu là "toàn bộ dòng trong bảng `subscription` của followee đó". Bảng shard theo `followee_id`.

## 5. Các luồng xử lý, kèm ví dụ cụ thể

Giả định xuyên suốt: 1.024 logical shard, `shard_map[277] = db-069`.

### 5.1 POST: user 123456789 đăng tweet "hello world!" kèm 1 ảnh

1. Client gọi `POST /api/v1/tweet`, qua LB và Web Server tới Write API.
2. Write API tính `logical_shard = 123456789 mod 1024 = 277`, tra `shard_map` được `db-069`.
3. Upload ảnh lên S3 (có thể upload trước bằng pre-signed URL, API chỉ nhận `media_ids`).
4. Gọi `db-069`: lấy `nextval` của sequence để sinh `tweet_id = 901775360001134597`, rồi `INSERT INTO tweet`. Transaction commit rồi **trả ack kèm `tweet_id`** (p99 dưới 500 ms). Mọi thứ phía sau chạy bất đồng bộ.
5. Debezium đọc log của `db-069`, publish lên Kafka topic `tweets` (partition theo `author_id`, nên các tweet của cùng tác giả vào cùng partition, giữ thứ tự).
6. **timeline-service** (consumer group) xử lý:
   - **Bước đầu tiên, trước khi duyệt danh sách follower: ghi vào `home:{author}`** (cho cả user thường lẫn influencer) để **tác giả thấy tweet của mình sớm nhất có thể (read-your-writes)**. Đây là một lần ghi duy nhất nên chỉ mất vài giây sau khi nhận message, không phụ thuộc số follower. Nếu để tác giả nằm lẫn trong các batch follower thì có thể bị xử lý ở batch cuối, trễ vài chục giây đến vài phút với tác giả gần ngưỡng influencer.
   - Tra `is_influencer` (cache trong RAM, lấy từ user-service). **User thường**: gọi `follow_by_followee` lấy danh sách follower theo từng trang (chia theo batch), mỗi batch gửi cho một pool worker. Với mỗi follower `f` chạy một script Lua ghi vào sorted set `home:{f}` (member là `tweet_id`, score là `ts`): `if EXISTS home:{f} then ZADD home:{f} ts tweet_id; ZREMRANGEBYRANK home:{f} 0 -601 end` (nhóm theo node Redis và pipeline). Script này ghi vào timeline của **từng follower**, không phải của tác giả.
   - **Influencer**: không fanout. `ZADD influencer_tweets:{id}` và publish lên topic `influencer_tweets` để app server làm mới cache RAM. Tweet cũng được ghi vào `home:{author}` ở bước đầu tiên ở trên, vì lúc đọc (mục 5.2) chỉ merge `influencer_tweets` của các influencer mà user **follow**, mà influencer không follow chính mình.
   - Mọi lần ghi `home:{...}` (kể cả của tác giả) đều chỉ thực hiện nếu key tồn tại (user đang hoạt động, đã dựng timeline). Không ghi vô điều kiện, vì tạo key chỉ có tweet mới sẽ cho ra timeline không đầy đủ mà trông như hợp lệ. Nếu không có key thì bỏ qua, xem mục 5.4.
   - **Cầu nối cho read-your-writes:** (1) ack ở bước 4 đã trả `tweet_id`, client có thể chèn tweet vào UI ngay, không cần chờ timeline; (2) nếu `home:{author}` chưa có hoặc đã mất, lúc đọc merge thêm tweet gần đây của chính tác giả từ SQL (mục 8).
7. **search-service** nhận cùng message, gom batch rồi bulk index vào Elasticsearch (mục 5.3).
8. **notification-service** gửi push (mục 7).

**Fanout lớn và race với @reply** [giữ, ghi nhận]: ngưỡng influencer 1 triệu giới hạn fanout tối đa gần 1 triệu lần ghi (không phải hàng chục triệu). Với tác giả gần ngưỡng, fanout vẫn có thể mất vài chục giây tới vài phút tùy tốc độ pool worker. Trong thời gian đó có thể xảy ra: reply R1 của một follower đã nhận tweet gốc T1 tới timeline của B trước khi T1 tới B, nên B thấy reply trước bài gốc. Chấp nhận theo eventual consistency vì:
- Timeline sắp xếp theo `tweet_id` (theo thời gian), nên khi T1 tới thì nằm đúng vị trí.
- Chia danh sách follower thành nhiều batch chạy song song để rút ngắn thời gian.
- Với influencer thì tránh hẳn vì merge lúc đọc.

### 5.2 GET: home timeline của user 555, trang thứ hai

Request: `GET /api/v1/home_timeline?cursor=901775360001134597` (cursor là `tweet_id` cuối trang trước).

1. Read API tới timeline-service. Kiểm tra `EXISTS home:555` (nếu không, xem mục 5.4).
2. Lấy 20 phần tử từ `home:555` có `tweet_id < cursor` (1 lệnh `ZRANGE`, trên master/replica của slot đó), ví dụ ra 20 id.
3. Lấy danh sách influencer của user từ cache `inf:555`, ví dụ 10 influencer. Với mỗi influencer lấy 20 phần tử `< cursor` từ bản `influencer_tweets` **trong RAM app** (không có lệnh Redis nào).
4. **K-way merge** 11 danh sách (1 + 10), loại trùng theo `tweet_id`, dừng khi đủ 20 tweet. Không ghi ngược.
5. **Điểm chặn thời gian (horizon)** [mới, xử lý khoảng trống]: nếu `home:555` đã hết phần tử (trả ít hơn 20 và đang ở trần 600), giữ lại `horizon = score nhỏ nhất của home:555`. Không trả tweet influencer cũ hơn `horizon`, nếu không timeline sẽ lệch (chỉ còn bài influencer, thiếu bài của người thường). Khi user cuộn sâu quá horizon thì trả `next_cursor = null` ("không còn bài mới"), hoặc có thể cho phép đường kéo sâu bằng scatter-gather SQL (ngoài phạm vi).
6. **Hydrate nội dung**: 20 `tweet_id` đi qua cache L1 (RAM app), rồi L2 (Memcached, `MGET` tách theo node). Miss: nhóm theo logical shard lấy từ `tweet_id`, ví dụ 3 id cùng shard 277 thì 1 query `WHERE id IN (...)` tới `db-069`. Tương tự `multiget` user info theo `author_id` (lấy từ nội dung tweet).
7. Trả về trong p99 dưới 200 ms. Số lệnh mỗi request: 1 `ZRANGE` + 1 lệnh cache influencer + khoảng 10 MGET (sau L1) = khoảng 12 lệnh, tính ở các cụm đã nêu.

### 5.3 SEARCH: user tìm "hello world"

**Chỉ mục** [sửa, mở rộng vòng 6]:
- Field: `tweet_id`, `author_id`, `content` (analyzed, tokenized), `created_at` (để lọc khoảng thời gian và sắp xếp), có thể thêm `lang`. `_source` giữ `content` để trả luôn kết quả.
- Một index mỗi ngày: `tweets-2026.11.29`, 5 đến 8 primary shard, routing mặc định theo `_id`. Index ngày cũ chuyển sang read-only và force-merge.
- Dung lượng: 500 triệu × 350 B = 175 GB/ngày dữ liệu thô. Cộng overhead của inverted index (giả định tổng khoảng 1,3 lần) khoảng 230 GB. Với 5 shard là khoảng 46 GB mỗi shard, **8 shard ra khoảng 29 GB mỗi shard (nằm trong khoảng 10 đến 50 GB khuyến nghị)**. Có 1 replica thì khoảng 460 GB/ngày. Vòng 6 chưa tính overhead và replica.
- **Retention**: giữ 5 năm là khoảng 315 TB thô, trước replica, không thực tế. Hot tier (SSD/RAM) giữ khoảng 7 ngày (khoảng 3,2 TB gồm replica), warm tier tới 30 ngày. Tweet cũ hơn: ngoài phạm vi search mặc định, hoặc dùng cold tier/snapshot nếu sản phẩm cần. Đây là trade-off giữa chi phí và độ phủ tìm kiếm.

**Ghi (độ trễ dưới 1 phút):**
- search-service gom batch từ Kafka (khoảng 1 đến 5 nghìn tài liệu hoặc 1 giây) rồi `_bulk`. Cao điểm 30.000 doc/s.
- `refresh_interval` = 10 đến 30 giây (để tweet mới tìm thấy trong khoảng dưới 1 phút kể cả trễ batch). Không để mặc định 1 giây vì tốn tài nguyên ở 30.000 doc/s.

**Đọc (4.000 đến 20.000 query/s):**
1. Client gọi `GET /api/v1/search?query=hello+world`, tới Search API, tới Search Service.
2. Search Service chuẩn hóa query (bỏ markup, tách term, sửa lỗi gõ, chuẩn hóa chữ hoa/thường, chuyển sang boolean) và có cache kết quả ngắn hạn cho query nóng (TTL vài giây).
3. **Tìm theo khoảng thời gian mở rộng dần** [mới]: truy vấn trước index của ngày hiện tại (8 shard). Chỉ khi chưa đủ kết quả mới mở rộng sang các ngày trước. Cách này giữ số truy vấn shard ở khoảng 8 mỗi search ở trường hợp phổ biến, tức khoảng 160.000 shard-query/s ở cao điểm, thay vì 7 ngày × 8 shard = 56 truy vấn mỗi search.
4. Coordinating node scatter-gather tới các shard, mỗi shard trả top-N theo điểm (BM25 kết hợp độ mới), coordinating node merge, rank, trả 20 kết quả. Ranking đơn giản: BM25 nhân hệ số giảm theo tuổi tweet. Ranking theo tương tác nằm ngoài phạm vi.
5. Kết quả có sẵn nội dung từ `_source`. Chỉ cần multiget user info (qua `author_id`) để dựng response giống home timeline. Không cần tra shard tweet DB, **shard DB của tweet không liên quan tới shard của Elasticsearch**. Nếu muốn có số liệu mới nhất (lượt thích, v.v.) thì dùng `tweet_id` để hydrate qua cache như mục 5.2.

### 5.4 User quay lại: dựng lại home timeline [mới]

100 triệu user được coi là hoạt động thường xuyên, nên **không bỏ qua fanout theo chỉ báo hoạt động nói chung** (ứng viên đúng). Nhưng vẫn có ba trường hợp key `home:{u}` không tồn tại:
- User mới đăng ký hoặc mới follow nhiều người.
- User ngừng dùng nhiều ngày (đặt TTL 30 ngày kể từ lần đọc cuối, tự dọn).
- Mất một shard Redis (mục 8).

**Điều kiện fanout:** script Lua chỉ `ZADD` khi key tồn tại (`EXISTS`). Nếu ghi vào key chưa tồn tại thì tạo ra timeline **không đầy đủ** (chỉ có tweet mới) mà trông như hợp lệ.

**Luồng dựng lại khi `EXISTS home:u` là false:**
1. Lấy khóa `SET build:{u} NX EX 30` để chỉ một request dựng cho cùng user (các request khác chờ hoặc nhận bản rút gọn).
2. Lấy danh sách followee của u từ `follow_by_follower` (không gồm influencer, vì influencer đi theo `influencer_tweets`). **Thêm chính `u` vào danh sách** để tweet của user có trong bản dựng lại. `follow_by_follower` không chứa chính user, nên nếu thiếu bước này thì user sẽ không thấy tweet của mình sau khi key bị mất hoặc hết TTL (và nếu `u` là influencer thì tweet của họ cũng không có nguồn nào khác, vì họ không follow chính mình).
3. Gom followee theo logical shard (cùng shard thì cùng 1 query), query song song `SELECT id FROM tweet WHERE author_id IN (...) AND id > :min_id ORDER BY id DESC`, giới hạn mỗi tác giả một số tweet gần nhất. Với 100 followee rải trên khoảng 80 DB, truy vấn song song vài ms mỗi DB.
4. Merge, lấy 600 tweet mới nhất, `ZADD` vào `home:{u}` (pipeline), đặt TTL.
5. **Race với fanout trong lúc dựng:** fanout bỏ qua user này vì key chưa có. Giải quyết: sau bước 4, lặp lại truy vấn cho các tweet có `id > snapshot_id` (id mốc lúc bắt đầu dựng) rồi `ZADD` bổ sung. `ZADD` idempotent nên không trùng.
6. **Giữ p99 dưới 200 ms:** đồng bộ chỉ dựng trang đầu (cửa sổ khoảng 1 đến 2 ngày), phần còn lại (600 mục) dựng bất đồng bộ qua queue. Giới hạn tốc độ dựng và dùng queue để chống thundering herd (ví dụ sau sự cố, nhiều user quay lại cùng lúc).

### 5.5 User thành influencer (vượt 1 triệu follower) [mới]

- `follower_count` cập nhật bất đồng bộ (đếm bằng Redis `INCR`, đối soát định kỳ). Thêm **trễ (hysteresis)**: lên influencer ở 1,0 triệu, chỉ hạ xuống khi dưới 0,8 triệu, để tránh dao động.
- Khi đặt `is_influencer = true`:
  - Tweet mới đi theo luồng influencer. Để các cache `inf:{u}` của 1 triệu follower chưa cập nhật vẫn thấy tweet, trong 10 phút (bằng TTL cache) **vẫn fanout như user thường song song** với việc ghi `influencer_tweets`. Merge loại trùng theo `tweet_id` nên không lặp.
  - Tweet cũ nằm trong timeline các follower, giữ nguyên.
  - Chuyển người đã bật chuông sang topic xem mục 7.

## 6. Cache và hot key

| Dữ liệu | Hot key | Cách xử lý |
|---|---|---|
| `influencer_tweets` | Có | Bản trong RAM app, làm mới bằng event |
| Nội dung tweet viral | Có | Cache L1 trong RAM app (TTL 30 đến 60 giây) |
| User timeline của influencer | Có | Dùng chung bản `influencer_tweets` (600 tweet = 30 trang) |
| `home:{u}` | Không | Mỗi key chỉ một user đọc |

User timeline của user thường: đọc `tweet` theo index `(author_id, id DESC)` tại shard của tác giả, cache kết quả trang đầu.

## 7. Notification và email digest

Bối cảnh: follow không tự gửi push. User bật chuông (opt-in) cho từng người. Email là digest định kỳ.

### 7.1 Push cho user thường
- Sau khi tweet được lưu (không cần chờ fanout xong, tách khỏi luồng timeline), notification-service đọc message trên Kafka.
- Tra `subscription WHERE followee_id = author` (shard theo `followee_id`), ra danh sách `(user_id, device_token)`. Chỉ những ai đã bật chuông, một số ít hơn nhiều so với tổng follower.
- Gửi theo lô (FCM/APNs hỗ trợ gửi theo lô token) qua một queue bất đồng bộ.

### 7.2 Push cho influencer [giữ, bổ sung]
- Mỗi influencer có topic `inf_{followee_id}`. Khi đăng tweet, publish **một** message vào topic, FCM fanout tới người đăng ký. Chấp nhận trễ vài chục giây và best effort (theo ứng viên, khoảng 100 đến 200 trên 1 triệu thiết bị có thể không nhận được).
- **Bật chuông:** ghi một dòng `subscription` rồi gọi FCM subscribe token vào topic. **Tắt chuông/unfollow:** xóa dòng cho mọi thiết bị của user, rồi unsubscribe token khỏi topic.
- **Thiết bị mới đăng nhập:** đọc `subscription WHERE user_id = u` (index `user_id`), với mỗi influencer subscribe token mới vào topic và lưu dòng cho token mới.
- **Trạng thái chuông trên app:** lấy từ bảng `subscription` (nguồn sự thật), không lấy từ FCM.
- **User thành influencer:** một job bất đồng bộ (Kafka + rate limit) lấy các dòng `subscription` của followee đó, gọi FCM topic management API theo lô (tối đa khoảng 1.000 token mỗi lần). Trong thời gian chuyển đổi, gửi cả hai đường (trực tiếp và qua topic) kèm collapse key/tag của FCM/APNs để thiết bị không hiện thông báo hai lần.
- **Dọn token:** khi FCM trả lỗi `UNREGISTERED`/`NOT_FOUND` thì xóa token khỏi `device_token` và `subscription`. App làm mới token định kỳ (khoảng mỗi tháng), job dọn xóa token không cập nhật quá 60 ngày. Logout xóa token của thiết bị.
- Giới hạn FCM: số topic mỗi app instance (ghi 2.000 theo tài liệu, cần kiểm tra lại). Với người bật chuông cho quá nhiều influencer, hạn chế ở sản phẩm.

### 7.3 Email digest [mới]
- Job định kỳ theo từng user (ví dụ hằng ngày hoặc hằng tuần, theo múi giờ), chỉ cho user có `email_opt_in`. Lịch hằng tuần với 100 triệu user là khoảng 165 email/s trung bình; hằng ngày khoảng 1.160/s. Cả hai đều dễ.
- Worker lấy top tweet từ `home:{u}` (khoảng 5 đến 10 tweet nổi bật 24 giờ qua, chọn theo độ mới và tương tác), render template, gửi qua dịch vụ email (SES). Nếu timeline rỗng/đã dọn thì bỏ qua.
- Chạy qua queue với rate limit, cập nhật `last_digest_at` để idempotent (retry không gửi trùng). Có link hủy đăng ký.
- Không nằm trên đường đăng tweet, không ảnh hưởng latency.

## 7b. Ghi nhận về thiết kế gốc của ứng viên

Những chỗ đã đúng hướng, giữ nguyên: hybrid fanout (cờ `is_influencer`, `influencer_tweets`, k-way merge không ghi ngược), sorted set (score = ms, member = `tweet_id`), index `(author_id, id DESC)`, Snowflake ID, cache `influencer_tweets` ở RAM app, cache danh sách influencer của user, FCM topic cho influencer, tách index Elasticsearch theo ngày.

Những chỗ đã sửa trong tài liệu này:

| Chỗ | Vấn đề | Sửa |
|---|---|---|
| Số lệnh Redis (vòng 6) | Hệ số 25% cho MGET không có căn cứ, 1,25 triệu lệnh/s sai | Tính theo số shard: 8 đến 16 MGET mỗi request, thêm cache L1, dùng Memcached cho L2 (mục 4.2) |
| Số instance | 13 instance = 100% công suất, không headroom và replica | 64 master timeline + replica, bộ nhớ quyết định (mục 4.2) |
| Dung lượng sorted set | 480 GB là cận dưới | Khoảng 1,2 TB thực tế, cần đo |
| `author_id` kèm tweet | Chưa rõ lưu ở đâu, có thể nhân đôi dung lượng | Nhúng logical shard vào `tweet_id` (mục 4.1) |
| Bảng `subscribe` | Cột `topic` thừa, "toàn bộ follower" sai | Chỉ dòng đã opt-in, thêm job chuyển topic (mục 4.3, 7.2) |
| Elasticsearch | Thiếu overhead, replica, retention, `created_at`, ranking | Mục 5.3 |
| Khoảng trống `influencer_tweets` (home timeline hết) | Merge trả tweet influencer cũ hơn horizon | Cắt theo horizon (mục 5.2) |
| Rebuild timeline | Chưa có | Mục 5.4 |
| Follow chỉ một bảng | Không phục vụ được 2 hướng truy vấn sau khi shard | Hai bản (mục 4.2) |

## 8. Sẵn sàng cao, lỗi và phục hồi [mới]

Nguyên tắc: yêu cầu ưu tiên availability. Thà trả timeline cũ hay thiếu còn hơn lỗi. Dữ liệu timeline và cache là **dẫn xuất**, dựng lại được từ SQL, nên chỉ SQL và Kafka là nguồn sự thật cần bền vững tuyệt đối.

| Thành phần | Chuyện gì xảy ra nếu chết | Xử lý |
|---|---|---|
| Web/API/timeline-service (stateless) | Mất một phần năng lực | Nhiều instance sau LB, trải nhiều AZ, health check. Auto scaling |
| SQL tweet shard (master) | Không ghi được tweet của tác giả thuộc shard đó | Master + replica đồng bộ gần như thời gian thực, tự động failover (ví dụ Patroni) trong khoảng 30 giây. Có thể mất vài giao dịch cuối do replication bất đồng bộ. Đăng tweet vào shard khác không bị ảnh hưởng (ảnh hưởng 1/256 user) |
| SQL replica | Giảm khả năng đọc | Đọc rơi về master/replica khác. Cache giảm tải đáng kể |
| Redis timeline (1 shard) | Mất home timeline của một phần user | Replica lên master (Cluster/Sentinel). Nếu cả cặp chết: key mất, dựng lại theo mục 5.4. Trong khi đó trả bản cũ hoặc bản rút gọn từ `influencer_tweets` và tweet của chính user |
| Cache nội dung tweet | Cache miss tăng | Rơi về SQL theo shard từ `tweet_id`, single-flight chống thundering herd, giới hạn số query đồng thời. Có thể trả bản thiếu (không có nội dung) kèm cờ thay vì lỗi |
| Kafka | Trễ fanout/search/notification | Replication factor 3. Producer có outbox/Debezium từ log DB nên không mất tweet. Consumer idempotent (`ZADD` cùng member, `_id` ES cố định theo `tweet_id`) nên retry/replay an toàn |
| Debezium | Fanout dừng | Chạy HA, lưu offset. Khi chạy lại sẽ đọc tiếp từ log. Timeline chỉ trễ, không mất |
| timeline-service fanout | Trễ, hàng đợi dài | Back pressure bằng Kafka (lag). Autoscale theo lag. Nếu lag lớn kéo dài, vẫn đọc được qua đường đọc hiện có |
| Elasticsearch node | Một số shard mất bản | Mỗi shard có replica, cluster tự tạo lại bản. Một phần kết quả search tạm thiếu là chấp nhận được |
| Elasticsearch cả hot tier | Search lỗi | Trả kết quả từ cache ngắn hạn, hoặc báo lỗi search nhưng không ảnh hưởng đăng tweet/timeline |
| FCM/Notification | Push trễ hoặc mất | Best effort, retry có backoff, dead letter queue. Không ảnh hưởng timeline |
| Một AZ | Mất 1/3 năng lực | Mọi thành phần trải 3 AZ, đủ dư để một AZ chết vẫn chạy. Cân nhắc DR sang region khác (active-passive) cho SQL và Kafka |

**Degradation có chủ đích khi quá tải/lỗi:**
- Tắt phần khó trước: bỏ hydrate user info, bỏ search ranking, trả bản timeline rút gọn.
- Timeout ngắn, circuit breaker, retry có giới hạn cho từng service gọi nhau.
- Rate limit ở Web Server/API gateway, ưu tiên đường đọc timeline hơn các đường phụ.

**Read-your-writes:** tác giả thấy tweet của mình ngay vì fanout cũng ghi vào `home:{author}`. Nếu key chưa kịp có (hoặc đã mất), đọc kèm tweet gần đây của chính tác giả từ SQL (shard từ `author_id`) rồi merge.

## 9. Trade-off chính

| Quyết định | Được | Mất |
|---|---|---|
| Hybrid fanout (push user thường, pull influencer) | Ghi nhanh, không bão fanout | Đường đọc phải merge k=10 list, phức tạp hơn |
| Home timeline chỉ lưu `tweet_id` | Nhỏ, dễ trim | Thêm bước hydrate, cần cache nội dung |
| `tweet_id` nhúng logical shard | Tra shard không cần scatter-gather | ID gắn với số logical shard (1.024) đã chọn từ đầu |
| Listpack 600 phần tử | Tiết kiệm bộ nhớ (khoảng 20 B so với khoảng 120 B) | Thao tác O(n), cần benchmark CPU |
| Cache L1 trong RAM app | Gỡ hot key, giảm lệnh | Dữ liệu cũ vài chục giây, tốn RAM mỗi app server |
| Eventual consistency | Chịu tải cao, sẵn sàng cao | Có thể thấy reply trước bài gốc trong vài giây |
| Search theo ngày, mở rộng dần | Rẻ ở trường hợp phổ biến | Tweet cũ tìm được chậm hơn hoặc không tìm được |
| FCM topic, best effort | Không phải tự fanout hàng triệu push | Phụ thuộc bên thứ ba, trễ vài chục giây |

## 10. Trả lời ba câu hỏi ban đầu

- **Search index xây thế nào, cập nhật gần real-time ra sao?** Inverted index trong Elasticsearch, mỗi ngày một index, bulk index từ Kafka, `refresh_interval` 10 đến 30 giây (mục 5.3).
- **Chấp nhận eventual consistency ở đâu?** Fanout vào home timeline (vài giây), search index (dưới 1 phút), cache `influencer_tweets` (vài giây), cache danh sách influencer (TTL 10 phút), push (vài chục giây). Không chấp nhận: tác giả không thấy tweet của mình (read-your-writes), nên ghi ngay vào timeline của tác giả.
- **Nếu một node cache/DB chết?** Xem bảng ở mục 8. Tóm lại replica thay thế, dữ liệu dẫn xuất được dựng lại từ SQL, Kafka giữ message nên chỉ trễ chứ không mất.
