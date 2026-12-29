# vn-land-price-data

Kho dữ liệu công khai chứa **bảng giá đất 2026 đã số hóa & mã hóa** (`AES-256-GCM`, `encryption_key_id: atg_land_price_v1`) phục vụ ứng dụng **Trợ Lý BĐS Offline** (`atgai77/Tro-Ly-BDS`).

- **Cập nhật gần nhất:** `2026-12-29` (`v2026.1.13`)
- **Tổng số tỉnh/thành phố:** **10**
- **Tổng số bản ghi:** **66,165**
- **Tổng dung lượng file mã hóa:** **2,354,631 bytes**
- **Đơn vị giá chuẩn:** `1.000 đồng/m2`
- **Cơ chế mã hóa:** `nonce_12B || ciphertext || tag_16B` trên `gzip(utf8_json)` (khóa riêng lưu tại GitHub Secret `LAND_PRICE_KEY_B64` trong repo private, tuyệt đối không commit lên repo này).

## Danh mục tỉnh/thành phố

| STT | Mã | Tỉnh / Thành phố | Phiên bản | Số bản ghi | Dung lượng | SHA-256 | Căn cứ pháp lý |
| ---: | :--- | :--- | :--- | ---: | ---: | :--- | :--- |
| 1 | `danang` | Thành phố Đà Nẵng | `2026.1.0` | 11,355 | 354,241 B | `5a58c558e6d3...` | Nghị quyết số 28/2026/NQ-HĐND ngày 29/5/2026 của HĐND thành phố Đà Nẵng |
| 2 | `quangngai` | Tỉnh Quảng Ngãi | `2026.1.1` | 4,866 | 111,117 B | `4bae4b9508c9...` | Nghị quyết 40/2025/NQ-HĐND ngày 30/12/2025 của HĐND tỉnh Quảng Ngãi |
| 3 | `hanoi` | Thành phố Hà Nội | `2026.1.2` | 2,228 | 96,038 B | `20c4714a8e78...` | Nghị quyết số 52/2025/NQ-HĐND ngày 26/11/2025 của HĐND thành phố Hà Nội |
| 4 | `hcm` | Thành phố Hồ Chí Minh | `2026.1.3` | 11,165 | 357,367 B | `0b97897a456b...` | Nghị quyết số 87/2025/NQ-HĐND ngày 26/12/2025 của HĐND Thành phố Hồ Chí Minh |
| 5 | `angiang` | Tỉnh An Giang | `2026.1.4` | 7,657 | 251,811 B | `b576cfb5e412...` | Nghị quyết số 16/2025/NQ-HĐND ngày 30/12/2025 của HĐND tỉnh An Giang |
| 6 | `bacninh` | Tỉnh Bắc Ninh | `2026.1.5` | 7,042 | 193,975 B | `45d41317cc64...` | Nghị quyết số 128/2025/NQ-HĐND ngày 26/12/2025 (sửa đổi, bổ sung bởi Nghị quyết số 34/2026/NQ-HĐND ngày 12/8/2026) của HĐND tỉnh Bắc Ninh |
| 7 | `camau` | Tỉnh Cà Mau | `2026.1.6` | 6,435 | 284,916 B | `5668c3cfd7f6...` | Nghị quyết số 16/2025/NQ-HĐND ngày 09/12/2025 (sửa đổi, bổ sung bởi Nghị quyết số 16/2026/NQ-HĐND ngày 14/05/2026, hiệu lực 15/05/2026) của HĐND tỉnh Cà Mau |
| 8 | `caobang` | Tỉnh Cao Bằng | `2026.1.7` | 2,244 | 98,371 B | `9f67d3e6392c...` | Nghị quyết số 34/2025/NQ-HĐND ngày 31/12/2025 của Hội đồng nhân dân tỉnh Cao Bằng |
| 9 | `cantho` | Thành phố Cần Thơ | `2026.1.8` | 4,451 | 140,215 B | `0e7483e111e2...` | Nghị quyết số 41/2025/NQ-HĐND ngày 31/12/2025 của Hội đồng nhân dân Thành phố Cần Thơ |
| 10 | `daklak` | Tỉnh Đắk Lắk | `2026.1.13` | 8,722 | 466,580 B | `f1e42c2bd3b8...` | Nghị quyết số 19/2025/NQ-HĐND ngày 24/12/2025 (sửa đổi, bổ sung bởi Nghị quyết số 04/2026/NQ-HĐND ngày 26/5/2026, hiệu lực 26/5/2026) của HĐND tỉnh Đắk Lắk |

## Tuyên bố miễn trừ trách nhiệm

Dữ liệu bảng giá đất được số hóa phục vụ mục đích tra cứu, tính thuế tham khảo nhanh trên ứng dụng Trợ Lý BĐS Offline. Giá trị pháp lý chính thức căn cứ theo bản gốc Nghị quyết của HĐND từng tỉnh/thành phố và các văn bản sửa đổi, bổ sung (nếu có) của cơ quan nhà nước có thẩm quyền. Ứng dụng và kho dữ liệu không đại diện cho cơ quan nhà nước.
