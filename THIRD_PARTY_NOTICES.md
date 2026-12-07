# Thành phần bên thứ ba

Ultimate Media Studio dùng giấy phép phi thương mại, chia sẻ tương tự (xem `LICENSE`) và dùng các thành phần dưới đây. Mỗi thành phần giữ giấy phép riêng của nó; giấy phép của Ultimate Media Studio không áp dụng cho chúng.

| Thành phần | Giấy phép | Cách dùng |
|---|---|---|
| Python | PSF License | Trình thông dịch đóng gói trong bản cài |
| PySide6 / Qt 6 | LGPL v3 | Giao diện. Các DLL Qt nằm riêng trong thư mục `_internal`, người dùng có thể thay bằng bản Qt/PySide6 tương thích khác |
| yt-dlp | Unlicense (public domain) | Phân tích và tải video |
| psutil | BSD 3-Clause | Thông số CPU/RAM |
| requests | Apache 2.0 | Tải thumbnail, kiểm tra và tải bản cập nhật |
| PyInstaller | GPL v2 kèm ngoại lệ bootloader | Công cụ đóng gói EXE; ngoại lệ cho phép phân phối bản build với giấy phép bất kỳ |
| Inno Setup | Inno Setup License | Công cụ tạo bộ cài đặt |
| FFmpeg / FFprobe | GPL v3 (bản build "full" của gyan.dev) | Chương trình riêng trong thư mục `ffmpeg\bin`, ứng dụng gọi qua dòng lệnh |

## FFmpeg

Bộ cài đặt kèm `ffmpeg.exe` và `ffprobe.exe` bản **9.1-full_build** của www.gyan.dev, theo giấy phép **GNU GPL v3**. Văn bản giấy phép và thông tin bản build nằm trong thư mục `ffmpeg` của nơi cài đặt (`LICENSE`, `README.txt`).

Mã nguồn tương ứng:
- FFmpeg: https://github.com/FFmpeg/FFmpeg/commit/74e4393595 (và https://ffmpeg.org/download.html)
- Cấu hình build và các thư viện đi kèm: https://www.gyan.dev/ffmpeg/builds/

Ứng dụng chỉ chạy FFmpeg như một chương trình độc lập, không liên kết mã với nó. Bạn có thể thay `ffmpeg.exe` / `ffprobe.exe` bằng bản khác, hoặc chỉ định đường dẫn trong Cài đặt → Hệ thống.
