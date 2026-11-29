# 12 · Đối chiếu ba nguồn và các sửa lỗi

[Mục lục](../README.md) · [Nguồn gốc](11-sources.md)

Ngày rà soát: **2026-11-29**. Phạm vi là kiến thức/lệnh hữu ích cho PEN-200 và lab: giữ phương pháp, bổ sung phần tra cứu bị thiếu, kiểm tra các câu lệnh và sửa diễn giải sai. Đây không phải bản sao lưu nguyên văn toàn bộ subpage, slide, video hoặc log lab.

## 1. Nguồn nào dùng cho việc gì?

| Mã | Nguồn | Nhánh được đối chiếu |
| --- | --- | --- |
| P | [PEN-200 IPMAC 2026](https://app.notion.com/p/351fc7553bcc802dbf7fd6f62274ee99) | Danh mục module; Module 1/6/7/9 chi tiết; Module 2/3/4/8/10 và Shell/File transfers từ các phần đã đọc; bài học tổng quát từ log |
| F | [Flow 2026 OSCP](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b) | Recon, Web, MSSQL, Linux, Windows, AD, ToolBox, vòng lặp sau khi có quyền |
| R | [OSCP-2026-Resource](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc) | Information Gathering, Web, Windows Priv, Linux Priv, Tunneling và danh mục tài nguyên |

Các khối trùng giữa nguồn chỉ có một nơi tra cứu chính trong repo. Slide/repository ngoài ba trang được giữ dưới dạng link nếu chưa rà soát toàn bộ. Module 5 Password Attacks và Module 13 Exam/Lab trong lần đọc có phần chỉ là tiêu đề; không coi tiêu đề là bài giảng đầy đủ.

## 2. Coverage map

| Nhóm trong nguồn | Mã | Bản repo đầy đủ hơn nằm ở đâu |
| --- | --- | --- |
| Passive/active, WHOIS, DNS records/zone/hosts | P/R | [Recon §1–2](01-recon.md) |
| Subdomain, DNS brute force, wildcard và vhost | P/F/R | [Recon §3](01-recon.md), [Web §5](02-web-enumeration.md) |
| TCP/UDP, raw privilege, host sweep, OS và NSE | P/F/R | [Recon §4–5](01-recon.md) |
| SMB/NetBIOS/RPC, shares/users, tải file | P/F/R | [Recon §6](01-recon.md) |
| FTP/FTPS, active/passive, binary mode | P/F/R | [Recon §7](01-recon.md) |
| SNMP community, version, MIB/OID | P/F/R | [Recon §8](01-recon.md) |
| DB/client/WinRM/RDP/NFS/TCP từ Windows | P/F | [Recon §9–10](01-recon.md) |
| SNI, baseline, WAF, fingerprint, content/JS/API/CMS | P/F/R | [Web](02-web-enumeration.md) |
| SQLi, traversal/LFI/RFI, upload, injection/XSS | P/F/R | [Initial access](03-initial-access.md) |
| MSSQL quyền/linked server/xp_cmdshell | P/F | [Initial access](03-initial-access.md) |
| Shell context, PTY, listener, transfer/upload | P/F | [Shell & file](04-shell-file-transfer.md) |
| Linux identity/file/job/SUID/PATH/capability/NFS | P/F/R | [Linux PE](05-linux-privesc.md) |
| Windows SID/token/IL/UAC, user/group/OS/patch | P/R | [Windows §1–2](06-windows-privesc.md) |
| Windows network/process/app/config/history/vault | P/F/R | [Windows §3–5](06-windows-privesc.md) |
| Service registry fallback, ACL và access check | P/F/R | [Windows §6–7](06-windows-privesc.md) |
| Binary/config/DLL/unquoted path và trigger | P/F/R | [Windows §8–10](06-windows-privesc.md) |
| Task/startup/installer policy, token privileges | P/F/R + đối chiếu kỹ thuật | [Windows §11–12](06-windows-privesc.md) |
| Automated checks, quyền mới, SAM offline | P/F | [Windows §13](06-windows-privesc.md) |
| SSH local/remote/SOCKS, Chisel, Ligolo/callback | P/F/R | [Pivot](07-pivot-tunneling.md) |
| AD context, LDAP, PowerView/SharpHound/BloodHound | P/F | [AD §1–5](08-active-directory.md) |
| Roasting, ticket/NTLM, ACL chain, replication | P/F | [AD §6–8](08-active-directory.md) |
| Credential/vault/hash, guessing và reuse | P/F/R + mẫu công cụ bổ sung | [Passwords](13-passwords-credentials.md) |
| Proof, report, kiểm tra khi bị kẹt | P/F/R | [Gỡ kẹt](09-troubleshooting.md), [Bằng chứng](10-evidence-exam.md) |

Coverage là mapping theo **nội dung**, không phải cam kết mỗi tool/payload trong nguồn đều có một bản sao. Installer/startup và một số mẫu LDAP/công cụ được bổ sung theo tham chiếu kỹ thuật, không gán ngược thành nội dung gốc của mọi nguồn.

## 3. Sửa lỗi và bỏ kết luận quá mức

| Vấn đề trong nguồn/bản ngắn | Cách sửa trong repo |
| --- | --- |
| Flag sai/viết tắt thiếu, dấu dash Unicode, nhầm enum4linux với enum4linux-ng | Dùng tên binary/flag cụ thể; bổ sung help/version check |
| UDP im lặng = chắc open | Giữ open\|filtered và probe đúng protocol |
| SYN scan “ẩn”, filtered = chắc WAF/firewall | Giải thích khả năng quan sát và nhiều nguyên nhân; dùng reason/trace để chẩn đoán |
| --disable-arp-ping “bắt buộc” trên mọi tunnel | Chọn theo L2/routing và loại tunnel |
| Mỗi subdomain dùng IP/server khác | DNS name khác với virtual host; xác nhận nội dung/SNI |
| FTP passive luôn dùng một dải port cố định | Dải phụ thuộc server configuration |
| SNMPv3 luôn username/password/encryption | Tách các security levels |
| ms-sql-* là enumeration không tài khoản | Chọn script; xp_cmdshell script là command execution |
| LFI đọc được file = có RCE | Cần include/runtime, quyền đọc và control nội dung |
| /etc/passwd cho biết shell của web command | Chỉ là login shell config; kiểm tra interpreter thực |
| --force dùng mặc định khi Hashcat lỗi | Chọn đúng hash format, driver và tool version |
| /tmp luôn noexec; nosetuid; /etc/contab | Đọc mount; dùng nosuid và /etc/crontab |
| ldd/ltrace được xem như đọc tĩnh mọi binary | Ưu tiên readelf/objdump; công cụ trace có thực thi |
| CanStop = user có SERVICE_STOP | Tách service capability khỏi quyền caller |
| RP/WP bị đảo trong một script | RP = START, WP = STOP với service object |
| Regex tìm quyền ở bất kỳ ACE = effective access | Xét trustee/group, Deny, generic mapping và token |
| Writable một thư mục bất kỳ = unquoted-path exploit | Xác định đúng executable candidate và trigger |
| Dịch vụ PE luôn cho SYSTEM | Giữ identity thực của service và quyền thu được |
| Zone.Identifier tự làm executable chạy Low IL | Không suy integrity level từ Mark-of-the-Web |
| SharpHound tự phân tích shortest path | Collector thu thập; BloodHound phân tích |
| LDAP/.NET “không bị phát hiện” | Không có bảo đảm đó; scope/volume/logging vẫn ảnh hưởng |
| HasSession: User → Computer | Sửa thành Computer → User |
| admincount/haslaps = có quyền sử dụng ngay | Là thuộc tính điều tra, cần kiểm tra quyền thực |
| Copy listener/route lab cũ hoặc xóa tun0 | Ghi topology, kiểm tra từng chiều, chỉ dọn tài nguyên mình tạo |
| Bật tắt AV/firewall, tạo admin user là bước mặc định | Không đưa vào workflow mặc định; proof tối thiểu và hoàn nguyên |

## 4. Kiểm chứng và giới hạn

- Đối chiếu kỹ thuật với tài liệu primary của Nmap, Samba, Microsoft, SpecterOps, PHP, Chisel/Ligolo, Impacket và tác giả công cụ.
- Kiểm tra Markdown, liên kết file/anchor, các code fence và cú pháp Bash/PowerShell ở mức parser.
- Không chạy scan, password guessing, credential dumping, service replacement hoặc exploit trên máy/đích thật để “test tài liệu”.
- Các placeholder, version, path, ACL, network và policy phải khớp lab mới xác nhận được hành vi runtime.
- Không lưu password, token API, NT hash, private key, proof hoặc nội dung hives vào repo.

Những mục Stack Buffer Overflow, RCE Electron, bypass/EDR chuyên sâu và nội dung video ngoài nguồn chưa được triển khai thành giáo trình riêng ở đây. Chúng được giữ trong [nguồn mở rộng](11-sources.md); không suy phạm vi kỳ thi từ tên chương cũ.

[← Nguồn](11-sources.md) · [13 · Passwords →](13-passwords-credentials.md)
