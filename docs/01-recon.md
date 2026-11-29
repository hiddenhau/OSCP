# 01 · Recon — biến IP thành danh sách giả thuyết

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

**Thứ tự:** port thường → toàn bộ TCP → nhận diện port mở → UDP chọn lọc → enumeration theo dịch vụ. Port number chỉ gợi ý; banner và phản hồi giúp xác nhận dịch vụ.

## Lệnh nền · Nmap trên Kali

Các lệnh dưới tạo kết nối mạng và lưu kết quả vào thư mục hiện tại.

```bash
TARGET='192.0.2.10'   # IP minh họa; thay bằng máy lab

nmap -sT -Pn -n --top-ports 1000 -oA tcp-top "$TARGET"
nmap -sT -Pn -n -p- -oA tcp-all "$TARGET"

# Thay danh sách bằng các port thực sự mở
nmap -sT -Pn -n -sV -sC -p 22,80,445 -oA services "$TARGET"

# UDP cần quyền phù hợp
sudo nmap -sU -Pn -n --top-ports 100 -oA udp-top "$TARGET"
```

`-Pn` bỏ bước kiểm tra host sống; `-sC` chạy bộ script mặc định. Đọc mô tả script trước khi dùng với dịch vụ nhạy cảm. Chưa cần ép `--min-rate` khi chưa biết chất lượng VPN; quét quá nhanh có thể bỏ sót.

**Đọc kết quả:** `open` → chuyển sang kiểm tra dịch vụ; `filtered` → còn khả năng bị lọc hoặc mất gói; `open|filtered` ở UDP → chưa đủ để kết luận mở.

Cú pháp được đối chiếu với [Nmap Options Summary](https://nmap.org/book/man-briefoptions.html).

| Dịch vụ gợi ý | Kiểm tra trước | Đầu mối đáng giữ |
| --- | --- | --- |
| FTP · 21 | Anonymous nếu được phép; file ẩn; mode passive/active khi listing lỗi | Backup, tài liệu, source, tên tài khoản |
| SSH · 22 | Banner, tài khoản/key có căn cứ | Đường đăng nhập; đừng mặc định phải brute force |
| HTTP(S) · mọi port | Hostname, redirect, chức năng, source, JS | Vhost, endpoint, tham số, công nghệ |
| SMB · 445 | Domain/hostname, shares, quyền đọc theo danh tính hiện có | Script, config, backup, tên máy/user |
| SNMP · 161/UDP | Community được cấp hoặc giá trị lab cho phép thử | Interface, process, phần mềm, thông tin mạng |
| MSSQL/MySQL · 1433/3306 | Kiểu xác thực, DB hiện có, quyền phiên hiện tại | Config ứng dụng, service identity, linked server |
| DNS/Kerberos/LDAP · 53/88/389… | Có phải DC? Domain, DNS, giờ hệ thống | Bắt đầu nhánh AD |
| RDP/WinRM · 3389/5985/5986 | Tài khoản nào có quyền vào dịch vụ | Remote access khác với local admin |
| NFS/RPC · 2049/111 | Export và quyền thực tế nếu có | Shared filesystem, UID mapping |

## Mẫu enumeration dịch vụ

```bash
# SMB: phiên không tài khoản; thất bại không chứng minh không có share
smbclient -L "//$TARGET" -N

# SMB: tài khoản được cấp; chương trình hỏi mật khẩu
smbclient "//$TARGET/SHARE" -U 'LABDOMAIN/LAB_USER'

# FTP: dùng interactive client rồi kiểm tra ls -la
ftp "$TARGET"

# SNMP: chỉ dùng community của lab
snmpwalk -v2c -c '<COMMUNITY>' "$TARGET" 1.3.6.1.2.1.1

# NFS: xem export được công bố
showmount -e "$TARGET"
```

Với FTP, lỗi `ls` có thể do kênh data/mode kết nối, không nhất thiết do xác thực. Với SMB, ghi lại rõ **identity → share → quyền → file hữu ích**.

**Điểm dừng:** mỗi port mở có ít nhất một lần kiểm tra ở tầng ứng dụng; đầu mối mới được ghi thành hành động cụ thể. Không cần dồn mọi công cụ vào mọi port.

Nguồn nền: [Module 1 · Information Gathering](https://app.notion.com/p/a044fc0952314a99a05f149db7f508f8) và [Flow 2026 OSCP](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b).

---

[← Mục lục](../README.md) · [02 · Web enumeration →](02-web-enumeration.md)
