# Tái tục Bảo hiểm

**Mở app:** https://nhatgiang2004.github.io/baohiem/

> ⚠️ **Không thay `index.html` ở thư mục gốc bằng mã nguồn.** `index.html` gốc là trang mở app (GitHub Pages dùng làm trang chủ). Mã nguồn để dán vào Apps Script luôn nằm trong **`src/`** (`src/Index.html`, `src/Code.gs`), được cập nhật mỗi lần sửa app.

**Lấy mã nguồn để dán vào Apps Script:** https://nhatgiang2004.github.io/baohiem/ma-nguon.html

| File | Vai trò |
|---|---|
| `index.html`, `app.html` | Trang mở app (app.html là bản dự phòng, giống hệt): màn chờ, rồi nhúng app Google Apps Script (biến `APP_URL`). Hỗ trợ cài lên điện thoại |
| `manifest.json`, `sw.js`, `icon/` | Cài app lên màn hình chính (tên, biểu tượng) |
| `version.json` | Số phiên bản mới nhất: app của Quản trị đọc để hiện "Có phiên bản mới" |
| `ma-nguon.html` | Trang sao chép Code.gs / Index bản mới nhất (kèm có gì mới) |
| `src/Code.gs` | Dán vào file **Code.gs** trong Apps Script |
| `src/Index.html` | Dán vào file HTML tên **Index** trong Apps Script |
| `src/HUONG-DAN-CAI-DAT.md` | Cài đặt, triển khai, phân quyền, nhập DS tái tục, DANHMUC, phân giao |

App chạy trong Google Apps Script (đọc/ghi Google Sheet), nên `src/` không tự chạy trên GitHub.

## Cập nhật app
Dán `src/Code.gs` và `src/Index.html` vào Apps Script → **Triển khai → Quản lý triển khai → ✏️ → Phiên bản mới → Triển khai**. Link giữ nguyên nên `index.html` không cần sửa. Nếu tạo triển khai mới (link mới) thì sửa `APP_URL` trong `index.html`.

## Đăng phiên bản mới
Sửa `version.json` cùng lúc với `src/`. `SERVER_VER` (Code.gs) và `APP_VER` (Index.html) phải bằng `version`.

Phiên bản hiện tại: **2027.01.01-a**
