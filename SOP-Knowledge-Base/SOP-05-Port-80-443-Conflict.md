# SOP-05 — Xử lý xung đột cổng 80/443 / Resolving Port 80/443 Conflicts

## Tiếng Việt

**Mục tiêu:** Xác định tiến trình đang lắng nghe cổng HTTP/HTTPS và xử lý theo thay đổi đã được phê duyệt.

**Cảnh báo:** Dừng dịch vụ có thể làm gián đoạn website hoặc ứng dụng. Không kết thúc tiến trình hoặc sửa binding trên máy chủ sản xuất nếu chưa xác định chủ sở hữu và có phê duyệt thay đổi.

### Các bước xử lý

1. Xác nhận máy bị lỗi, ứng dụng cần chạy, cổng cần dùng, môi trường (máy cá nhân/test/production) và ảnh hưởng. Kiểm tra ticket có phê duyệt thay đổi nếu là máy dùng chung.
2. Mở Command Prompt với quyền phù hợp, chạy lần lượt:

   ```cmd
   netstat -aon | findstr :80
   netstat -aon | findstr :443
   ```

   Tìm dòng có trạng thái `LISTENING` và ghi PID ở cột cuối. Không giả định mọi dòng chứa `:80` hoặc `:443` đều là xung đột; xem đúng cột địa chỉ/cổng cục bộ.

3. Tra PID:

   ```cmd
   tasklist /FI "PID eq <PID>"
   ```

   Xác định ứng dụng/dịch vụ và chủ sở hữu. Nếu cần biết executable, `netstat -abno` có thể cần quyền quản trị. Không dừng tiến trình chưa rõ nguồn gốc.

4. Phối hợp chủ ứng dụng để chọn cách xử lý được phê duyệt: đổi cổng của ứng dụng mới, điều chỉnh binding trong IIS/web server đúng site, hoặc dừng dịch vụ cũ trong cửa sổ bảo trì. Không dùng `taskkill` như cách xử lý mặc định.
5. Sau thay đổi, khởi động lại đúng dịch vụ theo kế hoạch. Thử truy cập `http://localhost` hoặc `https://localhost` và URL/health check của ứng dụng; xác nhận dịch vụ cũ không bị ảnh hưởng.

### Xác nhận và chuyển cấp

- Nếu PID thuộc dịch vụ Windows, IIS, proxy hoặc ứng dụng sản xuất mà chưa rõ chủ sở hữu, chuyển quản trị máy chủ/ứng dụng.
- Nếu cổng vẫn bị chiếm, ứng dụng không khởi động hoặc chứng chỉ/binding HTTPS lỗi, ghi kết quả và chuyển nhóm chịu trách nhiệm.
- Ghi hostname, ứng dụng, cổng, PID, tiến trình, thay đổi đã phê duyệt, kết quả kiểm tra và thời gian vào ticket.

## English

**Purpose:** Identify the process listening on HTTP/HTTPS ports and resolve the conflict through an approved change.

**Warning:** Stopping a service can interrupt a website or application. Do not terminate a process or change a production server binding until its owner is known and the change is approved.

### Procedure

1. Confirm the affected host, application, required port, environment (personal/test/production), and impact. Check that a shared-server change has an approved change ticket.
2. Open Command Prompt with appropriate permissions and run:

   ```cmd
   netstat -aon | findstr :80
   netstat -aon | findstr :443
   ```

   Find entries in `LISTENING` state and note the PID in the last column. Do not assume every line containing `:80` or `:443` is a conflict; check the local address/port column.

3. Look up the PID:

   ```cmd
   tasklist /FI "PID eq <PID>"
   ```

   Identify the application/service and owner. To see the executable, `netstat -abno` may require administrator permissions. Do not stop an unidentified process.

4. Work with the application owner on an approved option: move the new application to another port, update the correct IIS/web-server site binding, or stop the old service during a maintenance window. Do not use `taskkill` as the default fix.
5. After the change, restart only the planned service. Test `http://localhost` or `https://localhost` and the application's URL/health check; confirm the existing service remains healthy.

### Verify and escalate

- If the PID belongs to a Windows service, IIS, proxy, or production application and the owner is unclear, escalate to the server/application administrator.
- If the port remains occupied, the application will not start, or HTTPS certificate/binding errors occur, record the results and escalate to the responsible team.
- Record the hostname, application, port, PID, process, approved change, verification result, and time in the ticket.

**Tham khảo / Reference:** [Microsoft Learn — netstat](https://learn.microsoft.com/windows-server/administration/windows-commands/netstat)
