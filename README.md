# Ultimate Media Studio — Tải về

Ứng dụng Windows để tải video/âm thanh (YouTube, Facebook, TikTok…), chuyển đổi định dạng, nén video và cắt video (theo thời lượng hoặc đoạn nổi bật).

## ⬇ Tải bản mới nhất

👉 **[Trang tải bản mới nhất](../../releases/latest)** → tải file `UltimateMediaStudio-Setup-<phiên bản>.exe` (phần *Assets*).

## Cài đặt

1. Chạy file `UltimateMediaStudio-Setup-….exe` vừa tải.
2. Nếu Windows hiện **"Windows protected your PC"** (bộ cài chưa được ký số): bấm **More info** → **Run anyway**.
3. Làm theo hướng dẫn. Không cần quyền Administrator; bộ cài đã kèm sẵn FFmpeg, không cần cài thêm gì.

Yêu cầu: Windows 10/11 64-bit.

## Cập nhật

Khi có bản mới, ứng dụng hiện thông báo phía trên cửa sổ:
- **Cập nhật ngay** — ứng dụng tự tải (có kiểm tra SHA-256), đóng lại, cài bản mới và mở lại.
- **✕** — để sau, nhắc lại ở lần mở tiếp theo. **Bỏ qua bản này** — không nhắc lại bản đó.

Không cập nhật thì bản đang dùng vẫn chạy bình thường. Cài đặt, lịch sử và hàng đợi được giữ nguyên khi cập nhật.

## Gỡ cài đặt

**Settings → Apps → Installed apps → Ultimate Media Studio → Uninstall**. Dữ liệu người dùng (`%LOCALAPPDATA%\UltimateMediaStudio`) và các file đã tải (thư mục Videos/Music) được giữ lại; xóa tay nếu không cần.

## Kiểm tra file tải về (không bắt buộc)

Mỗi bản phát hành kèm file `.sha256`. Trong PowerShell:
```powershell
Get-FileHash .\UltimateMediaStudio-Setup-1.0.0.exe -Algorithm SHA256
```
So kết quả với nội dung file `.sha256`.

## Giấy phép

Phi thương mại, chia sẻ tương tự: được dùng, học và sửa; **không được bán** hay đưa vào sản phẩm/dịch vụ thu phí. Xem [LICENSE](LICENSE). Các thành phần bên thứ ba (FFmpeg — GPL v3, Qt — LGPL v3, yt-dlp…) giữ giấy phép riêng: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Chỉ tải nội dung bạn có quyền truy cập và lưu trữ.
