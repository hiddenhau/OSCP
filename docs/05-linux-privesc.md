# 05 · Linux privilege escalation — user, file, job và execution context

[Mục lục](../README.md) · [Credential](13-passwords-credentials.md)

## Tra cứu nhanh

- [1. Identity, user/group, OS và môi trường](#1-identity-usergroup-os-và-môi-trường)
- [2. Process, mạng, phần mềm và file](#2-process-mạng-phần-mềm-và-file)
- [3. Permissions, owner và mount](#3-permissions-owner-và-mount)
- [4. sudo: đọc rule trước khi chọn GTFOBins](#4-sudo-đọc-rule-trước-khi-chọn-gtfobins)
- [5. SUID/SGID và custom binary](#5-suidsgid-và-custom-binary)
- [6. Cron, systemd timer và job ngắn](#6-cron-systemd-timer-và-job-ngắn)
- [7. File capabilities](#7-file-capabilities)
- [8. NFS và shared filesystem](#8-nfs-và-shared-filesystem)
- [9. Kernel/application exploit và kiểm chứng kết quả](#9-kernelapplication-exploit-và-kiểm-chứng-kết-quả)

**Thứ tự:** identity/groups → sudo → app/config/credential → job/service → SUID/capability → mount/NFS → ứng dụng/kernel theo version. Mỗi phát hiện cần một quyền kiểm soát và một trigger thật.

## 1. Identity, user/group, OS và môi trường

```bash
id
whoami
hostname
uname -a
cat /etc/os-release
getent passwd
getent group
sudo -l
printf '%s\n' "$PATH"
env
umask
```

Phân biệt real/effective UID, group membership và user của process. `env` có thể chứa bí mật. Group như docker/lxd/disk/backup chỉ là đầu mối; kiểm tra socket/device/config và phạm vi của quyền đó.

## 2. Process, mạng, phần mềm và file

```bash
ps auxww
ss -lntup
ip -br addr
ip route
ls -la /home /opt /srv /var/www
find /home /opt /srv /var/www -maxdepth 3 -type f \
  \( -name '*.conf' -o -name '*.ini' -o -name '*.env' -o -name '*.bak' -o -name '*.kdbx' \) 2>/dev/null

# Khi đã chọn thư mục ứng dụng có căn cứ
rg -n -i 'password|passwd|secret|token|connection' /path/to/app
```

Tìm backup, config, history, script triển khai, service localhost và app có version cụ thể. Không coi mọi chuỗi “private key” trong thư viện test fixture là key đang dùng. Sau khi lên quyền phải xem lại dữ liệu bị từ chối trước đó.

## 3. Permissions, owner và mount

```bash
stat /path/to/candidate
namei -l /path/to/candidate
getfacl /path/to/candidate
findmnt
findmnt -T /path/to/candidate
cat /etc/fstab

# Thu hẹp vào thư mục liên quan trước
find /opt /srv /var/www -writable -type f 2>/dev/null
```

Cần quyền traverse trên các parent directory. Quyền ghi file khác quyền thay file bằng rename/unlink ở parent. ACL, sticky bit, immutable flag và mount options có thể thay kết luận từ `ls -l`.

`nosuid` làm kernel không tôn trọng set-ID/file capability tương ứng khi thực thi trên mount đó; `noexec` hạn chế thực thi trực tiếp, không chứng minh nội dung không thể được interpreter đọc. `/tmp` không luôn noexec. Không sửa fstab hoặc remount để tự tạo đường khai thác.

## 4. sudo: đọc rule trước khi chọn GTFOBins

```bash
sudo -l
sudo -V
command -v find
ls -l /usr/bin/find
```

Ghi rõ run-as user/group, absolute command, arguments, NOPASSWD, SETENV và restrictions. Không mặc định `sudo binary` được phép với mọi đối số. Đối chiếu đúng binary và loại quyền trên [GTFOBins](https://gtfobins.github.io/).

Ví dụ proof chỉ khi rule lab thật sự cho phép `/usr/bin/find` với các đối số này:

```bash
sudo /usr/bin/find . -maxdepth 0 -exec /usr/bin/id \; -quit
```

Không có password không đồng nghĩa được sudo; NOPASSWD và quyền được cấu hình mới quyết định. Khi fail, đọc lỗi rule/TTY/password thay vì đổi payload mù.

## 5. SUID/SGID và custom binary

```bash
find / -type f -perm -4000 2>/dev/null
find / -type f -perm -2000 2>/dev/null

CANDIDATE='/path/to/candidate'
ls -l "$CANDIDATE"
file "$CANDIDATE"
strings "$CANDIDATE"
readelf -d "$CANDIDATE"
objdump -p "$CANDIDATE"
```

- SUID thực thi với effective UID của owner khi điều kiện kernel/mount cho phép; owner không luôn root.
- Kernel Linux không áp dụng SUID như executable ELF cho shell script thông thường.
- Với custom binary, tìm command gọi không dùng absolute path, config/plugin/library có thể sửa, input parser và cách program xử lý UID.
- PATH hijack cần binary đặc quyền thật sự lookup tên qua PATH và còn giữ quyền khi chạy child. PATH của phiên hiện tại có thể khác job/service.
- Ưu tiên `readelf/objdump` cho phân tích dependency tĩnh; không dùng `ldd` hoặc `ltrace` như phép đọc vô hại với binary không tin cậy.

## 6. Cron, systemd timer và job ngắn

```bash
cat /etc/crontab
ls -la /etc/cron*
crontab -l
systemctl list-timers --all
systemctl list-unit-files --type=service
systemctl cat LAB_SERVICE.service

# Nếu có pspy đúng kiến trúc và lab cho phép
./pspy64 -h
./pspy64
```

Với mỗi job: ai chạy, tần suất/trigger, working directory, environment/PATH, executable/script/config và file input. Dùng `pspy` để quan sát process ngắn không thấy trong `ps aux`; output snapshot không phải inventory hoàn hảo. [pspy](https://github.com/DominicBreuker/pspy)

```bash
# Kiểm tra toàn chuỗi, không chỉ script đầu
namei -l /path/to/job.sh
stat /path/to/job.sh
sed -n '1,180p' /path/to/job.sh
```

Thay script/PATH của job là thay đổi có tác động. Giữ bản gốc, dùng proof tối thiểu, chờ đúng trigger và hoàn nguyên. Không dùng PATH của interactive shell để kết luận PATH trong crontab.

## 7. File capabilities

```bash
getcap -r / 2>/dev/null
getcap /path/to/candidate
findmnt -T /path/to/candidate
```

| Capability | Hướng kiểm tra |
| --- | --- |
| cap_setuid | Chương trình có thể thay UID; phải xem effective set và program behavior |
| cap_dac_read_search / cap_dac_override | Khả năng đọc/traverse hoặc bỏ qua DAC trong điều kiện tương ứng |
| cap_sys_admin | Quyền rộng, phụ thuộc namespace và operation cụ thể |
| cap_sys_ptrace | Process access theo điều kiện kernel/context |

`getcap` cho đầu mối, không tự biến binary thành root shell. Phân biệt permitted/effective/inheritable và kiểm tra chương trình có thực sự dùng quyền không.

## 8. NFS và shared filesystem

```bash
TARGET='192.0.2.10'
showmount -e "$TARGET"
cat /etc/exports
cat /etc/fstab
findmnt -t nfs,nfs4
```

`/etc/exports` chỉ có ý nghĩa trên máy export hoặc khi đọc được config đó; target có thể chỉ là một **client** mount share từ server khác.

Trên máy học viên được phép mount, bắt đầu read-only:

```bash
sudo mkdir -p /mnt/oscp-nfs
sudo mount -t nfs -o ro "$TARGET:/shared" /mnt/oscp-nfs
ls -lan /mnt/oscp-nfs
sudo umount /mnt/oscp-nfs
```

Để lập một chuỗi PE, kiểm tra export đúng client, rw/ro, root_squash/no_root_squash, numeric UID/GID, ownership, mount nosuid/noexec và cách target dùng file. Một file trông owner root hoặc một export writable riêng lẻ chưa chứng minh chuỗi leo root. [exports(5)](https://man7.org/linux/man-pages/man5/exports.5.html)

## 9. Kernel/application exploit và kiểm chứng kết quả

Chỉ theo đuổi khi product/build/patch/architecture/config khớp. Không lấy `uname` để kết luận chắc vulnerable; distro có thể backport bản vá. Kernel exploit có thể làm hỏng phiên hoặc máy lab, cần đọc code và phạm vi tác động.

```bash
id
whoami
hostname
ip -br addr
```

Xác nhận identity mới và tài nguyên mới đọc được; giữ bằng chứng và hoàn nguyên. LinPEAS hỗ trợ finding discovery, không thay kiểm chứng từng quyền.

Nguồn: [Module 7](https://app.notion.com/p/240cc86e4b6a4123ab953f67abd5c62d), [Flow · Linux](https://app.notion.com/p/3aefc7553bcc80b2b828d6b5d6edfd1b), [Resource · Linux Priv](https://app.notion.com/p/38ffc7553bcc801f8c3cd93231135ebc). Sửa lỗi `/etc/contab` → `/etc/crontab`; `nosetuid` → `nosuid`; bỏ giả định `/tmp` luôn noexec.

[← 04 · Shell & file](04-shell-file-transfer.md) · [06 · Windows PE →](06-windows-privesc.md)
