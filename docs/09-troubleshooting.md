# 09 · Khi bị kẹt — kiểm tra giả định thay vì đổi công cụ liên tục

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

| Triệu chứng | Kiểm tra tiếp |
| --- | --- |
| Full scan khác scan ban đầu | Rate, VPN, timeout, quyền và đường đi; kiểm tra lại port cụ thể |
| Mọi URL đều trả 200 | So baseline body/length/title/redirect; kiểm tra soft-404 |
| Không tìm được nội dung web | Hostname/SNI, vhost, port khác, JS, file từ FTP/SMB |
| Có file read nhưng không có RCE | File được đọc hay include? Có control nội dung không? Runtime có diễn giải không? |
| Command nhỏ chạy, reverse shell không về | OS/shell/quoting/encoding, binary, IP listener và route chiều về |
| Credential đúng nhưng remote thất bại | Protocol, local/domain context, quyền remote logon, account restriction |
| Tool báo service writable nhưng chưa leo được | Đúng file chưa? Quyền process? Trigger/restart? Architecture? |
| AD tool lỗi | DNS, FQDN, clock skew, network, auth method, version compatibility |
| Có root/admin nhưng chưa tiến triển | Đọc lại config, backup, quyền mới và mạng; bổ sung bản đồ AD |
| Lặp lại cùng phép thử không có dữ kiện mới | Ghi giả thuyết đã loại trừ; chuyển sang đầu mối có bằng chứng hơn |

**Thứ tự ưu tiên do bản tổng hợp đề xuất:** dữ kiện cụ thể, điều kiện dễ xác nhận, bước thử nhỏ và khả năng hoàn nguyên. Khi một giả thuyết không tạo thông tin mới, đổi giả thuyết trước khi mở rộng wordlist.

---

[← 08 · Active Directory](08-active-directory.md) · [10 · Bằng chứng, ôn thi và cách ghi note →](10-evidence-exam.md)
