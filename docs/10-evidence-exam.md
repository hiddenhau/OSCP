# 10 · Bằng chứng, ôn thi và cách ghi note

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

**Mẫu note gọn cho từng máy:**

Có thể sao chép [mẫu đầy đủ](../templates/host-notes.md).

```txt
Máy / IP / hostname / vai trò:
Dịch vụ + đầu mối:
Danh tính hiện tại + mức quyền:
Giả thuyết → điều kiện → phép thử → kết quả:
Đường vào → leo quyền → pivot/lateral:
File/ảnh bằng chứng và đường dẫn lưu:
Thay đổi đã làm + cách hoàn nguyên:
Đã loại trừ:
Bước tiếp theo:
```

**Khi hoàn thành một đường đi:** giữ request/lệnh thiết yếu, output chứng minh và lý do chuyển bước. Note cần giúp tái hiện; log terminal dài chỉ là tài liệu hỗ trợ. Trong repository lưu bản đã loại bí mật; dữ liệu nhạy cảm nằm trong nơi lưu trữ được phép riêng.

> **Quy chế thi — đã đối chiếu 2026-11-29.** OffSec cấm SQLmap, mass vulnerability scanner, công cụ thương mại và dùng AI chatbot trong kỳ thi; các module Metasploit/Meterpreter chịu giới hạn một máy và các ngoại lệ trong guide. Proof cần đọc từ vị trí gốc bằng interactive shell, có ảnh kèm IP và nộp vào control panel. Đọc lại [OSCP+ Exam Guide](https://help.offsec.com/hc/en-us/articles/360040165632-OSCP-Exam-Guide) theo ngày thi; trang này không cố định thang điểm.

**Thứ tự ôn đề xuất:** 01–03 → 04 → 05/06 → 07 → 08 → hoàn thành một lab và viết lại theo mục 10. Đây là gợi ý tổ chức kiến thức, không phải lịch học đã lên cho bạn.

Stack buffer overflow, bypass WAF, RCE Electron, AD CS và persistence được giữ ở **nguồn mở rộng** khi cần. Không dùng tên một chương trong note cũ để suy ra phạm vi thi hiện hành.

---

[← 09 · Khi bị kẹt](09-troubleshooting.md) · [11 · Nguồn và các quyết định biên tập →](11-sources.md)
