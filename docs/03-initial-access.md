# 03 · Initial access — chọn hướng từ bằng chứng

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

| Hướng | Dấu hiệu | Điều kiện cần xác nhận | Bước kiểm chứng nhỏ |
| --- | --- | --- | --- |
| CVE ứng dụng | Product/version hoặc chức năng khớp advisory | Version, config, auth, platform, endpoint | Đọc exploit; xác nhận hành vi tối thiểu trước |
| SQL injection | Tham số làm đổi lỗi/kết quả/thời gian | Input đi vào truy vấn; xác định DBMS và ngữ cảnh | So sánh baseline với cặp true/false hoặc phép thử phù hợp |
| Path traversal | Tham số chọn file, download, template | Có thể thoát thư mục dự kiến và đọc file | Đọc một file lab có nội dung nhận biết được |
| LFI → thực thi | File được include bởi runtime | Đọc được file + nội dung được kiểm soát + được diễn giải thành code | Chứng minh từng điều kiện; đọc được log chưa đủ |
| RFI | Include nhận URL bên ngoài | Runtime/config cho phép, đích có đường kết nối ra | Kiểm chứng tải file và hành vi include trong lab |
| Upload | Chức năng nhận file | Nơi lưu, đổi tên, quyền truy cập và handler thực thi | Upload file đánh dấu vô hại, tìm URL, kiểm tra cách xử lý |
| Command injection | Input ảnh hưởng lệnh hệ điều hành | OS, shell, quote, separator và kiểu output | Lệnh nhận diện nhỏ như `id` hoặc `whoami` |
| XSS | Input đi vào ngữ cảnh browser có thể thực thi | Context, encoding, sink, tương tác và quyền người xem | PoC vô hại; chứng minh execution thay vì chỉ reflection |
| Credential | Config/backup/vault/hash/tài khoản được cấp | Đúng identity, local hay domain, đúng dịch vụ | Thử cặp có căn cứ; phân biệt auth thành công với quyền thực thi |

**SQLi theo cách đọc phản hồi:** error-based tận dụng thông báo DB; UNION-based cần số cột/kiểu tương thích và cột hiển thị; boolean-based cần cặp điều kiện đối chứng; time-based cần lặp lại so với độ trễ nền. Một lần HTTP 500 hoặc một lần phản hồi chậm chưa xác nhận SQLi.

## CVE · quy trình đọc exploit trước khi chạy

```bash
searchsploit '<PRODUCT> <VERSION>'
searchsploit -x <EDB_ID>
searchsploit -m <EDB_ID>
```

Kiểm tra: exploit yêu cầu đăng nhập không; có hard-code IP/path không; chạy code gì trên máy học viên; tạo/xóa file gì trên đích; payload dành cho OS/architecture nào. Lưu URL và thay đổi cần thiết để tái hiện. Đừng coi tên CVE hoặc một banner là kết luận.

## Database · kiểm tra quyền của phiên hiện tại

MSSQL — chạy trong SQL client đã đăng nhập:

```sql
SELECT @@VERSION;
SELECT SYSTEM_USER, USER_NAME(), ORIGINAL_LOGIN();
SELECT IS_SRVROLEMEMBER('sysadmin');
SELECT name FROM sys.databases WHERE HAS_DBACCESS(name) = 1;
SELECT * FROM fn_my_permissions(NULL, 'SERVER');

SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE';

SELECT name, data_source, is_rpc_out_enabled
FROM sys.servers WHERE is_linked = 1;
```

MySQL — đọc metadata trước khi chọn dữ liệu cần thiết:

```sql
SELECT VERSION(), USER(), CURRENT_USER();
SHOW DATABASES;
SHOW GRANTS;
```

**MSSQL → OS:** `xp_cmdshell` cần quyền/cấu hình phù hợp; context có thể là service account hoặc proxy account. Nó không mặc định cho SYSTEM. Linked server là một ranh giới quyền khác; kiểm tra login mapping và RPC Out thay vì suy từ quyền trên server đầu. [Microsoft · xp\_cmdshell](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/xp-cmdshell-transact-sql)

**Credential và hash:** nhận diện định dạng trước khi chọn công cụ; crack offline khác password guessing online. Password reuse chỉ thử có chọn lọc trong lab; xem lockout policy trước. Trong tài liệu chỉ ghi **nguồn phát hiện, loại credential và phạm vi quyền**, không ghi mật khẩu, hash hay private key.

Nguồn nền: [Module 3 · Web attacks](https://app.notion.com/p/a8e1f25bebdd4c69ba8d1c050213af9a), [Module 4 · SQLi](https://app.notion.com/p/bb6f10f7250e4c528a89e2e6606178ca), cùng các ví dụ trong PEN-200 và Resource. Phân biệt file read với thực thi được đối chiếu thêm với [PortSwigger · Path traversal](https://portswigger.net/web-security/file-path-traversal).

---

[← 02 · Web enumeration](02-web-enumeration.md) · [04 · Shell & file →](04-shell-file-transfer.md)
