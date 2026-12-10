# Auto CapCut - bản cài đặt chính thức

Repo này chỉ chứa **file cài đặt** (không chứa mã nguồn).

## Tải bản mới nhất

**v3.8.3** - 2026-12-06 · Windows 10/11 64-bit & macOS Apple Silicon (arm64)

### Windows (64-bit)
- [Tải trực tiếp AutoCapCut-Setup-3.8.3.exe](https://github.com/Diadz27/autocapcut-releases/releases/latest/download/AutoCapCut-Setup-3.8.3.exe) (89,2 MB)

### macOS Apple Silicon (M1/M2/M3/M4 — arm64)
- [Tải trực tiếp AutoCapCut-3.8.3-arm64.dmg](https://github.com/Diadz27/autocapcut-releases/releases/latest/download/AutoCapCut-3.8.3-arm64.dmg) (137,1 MB)
- [Hướng dẫn cài đặt & mở app lần đầu trên macOS](https://github.com/Diadz27/autocapcut-releases/releases/latest/download/HUONG-DAN-CAI-DAT-MAC.txt)

- [Trang Releases (tất cả phiên bản)](https://github.com/Diadz27/autocapcut-releases/releases)

> Đường dẫn `/releases/latest/download/...` **tự trỏ về bản mới nhất** khi có bản mới.

## Có gì mới ở 3.8.3

- **Review Phim — Viết bù nhiều đoạn thiếu & phục hồi sau lỗi**:
  - Ghi nhớ trạng thái từng khoảng thời gian khi AI dừng giữa chừng hoặc gặp lỗi mạng/hạn mức, hỗ trợ viết bù riêng từng đoạn còn thiếu kể cả khi phía sau đã có lời bình, chèn đúng thứ tự thời gian, giữ nguyên các câu đã sửa tay và tiếp tục phần còn thiếu sau khi đóng/mở lại project.
- **Review Phim — Giọng ngoài, mục tiêu thời lượng & hoàn tác**:
  - Hiển thị dự báo Trước dán / Sau dán khi dán lời bình ngoài, xem trước danh sách câu giữ/bỏ khi co lời bình theo mục tiêu và hoàn tác mà vẫn giữ nguyên câu sửa tay.
  - Cảnh báo rõ khi file giọng ngoài lệch thời lượng mục tiêu (ví dụ 12 phút vs 10 phút) mà vẫn giữ nguyên 100% file gốc, đồng thời sửa lỗi dính track cũ để ưu tiên lời bình trong tool khi vừa soạn kịch bản.
- **Review Phim — Xuất MP4 chỉ hình (giữ hoặc ẩn phụ đề)**:
  - Xuất trực tiếp video MP4 không có luồng âm thanh (tùy chọn giữ hoặc ẩn phụ đề) theo đúng thứ tự cảnh mà không làm thay đổi project CapCut nguồn trên đĩa.
- **Hỗ trợ macOS Apple Silicon (arm64)**:
  - Bổ sung bộ cài `.dmg`, gói tự động cập nhật `.zip` + `latest-mac.yml` và hướng dẫn vượt Gatekeeper 1-click.

## Kiểm tra file đã tải (khuyến nghị 1 lần)

### Windows (PowerShell)
```powershell
Get-FileHash .\AutoCapCut-Setup-3.8.3.exe -Algorithm SHA256
```
Kết quả phải là:
```
b204af40a13d8b9eea268fcf9acf68c7e3dced3829247f4defa0d9655f28e3f1
```

### macOS (Terminal)
```bash
shasum -a 256 ~/Downloads/AutoCapCut-3.8.3-arm64.dmg
```
Kết quả phải là:
```
89fa6104a4a4233a2fbcfc87d4ee62e4ac45c1b0d6679daba2e896f5b6d14cbd
```

Mã SHA256 của mỗi phiên bản nằm trong file `checksums.txt` (Windows) và `checksums-mac.txt` (macOS) đi kèm release.

## Nếu hệ điều hành cảnh báo khi mở lần đầu?

- **Windows ("Windows đã bảo vệ PC của bạn"):** Bấm **Thông tin khác → Chạy dù sao**.
- **macOS ("App is damaged" / "Unidentified Developer"):** Kéo `Auto CapCut.app` vào `Applications`, sau đó click đúp file **`Mở App Lần Đầu (Fix Lỗi Gatekeeper).command`** ngay trong cửa sổ `.dmg` (hoặc chuột phải `Auto CapCut.app` → **Open**).

Lý do: bộ cài chưa ký chứng chỉ thương mại (Authenticode / Apple Developer ID) nên hệ điều hành cảnh báo mặc định. Hãy đối chiếu SHA256 ở trên để xác nhận toàn vẹn tệp.

## Bản trong release

| Tệp | Dùng để |
|---|---|
| `AutoCapCut-Setup-<phiên bản>.exe` | file cài đặt Windows 64-bit |
| `latest.yml` | tệp feed tự cập nhật Windows (electron-updater) |
| `checksums.txt` | mã SHA256/SHA512 kiểm tra bản Windows |
| `release-manifest.json` | thông tin bản phát hành và mã kiểm chứng toàn vẹn |
| `AutoCapCut-<phiên bản>-arm64.dmg` | file cài đặt macOS Apple Silicon (kéo vào Applications) |
| `AutoCapCut-<phiên bản>-arm64-mac.zip` | gói tự cập nhật macOS (electron-updater) |
| `latest-mac.yml` | tệp feed tự cập nhật macOS (electron-updater) |
| `checksums-mac.txt` | mã SHA256 kiểm tra bản macOS |
| `HUONG-DAN-CAI-DAT-MAC.txt` | hướng dẫn cài đặt & cấp quyền Accessibility trên macOS |

## Dùng thử 2 giờ

Mở app, tại màn đăng nhập bấm **Dùng thử 2 giờ**. App tự tạo tài khoản dùng thử cho máy này và mở toàn bộ tính năng trong 2 giờ. Mỗi máy chỉ dùng thử 1 lần; hết 2 giờ app tự đăng xuất.

## Tự cập nhật

App tự kiểm tra bản mới mỗi lần mở (~10 giây), hoặc bấm thủ công **Cài đặt → Kiểm tra cập nhật**. Bản tải về được giữ lại trong `%APPDATA%\auto-capcut\updates-backup` (Windows) để khôi phục.
