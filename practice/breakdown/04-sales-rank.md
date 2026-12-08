# Sales rank theo danh mục (Amazon): tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/sales_rank/README.md](../../solutions/system_design/sales_rank/README.md); chỉ đọc Step 1.

Mã vấn đề chung (A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- Hệ thống tính các sản phẩm bán chạy nhất trong tuần qua cho từng danh mục, và user xem được kết quả đó.
- Tính sẵn sàng cao. Ngoài phạm vi: phần thương mại điện tử nói chung; chỉ thiết kế phần tính sales rank.
- Một sản phẩm có thể thuộc nhiều danh mục, nhưng không đổi danh mục. Không có danh mục con.
- Kết quả cập nhật mỗi giờ; sản phẩm phổ biến có thể cần cập nhật thường xuyên hơn.
- 10 triệu sản phẩm, 1.000 danh mục, 1 tỷ giao dịch/tháng, 100 tỷ lượt đọc/tháng (tỷ lệ đọc/ghi 100:1).

## Yêu cầu và ước lượng đã chốt

Bỏ qua cả nhóm K (làm rõ yêu cầu, ước lượng, API và sơ đồ khung, ghép và rà soát): yêu cầu và con số dưới đây đã chốt, dùng làm đầu vào cho mọi bước. Quy ước: 1 tháng ≈ 2,5 triệu giây, tức 1 tỷ request/tháng ≈ 400 request/s.

**Yêu cầu chốt thêm**

| Tiêu chí | Yêu cầu |
|---|---|
| "Bán chạy" | Tổng số lượng bán ra (quantity) trong 7 ngày gần nhất |
| Số sản phẩm hiển thị | Top 100 mỗi danh mục |
| Hủy đơn, hoàn tiền | Ngoài phạm vi, không trừ khỏi doanh số |
| Độ mới | Bảng xếp hạng trễ tối đa 1 giờ |
| Latency xem bảng xếp hạng | p99 dưới 100 ms, tính phía server |
| Tính sẵn sàng | 99,9% |
| Cao điểm | Gấp 3 lần trung bình |

**Ước lượng**

| Đại lượng | Giá trị | Cách tính |
|---|---|---|
| Kích thước một giao dịch | Khoảng 40 B | Thời điểm 5 B + mã sản phẩm 8 B + mã danh mục 4 B + mã người bán 8 B + mã người mua 8 B + số lượng 4 B + tổng tiền 5 B |
| Dung lượng mới mỗi tháng | 40 GB | 40 B × 1 tỷ giao dịch |
| Dung lượng sau 3 năm | 1,44 TB | 40 GB × 36 tháng |
| Giao dịch/s | Trung bình 400, cao điểm 1.200 | 1 tỷ / 2,5 triệu giây |
| Đọc/s | Trung bình 40.000, cao điểm 120.000 | 100 tỷ / 2,5 triệu giây |

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | A2 | Kho lưu trữ, schema, index | Hai loại dữ liệu khác nhau: giao dịch thô và bảng xếp hạng đã tính |
| [ ] | 2 | C4 | Đếm và tổng hợp | Đếm doanh số theo cặp (danh mục, sản phẩm) trong 7 ngày gần nhất, cập nhật mỗi giờ, trên 1 tỷ giao dịch/tháng. Mỗi lần tính mất bao lâu? |
| [ ] | 3 | C5 | Top-K theo cửa sổ (lõi) | 1.000 danh mục; cửa sổ 7 ngày trượt; cập nhật mỗi giờ; sản phẩm thuộc nhiều danh mục; sản phẩm phổ biến có thể cần cập nhật thường xuyên hơn |
| [ ] | 4 | A5 | Vòng đời dữ liệu | Giao dịch nằm ngoài cửa sổ 7 ngày; dữ liệu thô tích lũy trong 3 năm |
| [ ] | 5 | B1 | Đường đọc nóng | 40.000 lượt đọc/s trên chỉ 1.000 danh mục. Lúc đang ghi bảng xếp hạng mới, user thấy gì? |
| [ ] | 6 | C3 | Chống trùng lặp (phụ) | Một lần tính chạy lại vì lỗi có làm đếm trùng không? |
| [ ] | 7 | D3 | Sẵn sàng cao | Nếu lần tính mỗi giờ thất bại, user vẫn phải thấy bảng xếp hạng |
| [ ] | 8 | D5 | Giám sát (phụ) | Làm sao biết bảng xếp hạng đang bị trễ hơn 1 giờ? |

## Vấn đề riêng

Không có. Bước 2 và 3 là trọng tâm của đề. Đề "Trending topics" và "Top-k requests" trong danh sách đề bổ sung dùng lại đúng hai vấn đề này, chỉ với ràng buộc khác.
