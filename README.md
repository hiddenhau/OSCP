# OSCP / PEN-200 — Bản đồ thực hành & Cheatsheet

Tài liệu tiếng Việt để học PEN-200 và thực hành OSCP: **dấu hiệu → điều kiện → bước kiểm tra → kết quả cần có**.

Biên tập và đối chiếu nguồn ngày **2026-11-29**. Các lệnh có ghi môi trường và điều kiện áp dụng; đã rà soát cú pháp tài liệu, chưa được chạy kiểm chứng trong lab đích. Phạm vi sử dụng: lab được phép, hệ thống sở hữu hoặc engagement có ủy quyền.

## Tôi đang ở đâu?

```mermaid
flowchart TD
  R["01 · Recon"] --> I["02–03 · Web / Initial access"]
  I --> S["04 · Shell & file"]
  S --> L["05 · Linux privilege escalation"]
  S --> W["06 · Windows privilege escalation"]
  L --> N["Quyền mới → enumeration lại"]
  W --> N
  N --> A["07–08 · Pivot & Active Directory"]
  A --> R
  N --> E["10 · Bằng chứng & báo cáo"]
  A --> E
```

| Tình huống | Mở mục | Đầu ra cần có |
| --- | --- | --- |
| Chỉ có IP | [01 · Recon](docs/01-recon.md) | Danh sách port, dịch vụ, phiên bản, hostname |
| Có website nhưng chưa thấy hướng vào | [02 · Web](docs/02-web-enumeration.md) | Bản đồ chức năng, tham số, file và công nghệ |
| Có một dấu hiệu lỗi hoặc CVE | [03 · Initial access](docs/03-initial-access.md) | PoC nhỏ, điều kiện áp dụng và kết quả lặp lại được |
| Có lệnh chạy nhưng shell khó dùng | [04 · Shell & file](docs/04-shell-file-transfer.md) | Đúng môi trường, đường kết nối, shell dùng được |
| Có shell Linux thường | [05 · Linux](docs/05-linux-privesc.md) | Một quyền hoặc thành phần có thể kiểm soát |
| Có shell Windows thường | [06 · Windows](docs/06-windows-privesc.md) | Token, ACL, service/task, đường kích hoạt |
| Chỉ máy đã vào được mới thấy dịch vụ khác | [07 · Pivot](docs/07-pivot-tunneling.md) | Sơ đồ đường đi và kết nối thử thành công |
| Đang ở domain | [08 · Active Directory](docs/08-active-directory.md) | Đường đi giữa các danh tính, máy và quyền |
| Thử nhiều nhưng không tiến triển | [09 · Gỡ kẹt](docs/09-troubleshooting.md) | Loại trừ một giả thuyết hoặc tìm dữ kiện mới |
| Đã đạt mục tiêu | [10 · Bằng chứng](docs/10-evidence-exam.md) | Chuỗi bước đủ để người khác tái hiện |

## Bốn khái niệm nền

Xác thực = bạn là ai; phân quyền = bạn được làm gì; local admin = quyền trên một máy; domain privilege = quyền đối với đối tượng trong AD. Một lần đăng nhập thành công chưa chứng minh có quyền quản trị.

## Quy ước

`TARGET` = máy đích; `KALI_IP` = IP máy học viên mà đích đi tới được; `PIVOT` = máy trung chuyển; `DC_IP` = domain controller; `LAB_USER` = tài khoản được cấp. Chuỗi trong `<...>` phải thay trước khi chạy. Lệnh Linux chạy trong Bash/Kali; lệnh Windows được ghi rõ CMD hoặc PowerShell.

## Tài liệu và mẫu ghi chú

- [Nguồn và phạm vi biên tập](docs/11-sources.md).
- [Bảng đối chiếu ba nguồn và sửa lỗi](docs/12-source-audit.md).
- [Passwords & credentials](docs/13-passwords-credentials.md): hash, vault, wordlist và xác minh có kiểm soát.
- [Mẫu ghi chú từng máy lab](templates/host-notes.md): sao chép khi bắt đầu một máy mới.
- Tìm nhanh: dùng **Go to file** hoặc tìm nội dung trong repository bằng từ khóa kỹ thuật, ví dụ `SUID`, `WriteDACL`, `SNI`, `xp_cmdshell`.

Các file trong `docs/` là tài liệu tra cứu; code block là ví dụ để đọc và điều chỉnh, không phải script chạy tự động. Lưu log, bằng chứng và dữ liệu lab riêng; chỉ đưa bài học đã loại bí mật vào repository.
