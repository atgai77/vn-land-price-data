# vn-land-price-data

Kho dữ liệu bảng giá đất 2026 đã số hóa & mã hóa `AES-256-GCM` phục vụ ứng dụng **Trợ Lý BĐS Offline** (`atgai77/vn-land-price-data`).

> **Lưu ý pháp lý:** Dữ liệu phục vụ mục đích tra cứu, tính thuế tham khảo nhanh. Giá trị pháp lý chính thức căn cứ theo bản gốc Nghị quyết của HĐND từng tỉnh/thành phố và các văn bản sửa đổi, bổ sung (nếu có) của cơ quan nhà nước có thẩm quyền. Ứng dụng và kho dữ liệu không đại diện cho cơ quan nhà nước.

## Danh sách tỉnh / thành phố

| Mã | Tỉnh / Thành phố | Phiên bản | Số bản ghi | Kích thước (`.enc`) | Căn cứ |
|---|---|---|---:|---:|---|
| `danang` | Thành phố Đà Nẵng | `2026.1.0` | 11.355 | 354.241 B | NQ 28/2026/NQ-HĐND ngày 29/5/2026 |
| `quangngai` | Tỉnh Quảng Ngãi | `2026.1.1` | 4.866 | 111.117 B | NQ 40/2025/NQ-HĐND ngày 30/12/2025 |
| `hanoi` | Thành phố Hà Nội | `2026.1.0` | 2,532 | 103,556 B | Dự thảo NQ HĐND TP Hà Nội (17 khu vực + PL18 NN, bản 19/11/2025) |

## Cấu trúc mã hóa
- Thuật toán: `AES-256-GCM` (`nonce_12B || ciphertext || tag_16B`)
- Định dạng payload: `gzip_json_utf8`
- Key ID: `atg_land_price_v1` (khóa lưu riêng trong GitHub Secret `LAND_PRICE_KEY_B64` của repo app nội bộ, **không** đưa lên repo dữ liệu công khai này).
