# SOP-02 — Mở khóa tài khoản Active Directory / Active Directory Account Unlock

## Tiếng Việt

**Mục tiêu:** Mở khóa đúng tài khoản sau khi xác minh danh tính và quyền xử lý.

**Bảo mật:** Xác minh người yêu cầu theo quy trình của công ty trước khi thay đổi tài khoản. Không yêu cầu hoặc ghi mật khẩu của người dùng vào ticket. Nếu có dấu hiệu đăng nhập lạ, không mở khóa ngay; chuyển nhóm an ninh/AD.

### Các bước xử lý

1. Xác nhận tên đăng nhập, bộ phận/quản lý và kênh liên hệ tin cậy; đối chiếu ticket với người yêu cầu.
2. Kiểm tra trạng thái tài khoản: bị khóa, bị vô hiệu hóa, mật khẩu hết hạn hay lỗi đăng nhập khác. Chỉ tiếp tục nếu tài khoản thực sự bị khóa và bạn có quyền được giao.
3. Hỏi người dùng có vừa đổi mật khẩu không; kiểm tra thiết bị hoặc ứng dụng có thể vẫn lưu thông tin đăng nhập cũ. Không yêu cầu người dùng gửi mật khẩu.
4. Mở **Active Directory Users and Computers**, tìm đúng tài khoản, mở **Properties > Account**, chọn **Unlock account**, rồi áp dụng thay đổi. Kiểm tra kỹ danh tính trước khi nhấn lưu.
5. Yêu cầu người dùng đăng nhập lại bằng thông tin hiện tại. Nếu tài khoản khóa lại, dừng thử mở khóa lặp lại; xác định thiết bị/dịch vụ dùng thông tin cũ hoặc chuyển quản trị AD.

### Xác nhận và ghi nhận

- Xác nhận người dùng đăng nhập được và dịch vụ cần thiết hoạt động.
- Nếu tài khoản bị vô hiệu hóa, hết hạn, tiếp tục khóa hoặc có dấu hiệu tấn công, chuyển nhóm AD/an ninh; không tự ý bật tài khoản hay đổi chính sách.
- Ghi người xác minh, tài khoản (không ghi mật khẩu), thời điểm, thao tác và kết quả vào ticket.

## English

**Purpose:** Unlock the correct account after verifying identity and authorization.

**Security:** Verify the requester using the company process before changing an account. Never ask for or record the user's password in a ticket. If sign-in activity looks suspicious, do not unlock the account; escalate to the security/AD team.

### Procedure

1. Confirm the username, department/manager, and trusted contact channel; match the request to the requester.
2. Check whether the account is locked, disabled, expired, or affected by another sign-in issue. Continue only if it is actually locked and you have the assigned permission.
3. Ask whether the user recently changed their password; check for devices or applications that may still have old credentials. Do not ask the user to send a password.
4. Open **Active Directory Users and Computers**, find the correct account, open **Properties > Account**, select **Unlock account**, and apply the change. Recheck the identity before saving.
5. Ask the user to sign in with their current credentials. If the account locks again, stop repeating the unlock; identify a device/service using old credentials or escalate to the AD administrator.

### Verify and record

- Confirm the user can sign in and access the required service.
- If the account is disabled, expired, repeatedly locks, or shows signs of attack, escalate to the AD/security team. Do not enable accounts or change policy without authorization.
- Record the verification method, account (never the password), time, action, and result in the ticket.

**Tham khảo / Reference:** [Microsoft Learn — Manage user accounts with Active Directory Users and Computers](https://learn.microsoft.com/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
