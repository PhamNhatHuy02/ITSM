# SOP-03 — Xử lý lỗi VPN/DNS / VPN and DNS Troubleshooting

## Tiếng Việt

**Mục tiêu:** Xác định lỗi nằm ở kết nối VPN, cấu hình mạng hay phân giải DNS.

**Lưu ý:** Không tự đổi DNS, tắt tường lửa, sửa route hoặc thay đổi cấu hình VPN trên thiết bị công ty. Thu thập kết quả lệnh, nhưng che thông tin nhạy cảm trước khi chia sẻ ra ngoài nhóm IT.

### Các bước xử lý

1. Ghi nhận tên VPN, thông báo lỗi, thời điểm, vị trí/mạng đang dùng và tên dịch vụ nội bộ không truy cập được. Hỏi xem truy cập internet có hoạt động không.
2. Kiểm tra internet; ngắt rồi kết nối lại VPN một lần. Xác nhận trạng thái VPN là **Connected** và không có thông báo xác thực/MFA đang chờ.
3. Mở Command Prompt và chạy `ipconfig /all`. Kiểm tra adapter VPN có địa chỉ IP và DNS phù hợp với cấu hình công ty; không chỉnh giá trị nếu không được phê duyệt.
4. Chạy `nslookup <ten-may-noi-bo>` và `nslookup <FQDN-noi-bo>`. Ghi lại máy chủ DNS phản hồi và thông báo lỗi. Nếu có thể, so sánh cùng truy vấn khi VPN kết nối và khi IT xác nhận môi trường kiểm tra phù hợp.
5. Nếu chỉ vừa đổi bản ghi hoặc có thể là cache cũ, chạy `ipconfig /flushdns`, kết nối lại VPN và thử lại. Lệnh này xóa cache DNS trên máy khách, không sửa DNS máy chủ.
6. Nếu không phân giải được tên nội bộ, nhưng internet vẫn chạy, kiểm tra trạng thái VPN/DNS nội bộ và chuyển nhóm mạng/VPN. Không thử tắt split tunneling hoặc ép DNS công cộng.

### Xác nhận và chuyển cấp

- Thử lại tên máy nội bộ và ứng dụng liên quan; xác nhận người dùng truy cập được.
- Chuyển cấp nếu nhiều người gặp lỗi, VPN không kết nối, DNS nội bộ sai/không phản hồi, hoặc cần thay đổi profile, route, firewall hay DNS server.
- Đính kèm thời điểm, mạng đang dùng, thông báo lỗi, kết quả `ipconfig /all` đã che dữ liệu nhạy cảm và kết quả `nslookup` vào ticket.

## English

**Purpose:** Determine whether the issue is with the VPN connection, network configuration, or DNS resolution.

**Caution:** Do not change DNS, disable the firewall, edit routes, or modify the corporate VPN profile yourself. Collect command output, but redact sensitive information before sharing it outside IT.

### Procedure

1. Record the VPN name, error, time, location/network, and inaccessible internal service. Ask whether internet access works.
2. Check internet access; disconnect and reconnect the VPN once. Confirm the VPN shows **Connected** and no authentication/MFA prompt is pending.
3. Open Command Prompt and run `ipconfig /all`. Check that the VPN adapter has an IP address and the DNS settings expected by company policy; do not edit them without approval.
4. Run `nslookup <internal-host>` and `nslookup <internal-FQDN>`. Record the responding DNS server and error. If useful, compare the same query while connected to VPN and in a test environment approved by IT.
5. If a record was recently changed or stale cache is suspected, run `ipconfig /flushdns`, reconnect VPN, and retry. This clears the client DNS cache; it does not change the DNS server.
6. If internal names fail while internet works, check VPN/internal DNS status and escalate to the network/VPN team. Do not disable split tunneling or force public DNS as a workaround.

### Verify and escalate

- Retry the internal hostname and related application; confirm the user can connect.
- Escalate if several users are affected, VPN will not connect, internal DNS is incorrect/unresponsive, or a profile, route, firewall, or DNS-server change is needed.
- Attach the time, network, error, redacted `ipconfig /all` output, and `nslookup` results to the ticket.

**Tham khảo / References:** [Microsoft Learn — VPN name resolution](https://learn.microsoft.com/windows/security/operating-system-security/network-security/vpn/vpn-name-resolution) · [Microsoft Learn — Troubleshooting DNS clients](https://learn.microsoft.com/windows-server/networking/dns/troubleshoot/troubleshoot-dns-client)
