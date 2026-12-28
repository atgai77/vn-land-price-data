# Kho Dữ liệu Bảng giá đất Việt Nam — ATG.Ai Studio

Kho dữ liệu công khai dùng chung (**1 repo cho tất cả tỉnh thành**) phục vụ nút **"Cập nhật bảng giá"** trên ứng dụng **Trợ Lý BĐS Offline**. Toàn bộ gói dữ liệu đã được nén `gzip` và mã hóa **AES-256-GCM** theo **Quy tắc 6 (SOP v2)**.

## Cấu trúc thư mục

```text
vn-land-price-data/
├── index.json                           # Danh mục tổng tất cả tỉnh thành
├── README.md                            # Tài liệu & khuyến cáo chung
└── provinces/
    ├── danang/
    │   ├── danang_2026.json.gz.enc      # 11.355 bản ghi (AES-256-GCM)
    │   └── manifest.json
    └── quangngai/
        ├── quangngai_2026.json.gz.enc   # 4.839 bản ghi (AES-256-GCM)
        └── manifest.json
```

## Tỉnh thành hiện có

| Mã | Tỉnh/Thành | Phiên bản | Bản ghi | Dung lượng tải | Căn cứ pháp lý |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `danang` | Thành phố Đà Nẵng | `2026.1.0` | **11,355** | 345.9 KB | Nghị quyết số 28/2026/NQ-HĐND ngày 29/5/2026 của HĐND thành phố Đà Nẵng |
| `quangngai` | Tỉnh Quảng Ngãi | `2026.1.0` | **4,839** | 108.8 KB | Nghị quyết 40/2025/NQ-HĐND ngày 30/12/2025 của HĐND tỉnh Quảng Ngãi |

## Khuyến cáo (Disclaimer)

Dữ liệu bảng giá đất được số hóa phục vụ mục đích tra cứu, tính thuế tham khảo nhanh trên ứng dụng Trợ Lý BĐS Offline. Giá trị pháp lý chính thức căn cứ theo bản gốc Nghị quyết của HĐND từng tỉnh/thành phố và các văn bản sửa đổi, bổ sung (nếu có) của cơ quan nhà nước có thẩm quyền. Ứng dụng và kho dữ liệu không đại diện cho cơ quan nhà nước.
