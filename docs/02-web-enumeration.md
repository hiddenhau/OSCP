# 02 · Web enumeration — site, công nghệ, chức năng và đầu vào

[Mục lục](../README.md) · [Recon](01-recon.md) · [Initial access](03-initial-access.md)

## Tra cứu nhanh

- [1. Đúng site, redirect, TLS và SNI](#1-đúng-site-redirect-tls-và-sni)
- [2. Fingerprint và phòng thủ](#2-fingerprint-và-phòng-thủ)
- [3. Map chức năng bằng browser và Burp Community](#3-map-chức-năng-bằng-browser-và-burp-community)
- [4. Directory, file và soft-404](#4-directory-file-và-soft-404)
- [5. Vhost discovery](#5-vhost-discovery)
- [6. Source, JS, tài liệu và API](#6-source-js-tài-liệu-và-api)
- [7. CMS và thành phần phụ thuộc](#7-cms-và-thành-phần-phụ-thuộc)
- [8. Khi nào chuyển sang exploitation?](#8-khi-nào-chuyển-sang-exploitation)

**Đi theo thứ tự:** đúng hostname/scheme/port → fingerprint → duyệt thủ công → map request → khám phá nội dung → chọn giả thuyết. Một HTTP status hoặc một header không xác nhận lỗ hổng.

## 1. Đúng site, redirect, TLS và SNI

```bash
TARGET='192.0.2.10'
DOMAIN='lab.example'
BASE_URL="http://$DOMAIN"

curl -i "$BASE_URL/"
curl -sS -L --max-redirs 5 -D headers.txt -o index.html "$BASE_URL/"
curl -i "$BASE_URL/does-not-exist-baseline"

# Giữ URL hostname để gửi cả Host và TLS SNI tới đúng IP
curl -i --resolve "$DOMAIN:443:$TARGET" "https://$DOMAIN/"
openssl s_client -connect "$TARGET:443" -servername "$DOMAIN"
```

Nếu lab dùng CA riêng, thêm `--cacert /path/to/lab-ca.pem`. Chỉ đổi `Host` khi URL là IP không thay SNI tương ứng. Không coi lỗi certificate là “không có website” hay mặc định bỏ qua xác thực TLS.

## 2. Fingerprint và phòng thủ

```bash
whatweb "$BASE_URL"
curl -sS -I "$BASE_URL/"
curl -sS "$BASE_URL/robots.txt"
curl -sS "$BASE_URL/sitemap.xml"
```

Đối chiếu header, cookie, extension, HTML comment, asset path, JS, trang lỗi và chức năng. Ví dụ PHPSESSID/JSESSIONID chỉ là dấu hiệu. Server banner có thể bị sửa hoặc không đại diện backend.

WAF: nhìn header/cookie, DNS và sự khác nhau giữa request baseline với request thử. WAF detection là giả thuyết; 403/429/500 cũng có thể do application, reverse proxy hoặc rate limit. Không dùng kết quả tool để khẳng định không thể kiểm thử thêm.

## 3. Map chức năng bằng browser và Burp Community

| Ghi lại | Ví dụ câu hỏi |
| --- | --- |
| Route + method | GET/POST/PUT? Có route cùng tên nhưng khác method không? |
| Auth + role | Anonymous và user được cấp thấy gì khác nhau? |
| Input | Query, form, JSON, cookie, header, filename, upload |
| Output | HTML/JSON/file/redirect, content type và response length |
| State | Token CSRF, session, workflow, bước nào thay đổi dữ liệu? |
| Trust boundary | Input đi vào SQL, command, template, filesystem hay browser? |

Dùng Repeater để giữ một request baseline và đổi một biến mỗi lần. Trong bài học header/parameter discovery có Param Miner; kiểm tra khả năng tương thích và quy chế thi trước khi dùng plugin. Không mặc định mọi plugin Burp là được phép.

## 4. Directory, file và soft-404

```bash
WORDLIST='/path/to/web-wordlist.txt'
ffuf -u "$BASE_URL/FUZZ" -w "$WORDLIST" -ac -t 10 -o paths.json

# Chỉ chọn extension đã có cơ sở
gobuster dir -u "$BASE_URL/" -w "$WORDLIST" -x php,txt,bak -t 10

# Một tầng recursion có giới hạn, không chạy toàn cây vô hạn
ffuf -u "$BASE_URL/FUZZ" -w "$WORDLIST" -ac -t 10 \
  -recursion -recursion-depth 1 -o recursive.json
```

Trước khi filter: kiểm tra body/length/title của vài path không tồn tại. `-ac` giúp calibration, không bảo đảm loại mọi false positive. Với `-fc/-fs/-fw/-fl`, dùng baseline thực tế; filter 403 hoặc một độ dài mù có thể bỏ mất đầu mối. Kiểm tra lại hit bằng request riêng. [ffuf usage](https://github.com/ffuf/ffuf)

## 5. Vhost discovery

```bash
ffuf -u "http://$TARGET/" -H "Host: FUZZ.$DOMAIN" \
  -w /path/to/subdomains.txt -ac -t 10

# Sau khi có tên ứng viên, xác nhận bằng request riêng
curl -i --resolve "portal.$DOMAIN:80:$TARGET" "http://portal.$DOMAIN/"
```

Với HTTPS, xác nhận tên ứng viên bằng URL và `--resolve` để có SNI đúng. Cùng IP nhưng nội dung khác theo Host là vhost; DNS wildcard không chứng minh mọi tên là site khác.

## 6. Source, JS, tài liệu và API

```bash
# Phân tích file đã lấy từ đúng ứng dụng
rg -n -i 'api|endpoint|fetch\(|axios|graphql|sourceMappingURL' ./downloaded-js
rg -n -i 'password|secret|token|username|TODO|backup' ./downloaded-content

# Khi đã tìm ra API/metadata endpoint cụ thể
curl -i "$BASE_URL/api/"
curl -i "$BASE_URL/openapi.json"
```

Tên `openapi.json` chỉ là phép thử mẫu, không phải endpoint bắt buộc. Từ spec/JS: lấy server URL, route, verb, param, auth scheme và object identifier; kiểm tra đúng context của user được cấp. Không biến API enum thành scan mọi endpoint đoán được.

Tài liệu tải xuống có thể cho username, hostname, software version hoặc đường dẫn. Metadata, source map hay file `.git` cần xác nhận nội dung thực; một file chứa chữ “.git” không nhất thiết là một repository tải được. Không đưa dữ liệu nhạy cảm tìm thấy vào repo.

## 7. CMS và thành phần phụ thuộc

Chỉ dùng scanner CMS sau khi có dấu hiệu đáng tin:

```bash
# Không hard-code API token của giảng viên
wpscan --url "$BASE_URL" --enumerate u,ap,at
```

Plugin/theme được phát hiện, plugin/theme vulnerable và plugin đang thực thi là ba kết luận khác nhau. Dữ liệu vulnerability API có thể yêu cầu token cá nhân; lưu ngoài repo. Xác nhận version, auth requirement và config của advisory trước khi chọn exploit. [WPScan](https://github.com/wpscanteam/wpscan)

## 8. Khi nào chuyển sang exploitation?

| Đầu mối | Đi tiếp |
| --- | --- |
| Param file/download/include | Traversal/LFI; xác định read hay include |
| Search/filter/ID ảnh hưởng DB | SQLi có baseline và cặp đối chứng |
| Upload/import | Nơi lưu, đổi tên, handler, quyền truy cập và cách backend dùng file |
| Chức năng gọi system utility | Command context, OS, shell và escaping |
| Input được browser diễn giải | XSS context/sink, interaction và quyền người xem |
| Product/version khớp advisory | Đọc code exploit và prerequisites |
| Credential/vault/hash | [Quy trình credential](13-passwords-credentials.md) |

Nguồn: [PEN-200 · Module 2](https://app.notion.com/p/7abcab79cca14c9e82438644888e0f01), [Flow · Web Enum](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b), [Resource · Web cheatsheet](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc).

[← 01 · Recon](01-recon.md) · [03 · Initial access →](03-initial-access.md)
