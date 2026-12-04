# ITSM Helpdesk & Asset Workflow

Kho lưu trữ này tập hợp dữ liệu vận hành hỗ trợ CNTT, danh mục tài sản/vật tư, dashboard Power BI, quy trình xử lý chuẩn (SOP) và ảnh minh chứng.

## Mục tiêu và quy trình

Dự án mô tả quy trình hỗ trợ theo thực hành ITIL: người dùng gửi yêu cầu/sự cố qua Jira Service Management (JSM), bộ phận IT phân loại và ưu tiên, theo dõi SLA, xử lý hoặc chuyển cấp, ghi nhận kết quả và đóng ticket. Các SOP giúp chuẩn hóa các sự cố thường gặp; dữ liệu tài sản và vật tư hỗ trợ theo dõi cấp phát và tồn kho. Ảnh chụp màn hình là minh chứng cho các bước trên. Power Automate và Outlook được thể hiện trong bộ ảnh minh chứng về luồng tự động và cảnh báo tồn kho thấp.

## Cấu trúc thư mục

```text
ITSM-Helpdesk-Asset-Workflow/
├── README.md
├── Data/
│   ├── JSM_Tickets_Export.csv
│   ├── IT_Assets.csv
│   └── IT_Consumables.csv
├── Dashboard/
│   └── ITSM_Operations_Dashboard.pbix
├── SOP-Knowledge-Base/
│   ├── SOP-01-LAN-Printer-Fix.md
│   ├── SOP-02-AD-Account-Unlock.md
│   ├── SOP-03-VPN-DNS-Troubleshoot.md
│   ├── SOP-04-New-Hire-Onboarding.md
│   └── SOP-05-Port-80-443-Conflict.md
└── Screenshots/
    ├── 01-JSM-Customer-Portal.PNG
    ├── 02-JSM-SLA-Configuration.PNG
    ├── 03-JSM-Ticket-Resolution.PNG
    ├── 04-MS-Lists-Inventory.PNG
    ├── 05-PowerAutomate-Flow-Success.PNG
    ├── 06-Outlook-LowStock-Alert.jpg
    └── 07-PowerBI-ITSM-Dashboard.PNG
```

## Thành phần

- **JSM:** Bản xuất ticket và ảnh minh chứng cổng người dùng, cấu hình SLA, xử lý ticket.
- **Tài sản:** Danh mục thiết bị với mã tài sản, tên thiết bị, loại, trạng thái và người nhận.
- **Vật tư:** Số lượng tồn, ngưỡng tối thiểu và đơn giá để hỗ trợ theo dõi mức tồn.
- **Tự động hóa:** Ảnh minh chứng luồng Power Automate và thông báo tồn thấp qua Outlook.
- **Dashboard:** Báo cáo Power BI dạng `.pbix` để xem hoạt động ITSM.
- **Knowledge base:** Năm SOP song ngữ Việt–Anh: máy in LAN, mở khóa AD, VPN/DNS, onboarding nhân viên mới và xung đột cổng 80/443.

## Ảnh chụp nhanh dữ liệu hiện có

Các số liệu sau được đọc từ những tệp đang có trong thư mục:

- **16 ticket JSM:** 8 sự cố và 8 yêu cầu dịch vụ. Trạng thái gồm 7 `Completed`, 6 `Resolved`, 2 `Escalated` và 1 `Closed`.
- **Tài sản:** 7 dòng dữ liệu CSV; trong đó có dòng mã `MON-2026-001` bị lặp, cần rà soát trước khi dùng để tính số lượng tài sản duy nhất.
- **Vật tư:** 5 mặt hàng; 2 mặt hàng đang dưới ngưỡng tối thiểu (`CON-MOU-01` và `CON-USB-01`) theo dữ liệu hiện tại.
- **Minh chứng:** Có 7 tệp ảnh trong `Screenshots/`; ảnh Outlook hiện có phần mở rộng `.jpg`.

## Lưu ý về dữ liệu và phạm vi

- Tệp dữ liệu đang có là CSV (`IT_Assets.csv`, `IT_Consumables.csv`), không phải Excel `.xlsx` như một số sơ đồ ban đầu có thể mô tả.
- Bản xuất JSM có hai cột cùng tên `Comment`; một số công cụ nhập CSV yêu cầu tên cột duy nhất nên cần làm sạch tiêu đề trước khi xử lý bằng các công cụ đó.
- README chỉ tổng hợp những tệp hiện diện; không suy diễn số liệu dashboard hoặc SLA thực tế ngoài những gì được ghi trong dữ liệu và ảnh minh chứng.
- Ảnh và số liệu là ảnh chụp tại thời điểm lưu trong kho. Hãy cập nhật lại khi có lần xuất dữ liệu mới.

## Cách sử dụng

1. Mở `Data/` để xem các bản xuất và danh mục hiện có.
2. Mở file `.pbix` bằng Power BI Desktop để xem dashboard.
3. Chọn SOP phù hợp trong `SOP-Knowledge-Base/`; làm theo quy trình và ghi lại bước xử lý trong ticket.
4. Thêm ảnh minh chứng vào `Screenshots/`, giữ tên tệp rõ nghĩa và cập nhật cây thư mục trong README nếu có thay đổi.
