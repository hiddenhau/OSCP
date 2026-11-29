# 01 · Recon — từ IP/domain đến các hướng kiểm tra

[Mục lục](../README.md) · [Web](02-web-enumeration.md) · [Windows PE](06-windows-privesc.md)

## Tra cứu nhanh

- [1. Chuẩn bị và chọn loại thu thập](#1-chuẩn-bị-và-chọn-loại-thu-thập)
- [2. DNS: record, zone, reverse và resolver](#2-dns-record-zone-reverse-và-resolver)
- [3. Subdomain khác virtual host](#3-subdomain-khác-virtual-host)
- [4. Host discovery và scan TCP/UDP](#4-host-discovery-và-scan-tcpudp)
- [5. NSE và fingerprint có chọn lọc](#5-nse-và-fingerprint-có-chọn-lọc)
- [6. SMB/NetBIOS/RPC: từ share đến file hữu ích](#6-smbnetbiosrpc-từ-share-đến-file-hữu-ích)
- [7. FTP/FTPS: kênh lệnh khác kênh dữ liệu](#7-ftpftps-kênh-lệnh-khác-kênh-dữ-liệu)
- [8. SNMP: community/version và OID cụ thể](#8-snmp-communityversion-và-oid-cụ-thể)
- [9. Database, remote access và NFS](#9-database-remote-access-và-nfs)
- [10. Kiểm tra TCP từ Windows khi không có Nmap](#10-kiểm-tra-tcp-từ-windows-khi-không-có-nmap)
- [Nguồn và điểm kiểm tra](#nguồn-và-điểm-kiểm-tra)

**Đầu ra:** bảng host → port → dịch vụ → hostname → identity → đầu mối → phép thử tiếp theo. Enumeration lặp lại mỗi khi có hostname, credential, quyền hoặc subnet mới.

## 1. Chuẩn bị và chọn loại thu thập

- Passive: tra nguồn bên thứ ba, tài liệu và certificate transparency; dữ liệu có thể cũ.
- Active: truy vấn DNS của đích, scan, kết nối dịch vụ; kết quả vẫn cần diễn giải.
- Đưa IP/domain mới vào danh sách giả thuyết; chỉ kiểm tra các tài sản thuộc phạm vi lab/engagement.

Các biến minh họa dưới đây phải thay bằng môi trường được cấp. `192.0.2.0/24` là dải dùng cho tài liệu.

```bash
TARGET='192.0.2.10'
SUBNET='192.0.2.0/24'
DOMAIN='lab.example'
DNS_IP='192.0.2.53'
LAB_USER='student'
mkdir -p recon
```

## 2. DNS: record, zone, reverse và resolver

| Record | Tìm gì |
| --- | --- |
| A / AAAA | Địa chỉ IPv4/IPv6 |
| CNAME | Alias và dịch vụ phụ thuộc |
| NS / SOA | Authoritative server và zone |
| MX / TXT | Mail, policy và tên dịch vụ |
| PTR | Tên gợi ý từ IP; không thay thế forward lookup |
| SRV | Vị trí dịch vụ, nhất là trong AD |

```bash
dig "$DOMAIN" A +short
dig "$DOMAIN" AAAA +short
dig "$DOMAIN" NS +short
dig "$DOMAIN" MX +short
dig "$DOMAIN" TXT +short
dig -x "$TARGET" +short

# Hỏi resolver/DNS server cụ thể của lab
dig @"$DNS_IP" "$DOMAIN" SOA
host -t A "$DOMAIN" "$DNS_IP"
host -t MX "$DOMAIN" "$DNS_IP"

# Zone transfer: chỉ thử trên authoritative server được phép
dig @"$DNS_IP" "$DOMAIN" AXFR

# AD: thay DOMAIN bằng DNS domain thực tế
dig @"$DNS_IP" "_ldap._tcp.dc._msdcs.$DOMAIN" SRV
```

`AXFR` bị từ chối không đồng nghĩa zone không có record. `dig` hỏi DNS, thường không dùng `/etc/hosts`; kiểm tra phân giải của ứng dụng bằng `getent hosts "$DOMAIN"`. Hosts file: Linux `/etc/hosts`; Windows `C:\Windows\System32\drivers\etc\hosts`.

WHOIS là đầu mối về registrar, NS và IP allocation, không chứng minh sở hữu hoặc phạm vi:

```bash
whois "$DOMAIN"
whois "$TARGET"
```

## 3. Subdomain khác virtual host

Subdomain là tên trong DNS; nhiều tên có thể dùng cùng IP. Vhost là cách ứng dụng chọn site theo hostname; có thể không có record DNS công khai. Không mặc định “mỗi subdomain = một server khác”.

```bash
# Thu thập tên từ nguồn bên thứ ba; cần Internet và cấu hình provider phù hợp
subfinder -d "$DOMAIN" -silent

# DNS enumeration và brute force có giới hạn
dnsrecon -d "$DOMAIN" -t std
dnsrecon -d "$DOMAIN" -D /path/to/subdomains.txt -t brt
gobuster dns -d "$DOMAIN" -w /path/to/subdomains.txt

# Bản tối giản: ghi lại record thay vì chỉ giữ dòng có chữ "found"
while IFS= read -r sub; do
  host "$sub.$DOMAIN" "$DNS_IP"
done < /path/to/subdomains.txt
```

Kiểm tra một tên ngẫu nhiên để phát hiện wildcard DNS. Sau đó đối chiếu bằng HTTP/TLS ở [Web enumeration](02-web-enumeration.md). Certificate hoặc lịch sử DNS chỉ gợi ý origin IP; xác nhận đúng hostname, SNI, certificate và nội dung. Không tự mở rộng phạm vi tới IP lấy từ nguồn lịch sử.

## 4. Host discovery và scan TCP/UDP

```bash
# Host discovery trên subnet được cấp
nmap -sn -n "$SUBNET" -oA recon/discovery

# Không có phản hồi discovery? Kiểm tra đích cụ thể với -Pn
nmap -sT -Pn -n --top-ports 1000 "$TARGET" -oA recon/tcp-top
nmap -sT -Pn -n -p- "$TARGET" -oA recon/tcp-all

# Nhận diện chỉ các port đã mở; thay danh sách port
nmap -sT -Pn -n -sV -sC -p 21,22,80,139,445 "$TARGET" -oA recon/services

# Raw SYN / OS detection cần quyền raw-packet phù hợp
sudo nmap -sS -Pn -n -p 22,80,445 "$TARGET"
sudo nmap -O --osscan-limit "$TARGET"

# UDP: ít port trước, rồi xác nhận bằng dịch vụ
sudo nmap -sU -Pn -n --top-ports 100 "$TARGET" -oA recon/udp
sudo nmap -sU -sV -Pn -n -p 53,161 "$TARGET"

# Debug một port, tránh packet-trace cho cả subnet
nmap -sT -Pn -n --reason --packet-trace -p 445 "$TARGET"
```

| Kết quả | Hiểu đúng |
| --- | --- |
| TCP open | Kết nối/dấu hiệu tương ứng mở; cần nhận diện dịch vụ |
| closed | Có phản hồi cho thấy port không lắng nghe tại thời điểm thử |
| filtered | Probe không đủ để xác định; có thể filtering, mất gói hoặc điều kiện mạng |
| UDP open\|filtered | Không có phản hồi kết luận; cần probe đúng protocol |
| OS guess | Ước lượng fingerprint; `--osscan-limit` giới hạn đích phù hợp, không bảo đảm chính xác |

`-sT` dùng TCP connect; `-sS` dùng raw SYN khi có quyền. SYN scan vẫn bị log/phát hiện. `-Pn` bỏ host discovery, không vượt firewall. `--disable-arp-ping` không phải cờ bắt buộc cho mọi VPN/tunnel. Quét qua SOCKS dùng TCP connect được proxy hỗ trợ; xem [Pivot](07-pivot-tunneling.md). Tăng rate từng bước sau khi đã có baseline; không mặc định ép `--min-rate`.

## 5. NSE và fingerprint có chọn lọc

```bash
# Xem script làm gì trước khi chạy
nmap --script-help 'smb-enum-shares'
nmap --script-help 'ms-sql-info'

nmap -sT -Pn -p 445 --script smb-os-discovery,smb-enum-shares "$TARGET"
nmap -sT -Pn -p 21 --script ftp-anon,ftp-syst "$TARGET"
nmap -sT -Pn -p 80,443 --script http-title,http-headers "$TARGET"
nmap -sT -Pn -p 1433 --script ms-sql-info "$TARGET"
```

Không gom `--script smb-*`, `ms-sql-*` hay `snmp*` thành “enumeration an toàn”: trong đó có script guessing, intrusive hoặc thực thi lệnh. Ví dụ `ms-sql-xp-cmdshell` thực thi OS command, không phải phép đọc banner. [NSE script cụ thể](https://nmap.org/nsedoc/scripts/ms-sql-xp-cmdshell.html)

## 6. SMB/NetBIOS/RPC: từ share đến file hữu ích

```bash
nmap -sT -Pn -n -p 139,445 "$SUBNET" -oA recon/smb-hosts
nbtscan -r "$SUBNET"
nxc smb "$TARGET"

# Null/guest chỉ là phép thử, server có thể từ chối
smbclient -L "//$TARGET" -N
smbclient "//$TARGET/SHARE" -N

# Có tài khoản: smbclient hỏi password
smbclient -L "//$TARGET" -U "$DOMAIN/$LAB_USER"
smbclient "//$TARGET/SHARE" -U "$DOMAIN/$LAB_USER"

# RPC: null session hoặc identity được cấp
rpcclient "$TARGET" -U '' -N -c 'srvinfo; enumdomusers; querydominfo'
rpcclient "$TARGET" -U "$DOMAIN/$LAB_USER" -c 'enumdomusers; querydominfo'

# Dùng binary enum4linux-ng, không trộn flag của enum4linux đời cũ
enum4linux-ng -A "$TARGET"
```

Khi cần NetExec/SMBMap với credential, lấy giá trị vào biến cục bộ thay vì ghi vào tài liệu:

```bash
read -r -s -p 'Lab password: ' LAB_PASS
printf '\n'
nxc smb "$TARGET" -d "$DOMAIN" -u "$LAB_USER" -p "$LAB_PASS" --shares
smbmap -H "$TARGET" -u "$LAB_USER" -p "$LAB_PASS"
unset LAB_PASS
```

Với tài khoản local, chọn `--local-auth` thay cho domain context. CLI có thể làm credential xuất hiện trong process list/log; output cần lưu riêng.

Trong phiên `smbclient`:

```text
ls
cd Backup
get "Example File.txt"
lcd /path/to/local-downloads
recurse ON
prompt OFF
mget *
```

Chỉ tải cây cần thiết; không mặc định mirror toàn bộ share. Nếu được phép kiểm chứng quyền ghi, dùng file đánh dấu rồi xóa đúng file đó, không upload shell để “test share”:

```text
put lab-marker.txt lab-marker.txt
del lab-marker.txt
```

**Giữ:** share, identity, quyền đọc/ghi, script/config/backup/tài liệu và hostname mới. Signing tắt hoặc SMBv1 có mặt là thuộc tính cấu hình, chưa phải một chuỗi khai thác hoàn chỉnh. [Samba smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) · [enum4linux-ng](https://github.com/cddmp/enum4linux-ng) · [NetExec shares](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares)

## 7. FTP/FTPS: kênh lệnh khác kênh dữ liệu

```bash
nmap -sT -Pn -sV -p 21 --script ftp-anon,ftp-syst "$TARGET"
nc -nv "$TARGET" 21
openssl s_client -connect "$TARGET:21" -starttls ftp
ftp "$TARGET"
```

Trong client FTP, dùng `help` vì tên lệnh khác nhau giữa implementation:

```text
ls -la
pwd
cd backup
binary
get archive.zip
passive
ls -la
bye
```

- Active: server mở data connection về client; NAT/firewall ở client có thể chặn.
- Passive: client kết nối tới data port do server công bố; dải port phụ thuộc cấu hình, không cố định 40000–50000.
- Login được nhưng listing treo: thử mode khác và kiểm tra địa chỉ/port PASV; đó không tự động là lỗi credential.
- Dùng binary cho archive/executable. FTP, FTPS và SFTP/SSH là các protocol khác nhau.
- `anonymous_enable`, `anon_upload_enable`, `write_enable`, `anon_root` chỉ có ý nghĩa khi đọc được config thực và quyền filesystem tương ứng.

## 8. SNMP: community/version và OID cụ thể

```bash
sudo nmap -sU -Pn -sV -p 161 "$TARGET"
read -r -s -p 'Lab SNMP community: ' SNMP_COMM
printf '\n'

snmpwalk -v2c -c "$SNMP_COMM" "$TARGET" 1.3.6.1.2.1.1
snmpwalk -v2c -c "$SNMP_COMM" "$TARGET" 1.3.6.1.2.1.2
snmpwalk -v2c -c "$SNMP_COMM" "$TARGET" 1.3.6.1.2.1.25.4.2.1.2
snmpwalk -v2c -c "$SNMP_COMM" "$TARGET" 1.3.6.1.2.1.25.6.3.1.2
unset SNMP_COMM

# Chỉ khi bài lab cho phép thử community list hữu hạn
onesixtyone -c /path/to/lab-communities.txt "$TARGET"
```

| OID | Nội dung thường hữu ích |
| --- | --- |
| 1.3.6.1.2.1.1 | System: description, name, contact |
| 1.3.6.1.2.1.2 | Interfaces |
| 1.3.6.1.2.1.25.4.2.1.2 | Process names theo HOST-RESOURCES-MIB |
| 1.3.6.1.2.1.25.6.3.1.2 | Installed software names nếu agent hỗ trợ |

Có thể thay `-v2c` bằng `-v1` khi đúng phiên bản lab. Numeric OID dùng được khi máy học viên chưa có MIB names. Không có OID không đồng nghĩa thiết bị không có process/phần mềm. SNMPv3 có mức `noAuthNoPriv`, `authNoPriv`, `authPriv`; không mặc định mọi v3 đều có password và encryption. [Net-SNMP snmpwalk](https://www.net-snmp.org/docs/man/snmpwalk.html)

## 9. Database, remote access và NFS

```bash
# SQL auth / Windows auth: client hỏi mật khẩu khi cần
impacket-mssqlclient "$LAB_USER@$TARGET"
impacket-mssqlclient "$DOMAIN/$LAB_USER@$TARGET" -windows-auth
mysql -h "$TARGET" -P 3306 -u "$LAB_USER" -p

# Với account được cấp quyền remote logon
ssh "$LAB_USER@$TARGET"
evil-winrm -i "$TARGET" -u "$LAB_USER"

# NFS discovery; quyền mount khác quyền ghi và UID mapping
showmount -e "$TARGET"
```

FreeRDP: dùng binary có trên máy (`xfreerdp` hoặc `xfreerdp3`) với `/v:TARGET /u:LAB_USER /d:DOMAIN /dynamic-resolution`; kiểm tra help về cách nhập password, NLA và certificate. Không coi một login thành công hoặc nhãn `Pwn3d!` là bằng chứng đầy đủ về mọi quyền.

Đi tiếp: [SQL/initial access](03-initial-access.md), [NFS và Linux PE](05-linux-privesc.md), [credential](13-passwords-credentials.md).

## 10. Kiểm tra TCP từ Windows khi không có Nmap

```powershell
$Target = '192.0.2.10'
Test-NetConnection -ComputerName $Target -Port 445

80,443,445,5985 | ForEach-Object {
    $Port = $_
    [pscustomobject]@{
        Target = $Target
        Port = $Port
        Open = Test-NetConnection -ComputerName $Target -Port $Port -InformationLevel Quiet
    }
}
```

Chọn vài port có căn cứ; loop connect đồng bộ trên cả 65535 port dễ rất chậm. Không dùng loop in “open” sau mỗi lần gọi socket mà không kiểm tra thành công.

## Nguồn và điểm kiểm tra

Nguồn lớp: [PEN-200 · Module 1](https://app.notion.com/p/a044fc0952314a99a05f149db7f508f8), [Flow · Recon](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b), [Resource · Information Gathering](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc). Tham chiếu scan: [Nmap scan techniques](https://nmap.org/book/man-port-scanning-techniques.html), [host discovery](https://nmap.org/book/man-host-discovery.html).

**Hoàn tất một lượt:** mỗi dịch vụ có một phép kiểm tra tầng ứng dụng; có danh sách hostname/identity/đầu mối mới; biết giả thuyết nào đã bị loại trừ. Xem [đối chiếu và sửa lỗi nguồn](12-source-audit.md).

[← Mục lục](../README.md) · [02 · Web enumeration →](02-web-enumeration.md)
