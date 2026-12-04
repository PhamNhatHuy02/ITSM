# SOP-01 — Khắc phục máy in LAN / LAN Printer Troubleshooting

## Tiếng Việt

**Mục tiêu:** Khôi phục in qua mạng LAN và xác nhận người dùng in thử thành công.

**Trước khi bắt đầu:** Ghi nhận người dùng, máy tính, tên máy in, địa chỉ IP (nếu có), thông báo lỗi và thời điểm bắt đầu. Không khởi động lại máy in dùng chung hoặc xóa toàn bộ hàng đợi khi chưa báo người dùng.

### Các bước xử lý

1. **Xác định phạm vi:** Hỏi có bao nhiêu người bị ảnh hưởng. Thử từ một máy khác hoặc in trang kiểm tra để phân biệt lỗi máy in, mạng hay ứng dụng.
2. **Kiểm tra máy in:** Đảm bảo máy đang bật, không báo kẹt giấy/hết giấy, cáp mạng được cắm chắc và màn hình không báo lỗi. Nếu được phép, kiểm tra máy in đang kết nối đúng mạng.
3. **Kiểm tra máy người dùng:** Xác nhận máy tính đang ở mạng công ty/VLAN phù hợp. Mở hàng đợi in, bỏ tạm dừng nếu có và xử lý riêng lệnh in bị treo sau khi hỏi người dùng.
4. **Kiểm tra kết nối:** Nếu có địa chỉ IP, thử `ping <địa_chỉ_IP>` (lưu ý một số mạng chặn ping). Kiểm tra máy in có hiển thị trực tuyến trong Windows và đúng máy in mặc định.
5. **Khôi phục dịch vụ in:** Nếu nhiều lệnh bị kẹt, lưu ý người dùng trước khi xóa hàng đợi. Chỉ khi được phép, mở `services.msc`, khởi động lại **Print Spooler**, rồi gửi một trang kiểm tra.
6. **Kiểm tra driver/kết nối:** Nếu chỉ một máy tính gặp lỗi, kiểm tra driver đã được IT phê duyệt và kết nối máy in. Gỡ/thêm lại máy in chỉ khi đã xác nhận đúng hàng đợi và người dùng đồng ý.

### Xác nhận và chuyển cấp

- In một trang kiểm tra hoặc tài liệu mẫu do người dùng xác nhận; hỏi họ đã nhận đúng bản in chưa.
- Chuyển nhóm mạng/thiết bị nếu máy in không có kết nối mạng, nhiều người bị ảnh hưởng, lỗi lặp lại hoặc cần thay đổi cấu hình/driver.
- Ghi vào ticket: phạm vi ảnh hưởng, tên máy in/IP, bước đã thử, kết quả và thời điểm khôi phục.

## English

**Purpose:** Restore LAN printing and confirm a successful test print.

**Before you start:** Record the user, computer, printer name, IP address (if available), error message, and start time. Do not reboot a shared printer or clear the entire queue without notifying the users.

### Procedure

1. **Scope the issue:** Ask how many people are affected. Test from another computer or print a test page to separate printer, network, and application problems.
2. **Check the printer:** Confirm it is powered on, has no paper/jam warning, has a secure network cable, and shows no device error. If authorized, confirm it is connected to the correct network.
3. **Check the user's computer:** Confirm it is on the correct corporate network/VLAN. Open the print queue, resume it if paused, and remove only the stuck job after checking with the user.
4. **Check connectivity:** If an IP address is available, try `ping <IP_address>` (some networks block ping). Confirm Windows shows the printer online and the intended printer is selected.
5. **Recover printing:** If several jobs are stuck, notify users before clearing the queue. When authorized, open `services.msc`, restart **Print Spooler**, and send a test page.
6. **Check driver/connection:** If only one computer is affected, check the IT-approved driver and printer connection. Remove and re-add the printer only after confirming the correct queue and getting the user's agreement.

### Verify and escalate

- Print a test page or user-approved sample and ask the user to confirm it arrived correctly.
- Escalate to the network/device team if the printer has no network connection, several users are affected, the issue recurs, or configuration/driver changes are needed.
- Record the impact, printer name/IP, steps tried, results, and restoration time in the ticket.

**Tham khảo / Reference:** [Microsoft Support — Fix printer connection and printing problems](https://support.microsoft.com/windows/fix-printer-connection-and-printing-problems-in-windows)
