# 13 · Passwords & credentials — tìm, nhận diện, khôi phục, xác minh

[Mục lục](../README.md) · [Windows](06-windows-privesc.md) · [AD](08-active-directory.md)

## Tra cứu nhanh

- [1. Phân biệt loại dữ liệu](#1-phân-biệt-loại-dữ-liệu)
- [2. Xác định và trích dữ liệu offline](#2-xác-định-và-trích-dữ-liệu-offline)
- [3. John / Hashcat và wordlist có căn cứ](#3-john--hashcat-và-wordlist-có-căn-cứ)
- [4. Tái sử dụng credential và guessing online](#4-tái-sử-dụng-credential-và-guessing-online)
- [5. Bài học từ log lab gốc](#5-bài-học-từ-log-lab-gốc)

Mở trang này khi gặp config, biến môi trường, backup, vault, private key hoặc password hash trong lab. **Artifact chứa credential và output khôi phục phải nằm ngoài repo**, kể cả khi là dữ liệu lab.

## 1. Phân biệt loại dữ liệu

| Loại | Hành động đúng |
| --- | --- |
| Plaintext credential | Xác định ứng dụng/identity, local hay domain, phạm vi quyền |
| Base64/hex/URL encoding | Decode; không gọi đó là “crack mã hóa” |
| Password hash | Nhận diện format/algorithm rồi thử offline |
| Vault/archive/key mã hóa | Tìm đúng container, keyfile và passphrase; dùng extractor tương ứng |
| NT hash | Có thể dùng NTLM ở context phù hợp; không giống bcrypt/web hash |
| NetNTLMv2 response | Challenge-response; không dùng trực tiếp như NT hash với -H |
| Kerberos ticket/key | Kiểm tra service, domain, expiry, encryption và identity |

Lưu ID tham chiếu như `CRED-01`, nguồn phát hiện và nơi lưu riêng; không ghi giá trị vào commit.

## 2. Xác định và trích dữ liệu offline

Chỉ áp dụng với artifact được phép lấy từ lab. Các tiện ích `*2john` và đường dẫn phụ thuộc bản Jumbo/package:

```bash
file /path/to/private/artifact
john --list=formats
hashcat --help

mkdir -p /path/to/private/work
zip2john /path/to/private/archive.zip > /path/to/private/work/archive.hash
keepass2john /path/to/private/vault.kdbx > /path/to/private/work/vault.hash
python3 /usr/share/john/ssh2john.py /path/to/private/id_rsa > /path/to/private/work/ssh.hash
```

KeePass có thể cần keyfile hoặc cơ chế/version không được extractor hỗ trợ. Private key không có passphrase không cần crack; vẫn phải bảo vệ file. Hash format không nhận diện được cần đối chiếu header/metadata, không chọn mode chỉ theo độ dài.

## 3. John / Hashcat và wordlist có căn cứ

```bash
john --wordlist=/path/to/lab-wordlist.txt /path/to/private/work/archive.hash
john --show /path/to/private/work/archive.hash

# Ví dụ bcrypt; chỉ dùng khi format đã xác nhận
hashcat -m 3200 -a 0 /path/to/private/bcrypt.hash /path/to/lab-wordlist.txt

# Ví dụ NT hash; không dùng mode này cho NetNTLMv2
hashcat -m 1000 -a 0 /path/to/private/nt.hash /path/to/lab-wordlist.txt
```

| Định dạng đã xác nhận | Hashcat mode tham khảo |
| --- | --- |
| NT | 1000 |
| bcrypt | 3200 |
| NetNTLMv2 | 5600 |
| Kerberos AS-REP etype 23 | 18200 |
| Kerberos TGS-REP etype 23 | 13100 |
| Kerberos TGS-REP etype 17 / 18 | 19600 / 19700 |

Đối chiếu example hash và help của phiên bản đang dùng; prefix/username/format export ảnh hưởng input. Không dùng `--force` để bỏ qua cảnh báo driver như bước mặc định. [John examples](https://www.openwall.com/john/doc/EXAMPLES.shtml) · [Hashcat example hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)

Wordlist có thể lấy từ tài liệu/nội dung của **ứng dụng lab**:

```bash
cewl http://lab.example/ -w /path/to/private/lab-words.txt
```

Không crack được với một wordlist không chứng minh password mạnh tuyệt đối. Giữ thời gian thử, rules/mask và lý do chọn.

## 4. Tái sử dụng credential và guessing online

Trước khi thử: đọc lockout policy, identity local/domain, dịch vụ cho phép và số lần thử. Credential tìm được trong app có thể không dùng được với OS.

```cmd
net accounts
net accounts /domain
```

Một phép xác minh có kiểm soát với NetExec:

```bash
TARGET='192.0.2.10'
DOMAIN='lab.example'
LAB_USER='student'
read -r -s -p 'Lab password: ' LAB_PASS
printf '\n'
nxc smb "$TARGET" -d "$DOMAIN" -u "$LAB_USER" -p "$LAB_PASS"
unset LAB_PASS
```

Nếu bài lab **cho phép guessing** với danh sách nhỏ, ví dụ một tài khoản SSH:

```bash
hydra -l "$LAB_USER" -P /path/to/private/lab-candidates.txt \
  -t 1 -W 5 -f "ssh://$TARGET"
```

`-t 1/-W 5` không tự bảo đảm không lockout; policy có thể nghiêm hơn. Tránh tự chuyển từ một phép thử sang spray cả domain/subnet. Kiểm tra nội dung phản hồi và quyền thực tế sau auth. [Hydra](https://github.com/vanhauser-thc/thc-hydra)

## 5. Bài học từ log lab gốc

- FTP/SMB backup có thể chứa browser profile, vault hoặc source/config.
- Firefox `logins.json` và `key4.db` là cặp artifact liên quan; primary password và version ảnh hưởng khả năng khôi phục. Không chỉ lấy mỗi một file rồi kết luận.
- DB/application credential khác local admin credential và domain credential.
- Cùng username ở hai máy có thể là hai local account khác nhau.
- Thấy bcrypt trong SQLite không có nghĩa đã có NT hash dùng với Pass-the-Hash.

Phần password được tổng hợp từ các ví dụ và nhánh Credentials trong [PEN-200](https://app.notion.com/p/351fc7553bcc802dbf7fd6f62274ee99), [Flow](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b), [Resource](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc). Module 5 riêng trong nguồn lúc rà soát chỉ có tiêu đề; các mẫu công cụ ở đây được bổ sung/đối chiếu riêng, không giả là nội dung đã viết đầy đủ trong module đó.

[← Đối chiếu nguồn](12-source-audit.md) · [Mục lục →](../README.md)
