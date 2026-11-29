# 02 · Web enumeration — hiểu ứng dụng trước khi chọn payload

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

**Đi theo sáu câu hỏi:**

1. **Đang truy cập đúng site chưa?** Kiểm tra redirect, hostname, virtual host, scheme và port.
2. **Ứng dụng dùng gì?** Header, cookie, extension, HTML/JS, đường dẫn tĩnh, trang lỗi. Một dấu hiệu riêng lẻ chỉ là giả thuyết.
3. **Người dùng làm được gì?** Duyệt thủ công bằng Burp Community; lập danh sách chức năng và request.
4. **Dữ liệu đi vào đâu?** Query, form, JSON, cookie, header, tên file, trường upload.
5. **Có nội dung bỏ quên không?** Backup, config, tài liệu, repository, JS, directory listing.
6. **Phản hồi có gì khác thường?** Quyền truy cập, lỗi, nội dung, độ dài, redirect, thời gian.

## Lệnh mẫu · header, path và vhost

```bash
BASE_URL='http://lab.example'
curl -i "$BASE_URL/"
curl -i "$BASE_URL/does-not-exist-check"

# Thay wordlist bằng đường dẫn thực tế trên Kali
ffuf -u "$BASE_URL/FUZZ"   -w /path/to/web-wordlist.txt -ac -t 10

# Chỉ thêm extension phù hợp với công nghệ đã có bằng chứng
gobuster dir -u "$BASE_URL/"   -w /path/to/web-wordlist.txt -x php,txt,bak -t 10

# Vhost: lab.example phải trỏ đúng TARGET
ffuf -u "$BASE_URL/" -H 'Host: FUZZ.lab.example'   -w /path/to/subdomains.txt -ac -t 10
```

**Cần thấy:** path/vhost có phản hồi khác baseline và kiểm tra lại được bằng request riêng. HTTP 200 có thể là trang lỗi chung; HTTP 403 không chứng minh file tồn tại.

Với HTTPS, hostname còn ảnh hưởng **SNI và certificate**; chỉ đổi header `Host` không tái hiện mọi tình huống. Xác nhận tên miền và kết nối TLS riêng.

| Vật chứng | Cách chuyển thành hướng kiểm tra |
| --- | --- |
| JS có endpoint/tham số ẩn | Gửi request nhỏ, quan sát xác thực và kiểu dữ liệu |
| File backup/config | Xác định ứng dụng, môi trường, danh tính liên quan; giữ bí mật ở nơi phù hợp |
| Tài liệu, README, changelog | Trích username, hostname, version; kiểm tra lại trên ứng dụng |
| CMS/plugin cụ thể | Xác nhận version và điều kiện của advisory |
| Login/upload/export/search | Chọn nhánh tương ứng trong mục 03 |
| Chỉ thấy trang mặc định | Kiểm tra vhost, port web khác và nội dung được lộ từ dịch vụ khác |

Nguồn nền: [Module 2 · Web enumeration](https://app.notion.com/p/7abcab79cca14c9e82438644888e0f01) và [OSCP-2026-Resource](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc).

---

[← 01 · Recon](01-recon.md) · [03 · Initial access →](03-initial-access.md)
