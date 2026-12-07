# Sales rank theo danh mục (Amazon): tách vấn đề

Yêu cầu gốc nằm ở Step 1 của [solutions/system_design/sales_rank/README.md](../../solutions/system_design/sales_rank/README.md); chỉ đọc Step 1.

Mã vấn đề chung (K, A, B, C, D) được giải thích trong [README.md](README.md#danh-mục-vấn-đề-chung).

## Tóm tắt yêu cầu

- Hệ thống tính các sản phẩm bán chạy nhất trong tuần qua cho từng danh mục, và user xem được kết quả đó.
- Tính sẵn sàng cao. Ngoài phạm vi: phần thương mại điện tử nói chung; chỉ thiết kế phần tính sales rank.
- Một sản phẩm có thể thuộc nhiều danh mục, nhưng không đổi danh mục. Không có danh mục con.
- Kết quả cập nhật mỗi giờ; sản phẩm phổ biến có thể cần cập nhật thường xuyên hơn.
- 10 triệu sản phẩm, 1.000 danh mục, 1 tỷ giao dịch/tháng, 100 tỷ lượt đọc/tháng (tỷ lệ đọc/ghi 100:1).

## Thứ tự giải

| Xong | # | Mã | Vấn đề | Ràng buộc riêng của đề |
|---|---|---|---|---|
| [ ] | 1 | K1 | Làm rõ yêu cầu | "Bán chạy" đo bằng gì: số đơn, số lượng, hay doanh thu? Mỗi danh mục hiển thị top bao nhiêu? |
| [ ] | 2 | K2 | Ước lượng | Kích thước một giao dịch; dung lượng sau 3 năm; giao dịch/s và lượt đọc/s |
| [ ] | 3 | K3 | API và sơ đồ khung | API xem top theo danh mục. Giao dịch đi vào hệ thống từ đâu? (Giả định trang thương mại điện tử đã ghi lại giao dịch) |
| [ ] | 4 | A2 | Kho lưu trữ, schema, index | Hai loại dữ liệu khác nhau: giao dịch thô và bảng xếp hạng đã tính |
| [ ] | 5 | C4 | Đếm và tổng hợp | Đếm doanh số theo cặp (danh mục, sản phẩm) trong 7 ngày gần nhất, cập nhật mỗi giờ, trên 1 tỷ giao dịch/tháng. Mỗi lần tính mất bao lâu? |
| [ ] | 6 | C5 | Top-K theo cửa sổ (lõi) | 1.000 danh mục; cửa sổ 7 ngày trượt; cập nhật mỗi giờ; sản phẩm thuộc nhiều danh mục; sản phẩm phổ biến có thể cần cập nhật thường xuyên hơn |
| [ ] | 7 | A5 | Vòng đời dữ liệu | Giao dịch nằm ngoài cửa sổ 7 ngày; dữ liệu thô tích lũy trong 3 năm |
| [ ] | 8 | B1 | Đường đọc nóng | 40.000 lượt đọc/s trên chỉ 1.000 danh mục. Lúc đang ghi bảng xếp hạng mới, user thấy gì? |
| [ ] | 9 | C3 | Chống trùng lặp (phụ) | Một lần tính chạy lại vì lỗi có làm đếm trùng không? |
| [ ] | 10 | D3 | Sẵn sàng cao | Nếu lần tính mỗi giờ thất bại, user vẫn phải thấy bảng xếp hạng |
| [ ] | 11 | D5 | Giám sát (phụ) | Làm sao biết bảng xếp hạng đang bị trễ hơn 1 giờ? |
| [ ] | 12 | K4 | Ghép và rà soát | |

## Vấn đề riêng

Không có. Bước 5 và 6 là trọng tâm của đề. Đề "Trending topics" và "Top-k requests" trong danh sách đề bổ sung dùng lại đúng hai vấn đề này, chỉ với ràng buộc khác.
