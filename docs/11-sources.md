# 11 · Nguồn và các quyết định biên tập

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

Bản Markdown được chuyển từ bản tổng hợp Notion ngày **2026-11-29**, giữ nội dung phương pháp và lệnh mẫu; thay các thành phần riêng của Notion bằng heading, bảng và liên kết tương đối.

| Nguồn gốc | Vai trò trong bản hợp nhất |
| --- | --- |
| [PEN-200 IPMAC 2026](https://app.notion.com/p/351fc7553bcc802dbf7fd6f62274ee99) | Kiến thức theo module; điều kiện leo quyền; bài học từ log lab |
| [Flow 2026 OSCP](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b) | Trục workflow, câu hỏi enumeration, vòng lặp sau khi có quyền |
| [OSCP-2026-Resource](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc) | Cheatsheet lớp, nhóm bài học web/Windows/Linux/pivot và tài nguyên |

Bản rà soát mở rộng phục hồi các nhánh bị rút gọn và bổ sung lệnh kiểm tra; xem [coverage map và danh sách sửa lỗi](12-source-audit.md). Các phần command được bổ sung từ tham chiếu primary được phân biệt với nội dung ghi chú lớp.

**Đã hợp nhất:** checklist trùng giữa ba nguồn; AD workstation/server/DC dùng một vòng lặp; file transfer/shell và tunneling gom theo nhu cầu.

**Đã bỏ khỏi bản tra cứu:** log lặp, banner/output dài, mục trống, “New page”, prompt tạo video, thông tin hành chính lớp, file `file://` chỉ tồn tại trên máy giảng viên, credential/hash/key và tài khoản/IP cụ thể của từng bài. Bản gốc vẫn là nơi đối chiếu chi tiết lab.

**Đã chỉnh cách diễn đạt:** XSS phụ thuộc context/encoding/sink; LFI không tự động RCE; unquoted path cần thêm quyền ghi và trigger; quyền DB không mặc định SYSTEM; file writable không tự động leo quyền; mount option phải đọc thực tế. Các bước tắt AV/firewall hay tạo tài khoản persistence không đưa thành bước mặc định của workflow.

## Tài nguyên mở rộng còn hữu ích

- Slide web: [Common Web Attack](https://gamma.app/docs/Chapter-4-Common-Web-Atack-nj5muhahme7n4dd), [Path traversal](https://gamma.app/docs/Chapter-4-Path-traversal-f1v1mupllsoy8zx), [File Inclusion](https://gamma.app/docs/File-Inclusion-wx5nkoj3co67rgc), [File Upload](https://gamma.app/docs/File-Upload-4ep2sauaufynyci).
- Thực hành pivot được liên kết trong nguồn: [Tunneling-Pivot-Chisel](https://github.com/minhbao15677/Tunneling-Pivot-Chisel).
- Minh họa chuyển động của lớp: [Diagram-animation](https://github.com/minhbao15677/Diagram-animation).
- Nguồn kỹ thuật để đào sâu: [PortSwigger Web Security Academy](https://portswigger.net/web-security), [Nmap Reference](https://nmap.org/book/man.html), [Chisel](https://github.com/jpillora/chisel), [Ligolo-ng](https://docs.ligolo.ng/).

Các link slide/repository này được giữ để tra lại từ nguồn; chưa rà soát toàn bộ nội dung bên ngoài hay chạy lab Docker.

**Phạm vi rà soát:** ba trang chính, các nhánh workflow/cheatsheet và các module liên quan được mở qua trình duyệt; tài liệu kỹ thuật chính thức được dùng để kiểm tra những điểm quan trọng. Không phải bản sao lưu toàn bộ subpage, slide hay video. Một số module chỉ có tiêu đề hoặc mục chờ bổ sung nên không được coi là kiến thức đã có.

**Trạng thái:** bản biên tập dùng để học và tra cứu đã hoàn thành; xác nhận thực nghiệm các mẫu lệnh còn phụ thuộc phiên bản và lab. Khi có kết quả thực hành, cập nhật đúng file chủ đề trong repository và ghi lại phiên bản công cụ đã thử.

---

[← 10 · Bằng chứng, ôn thi và cách ghi note](10-evidence-exam.md) · [12 · Đối chiếu nguồn →](12-source-audit.md)
