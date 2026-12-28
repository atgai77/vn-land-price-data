# Kho Dữ liệu Bảng giá đất Việt Nam — ATG.Ai Studio

Kho dữ liệu công khai dùng chung (**1 repo cho tất cả tỉnh thành**) phục vụ nút **"Cập nhật bảng giá"** trên ứng dụng **Trợ Lý BĐS Offline**. Toàn bộ gói dữ liệu đã được nén `gzip` và mã hóa **AES-256-GCM** theo **Quy tắc 6 (SOP v2)**.

## Cấu trúc thư mục

```text
vn-land-price-data/
├── index.json                           # Danh mục tổng tất cả tỉnh thành
├── README.md                            # Tài liệu & khuyến cáo chung
└── provinces/
    └── danang/
        ├── danang_2026.json.gz.enc      # Dữ liệu nén + mã hóa AES-256-GCM
        └── manifest.json                # Phiên bản, pháp lý, SHA-256
```

## Tỉnh thành hiện có

| Mã | Tỉnh/Thành | Phiên bản | Bản ghi | Dung lượng tải | Mã hóa |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `danang` | Thành phố Đà Nẵng | `2026.1.0` | **11,355** | 345.9 KB | AES-256-GCM |

## Quy trình thêm / cập nhật tỉnh mới
1. Nén bảng giá chuẩn hóa thành `.json.gz`, mã hóa bằng **AES-256-GCM** (`nonce_12B || ciphertext || tag_16B`) với khóa `atg_land_price_v1`.
2. Đặt 2 tệp `<tỉnh>_<năm>.json.gz.enc` và `manifest.json` vào `provinces/<mã_tỉnh>/`.
3. Cập nhật mục tương ứng (hoặc thêm mới) vào `index.json` ở thư mục gốc (`version`, `size_bytes`, `sha256`, `updated_at_utc`).

## Luồng giải mã trong App (Flutter/Dart)
1. App tải `index.json`, hiển thị danh sách tỉnh thành.
2. Khi người dùng tải 1 tỉnh, app kiểm tra khớp `sha256` của file `.enc` trước khi giải mã.
3. Tách `nonce = bytes[0..12]`, `cipherText = bytes[12..len-16]`, `mac = bytes[len-16..len]`.
4. Giải mã **AES-256-GCM** -> giải nén `gzip` -> nạp vào SQLite nội bộ để tính thuế offline.

## Khuyến cáo (Disclaimer)

Dữ liệu bảng giá đất được số hóa phục vụ mục đích tra cứu, tính thuế tham khảo nhanh trên ứng dụng Trợ Lý BĐS Offline. Giá trị pháp lý chính thức căn cứ theo bản gốc Nghị quyết số 28/2026/NQ-HĐND ngày 29/5/2026 của HĐND thành phố Đà Nẵng và các văn bản sửa đổi, bổ sung (nếu có) của cơ quan nhà nước có thẩm quyền. Ứng dụng và kho dữ liệu không đại diện cho cơ quan nhà nước.
