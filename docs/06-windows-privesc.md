# 06 · Windows privilege escalation — token + ACL + trigger

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

| Hướng | Điều kiện phải cùng tồn tại | Kiểm tra quan trọng |
| --- | --- | --- |
| Credential | Credential hợp lệ và danh tính đó có quyền cần thiết | Local/domain, hạn chế remote logon, context phiên |
| Token privilege | Privilege hiện có và có cơ chế áp dụng tương thích | `whoami /priv`, OS/build, điều kiện kỹ thuật |
| Service binary | Ghi được executable hoặc cấu hình liên quan; service chạy quyền cao hơn | ACL của file/thư mục và đường kích hoạt |
| DLL hijack | Process đặc quyền thực sự tìm/nạp DLL ở vị trí mình ghi được | Search order và quan sát bằng Procmon |
| Unquoted service path | Path có space, không quote, điểm chặn ghi được, execution quyền cao | Tên file được xét và khả năng service chạy lại |
| Scheduled task | Task quyền cao dùng file/script/config mình sửa được | Principal, action, trigger, ACL |
| Application/kernel exploit | Version/build/config phù hợp | Advisory và rủi ro đối với môi trường |

## Lệnh nền · Windows CMD và PowerShell

CMD:

```shell
whoami /all
hostname
systeminfo
net user
net localgroup
ipconfig /all
route print
netstat -ano
schtasks /query /fo LIST /v
```

PowerShell — liệt kê dịch vụ và xem ACL của một file có căn cứ:

```powershell
Get-CimInstance Win32_Service |
  Select-Object Name,StartName,State,StartMode,PathName

Get-Process
Get-PSDrive -PSProvider FileSystem
Get-ChildItem 'C:\Program Files','C:\Program Files (x86)'
(Get-PSReadLineOption).HistorySavePath

sc.exe qc <SERVICE_NAME>
sc.exe sdshow <SERVICE_NAME>
icacls 'C:\Path\service.exe'
icacls 'C:\Path'
```

`sc.exe` được viết đầy đủ để tránh nhầm alias trong PowerShell. `icacls` xem quyền file/thư mục; `sc.exe sdshow` xem security descriptor của service. Đây là hai loại quyền khác nhau.

Nếu WMI/CIM bị chặn trong phiên remote, thử nguồn đọc khác như registry, `sc.exe` hoặc phiên được phép khác; lỗi công cụ chưa chứng minh dịch vụ không tồn tại.

**Đừng bỏ qua:** config ứng dụng, biến môi trường, script, PowerShell history, backup và vault. Khi đã lên quyền, xem lại những vị trí trước đó bị từ chối. Kết quả WinPEAS/PrivescCheck cần được xác nhận bằng identity, ACL và hành vi thực tế.

**Điểm dừng:** biết **thành phần nào → ai chạy → mình sửa được gì → khi nào nó chạy → danh tính đạt được**. Có `SeImpersonatePrivilege`, file writable hoặc path không quote riêng lẻ chưa đủ kết luận.

Nguồn nền: [Module 6 · Windows PE](https://app.notion.com/p/8012399fcc0b463c9842b0b8791ff268), Flow · Windows và Resource · Windows Priv.

---

[← 05 · Linux privilege escalation](05-linux-privesc.md) · [07 · Pivot & tunneling →](07-pivot-tunneling.md)
