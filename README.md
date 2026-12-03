# Auto CapCut - bản cài đặt chính thức

Repo này chỉ chứa **file cài đặt** (không chứa mã nguồn).

## Tải bản mới nhất

**v3.8.2** - 2026-12-03 · Windows 10/11 64-bit

- [Tải trực tiếp AutoCapCut-Setup-3.8.2.exe](https://github.com/Diadz27/autocapcut-releases/releases/latest/download/AutoCapCut-Setup-3.8.2.exe) (89,0 MB)
- [Trang Releases (tất cả phiên bản)](https://github.com/Diadz27/autocapcut-releases/releases)

> Đường dẫn `/releases/latest/download/...` **tự trỏ về bản mới nhất** khi có bản mới.

## Có gì mới ở 3.8.2

- **Review Phim — Khôi phục Gemini (viết lời bình) cạnh DeepSeek**:
  - Chọn `Gemini (viết lời bình)` ngay cạnh `DeepSeek` ở nguồn AI Review Phim, dùng chung `Gemini API Key` đã lưu mã hoá cục bộ bằng Windows DPAPI trong Cài đặt, có nút Huỷ khi đang chạy và giữ nguyên lời bình bạn đã sửa khi gặp lỗi mạng, hết hạn mức hoặc đổi nhà cung cấp.
- **Review Phim — Giữ đủ mở đầu, thân và đoạn kết trên phim dài**:
  - Khi chọn mục tiêu nén ngắn (`1 phút`, `3 phút`, `Theo lời bình`) trên phụ đề phim dài, lời bình giữ neo phần kết bám theo phụ đề gốc (không tự bịa), phát hiện phản hồi bị cắt giữa JSON để tự nối phần đuôi và báo rõ khoảng phút còn thiếu thay vì báo đủ giả.
  - Nút chèn thêm đoạn kết trong Review Phim lấy đúng cảnh phần cuối của phụ đề/phim thay vì lặp lại cảnh cũ hoặc tua về đầu phim.
- **Phụ đề & khung dọc 9:16 — Không bẻ ký tự và không tách thêm giọng đọc**:
  - Sửa lỗi rớt 1 ký tự xuống dòng hoặc cắt đôi tên riêng ở khung dọc 9:16, giữ dấu xuống dòng bên trong cùng 1 câu phụ đề để không chia thêm đoạn giọng đọc, và bổ sung cơ chế watchdog tránh treo Whisper/FFmpeg.

## Kiểm tra file đã tải (khuyến nghị 1 lần)

Mở PowerShell tại thư mục chứa file và chạy:

```powershell
Get-FileHash .\AutoCapCut-Setup-3.8.2.exe -Algorithm SHA256
```

Kết quả phải là:

```
8ff2ead736bdd0ea4a6104edb8ecb46a664388f845d6bbea0ef984aec3b381ab
```

Mã SHA256 của mỗi phiên bản nằm trong file `checksums.txt` đi kèm release.

## Nếu Windows báo "Windows đã bảo vệ PC của bạn"?

Bấm **Thông tin khác → Chạy dù sao**.

Lý do: file cài đặt **chưa được ký chứng chỉ số** (Authenticode) nên Windows cảnh báo với mọi file mới của tác giả chưa ký. Đây không phải virus - hãy kiểm tra SHA256 ở trên nếu cần xác nhận.

## Bản trong release

| Tệp | Dùng để |
|---|---|
| `AutoCapCut-Setup-<phiên bản>.exe` | file cài đặt |
| `latest.yml` | tệp feed cho cơ chế tự cập nhật (electron-updater) |
| `checksums.txt` | mã SHA256/SHA512 để kiểm tra file |
| `release-manifest.json` | thông tin bản phát hành và mã kiểm chứng toàn vẹn |

## Dùng thử 2 giờ

Mở app, tại màn đăng nhập bấm **Dùng thử 2 giờ**. App tự tạo tài khoản dùng thử cho máy này và mở toàn bộ tính năng trong 2 giờ. Mỗi máy chỉ dùng thử 1 lần; hết 2 giờ app tự đăng xuất.

## Tự cập nhật

App tự kiểm tra bản mới mỗi lần mở (~10 giây), hoặc bấm thủ công **Cài đặt → Kiểm tra cập nhật**. Bản tải về được giữ lại trong `%APPDATA%\auto-capcut\updates-backup` để khôi phục.
