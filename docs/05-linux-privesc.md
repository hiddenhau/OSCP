# 05 · Linux privilege escalation — tìm quyền kiểm soát cụ thể

[Mục lục](../README.md) · [Quy ước](../README.md#quy-ước)

**Bắt đầu bằng bốn câu:** tôi là ai; thuộc nhóm nào; máy đang chạy gì; thành phần nào chạy quyền cao hơn mà tôi tác động được?

| Hướng | Điều kiện đáng theo đuổi | Cần xác nhận |
| --- | --- | --- |
| Credential/config | Tài khoản khác có quyền cao hơn hoặc truy cập thêm | Identity, phạm vi, khả năng dùng credential |
| sudo | Lệnh được phép hoặc cấu hình liên quan có thể bị lạm dụng | Run-as user, đối số, env, phiên bản, yêu cầu password |
| SUID/SGID | Binary có hành vi hữu ích với effective identity cao hơn | Owner, bit quyền, binary thật, mount option |
| Capabilities | Executable có capability có thể tác động tài nguyên đặc quyền | Capability cụ thể, effective set và hành vi chương trình |
| Cron/systemd/job | Job đặc quyền dùng script, config hoặc path có thể sửa | Ai chạy, khi nào, thứ gì mình ghi được |
| Nhóm đặc quyền | Nhóm cho quyền với service, device, socket hoặc file nhạy cảm | Quyền thực tế; tên nhóm chưa đủ |
| NFS | Export/mount cho quyền ghi hoặc UID mapping nguy hiểm | Export áp dụng cho client nào, root\_squash, nosuid/noexec |
| Kernel/application exploit | Version/config khớp và đã loại trừ đường đơn giản | Bản vá, architecture, khả năng làm hỏng lab |

## Lệnh nền · identity, filesystem, job và mạng

```bash
id
hostname
uname -a
cat /etc/os-release
sudo -l

ps aux
ss -lntup
ip -br addr
ip route
findmnt
cat /etc/fstab

ls -la /etc/cron*
cat /etc/crontab
systemctl list-timers --all

find / -type f -perm -4000 2>/dev/null
getcap -r / 2>/dev/null
```

Sau đó **thu hẹp theo đầu mối**: thư mục app, script vận hành, config, backup, history và dịch vụ chỉ nghe [localhost](http://localhost). Đối chiếu LinPEAS với output thủ công; màu cảnh báo không phải bằng chứng khai thác.

**Bẫy trong ghi chú gốc:** `/tmp` không luôn có `noexec`; kiểm tra mount thực tế. Tên tùy chọn là `nosuid`. NFS cho ghi không tự động đồng nghĩa leo root; cần hiểu UID mapping và nơi file được dùng. [Linux · exports(5)](https://man7.org/linux/man-pages/man5/exports.5.html)

**Đầu ra:** một câu như “job chạy bằng root gọi script X; user hiện tại sửa được X; job thực sự kích hoạt vào Y”. Viết được câu này trước khi thay file.

Nguồn nền: [Module 7 · Linux PE](https://app.notion.com/p/240cc86e4b6a4123ab953f67abd5c62d), Flow · Linux và Resource · Linux Priv.

---

[← 04 · Shell & file](04-shell-file-transfer.md) · [06 · Windows privilege escalation →](06-windows-privesc.md)
