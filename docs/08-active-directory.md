# 08 · Active Directory — theo đường đi của danh tính và quyền

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

**Vòng lặp chuẩn:** xác định context → lập bản đồ domain → chọn một cạnh có điều kiện đủ → kiểm chứng → nhận identity/quyền mới → enumeration lại. Lặp cùng phương pháp trên workstation, member server và DC; không cần ba checklist gần giống nhau.

| Lớp thông tin | Câu hỏi |
| --- | --- |
| Context | Local hay domain user? Domain/FQDN/DC/DNS nào? Giờ có lệch không? |
| Users/groups | Mình thuộc nhóm nào? Nhóm lồng nhau? Tài khoản nào có đặc quyền? |
| Computers/services | Ai là local admin ở máy nào? Có SMB/WinRM/RDP/SQL hay share nào? |
| Sessions | Ai đã đăng nhập ở đâu? Dữ liệu thu thập có còn phản ánh hiện trạng không? |
| ACL/GPO | Identity hiện tại có quyền tác động đối tượng nào? Cạnh đó dẫn tới đâu? |
| Authentication | Có SPN, không yêu cầu pre-auth, ticket/key/hash phù hợp không? |
| Trust/AD CS | Có cấu hình nào liên quan đến đường đi hiện tại? Xếp vào nhánh mở rộng khi có dữ kiện |

**SharpHound/RustHound** thu thập dữ liệu; **BloodHound** giúp xem quan hệ. Mũi tên trên đồ thị là hướng điều tra, cần kiểm tra lại quyền và điều kiện trên hệ thống. Không mặc định collector, phiên bản CE và câu Cypher nào cũng tương thích.

## Context tối thiểu · Windows

```shell
whoami /all
echo %USERDOMAIN%
echo %USERDNSDOMAIN%
net user /domain
net group /domain
nltest /dsgetdc:<DOMAIN>
```

Trong PowerShell, đọc biến bằng `$env:USERDOMAIN` và `$env:USERDNSDOMAIN`. Ghi lại FQDN, DC IP và mapping tên trước khi thử Kerberos.

| Kỹ thuật trong nguồn | Điều kiện cốt lõi | Không suy diễn thành |
| --- | --- | --- |
| AS-REP roasting | Tài khoản không yêu cầu Kerberos pre-auth | Mọi user đều áp dụng |
| Kerberoasting | Có SPN và khả năng xin service ticket theo context phù hợp | Có SPN là chắc crack được |
| Pass-the-hash | NT hash phù hợp và đường xác thực chấp nhận NTLM | Hash web bcrypt dùng được như NT hash |
| Pass-the-ticket | Ticket còn dùng được, đúng service/context và quyền | Có ticket là quyền trên mọi máy |
| ACL/group abuse | Quyền trên đúng object và đường đi từ object đó | WriteDACL tự động là Domain Admin |
| Silver ticket | Key của đúng service account và thông tin service/domain phù hợp | Ticket dùng được cho cả domain |
| DCSync | Có replication rights cần thiết trên domain | Local admin trên member server là đủ |

**Lateral movement:** lập ma trận **identity → host → protocol → authentication → mức quyền**. Với mỗi identity mới, kiểm tra những máy/dịch vụ có lý do liên quan. Tách local authentication khỏi domain authentication để tránh đọc sai kết quả.

**Ba điều log lab dạy được:**

- Credential trong config hoặc biến môi trường có thể mở một bước tiếp theo; cần xác minh phạm vi quyền.
- Local admin mở thêm khả năng đọc dữ liệu trên máy, nhưng phải tìm đường quyền tiếp theo trong domain.
- `WriteDACL → quyền trên group → identity/quyền mới` là chuỗi nhiều bước; giữ bằng chứng và thay đổi của từng bước.

Nguồn nền: [Module 9 · AD enumeration](https://app.notion.com/p/554359df425d4eb5b6f888174ea2f9a7), [Module 10 · AD authentication](https://app.notion.com/p/59e3fb9edb4d494b87f9444806a7e237), cùng PEN-200 · AD và Flow · AD.

---

[← 07 · Pivot & tunneling](07-pivot-tunneling.md) · [09 · Khi bị kẹt →](09-troubleshooting.md)
