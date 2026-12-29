# App quản lý hệ thống Thành Đạt

Repo GitHub riêng cho app mặt tiền quản lý nhiều hệ/module về sau.

Nguyên tắc:
- Gốc dữ liệu: Google Sheet + Apps Script + GitHub. App chỉ là mặt tiền.
- Mỗi module một thư mục riêng trong `modules/`, không trộn dữ liệu/API giữa các web/hệ.
- Module đầu tiên: `modules/website-tinh/` quản lý web tĩnh Schneider/thiết bị điện.
- Token/PIN không ghi vào repo; lưu trong Script Properties và trình duyệt người quản trị.
- Mất app vẫn vận hành được bằng Sheet + menu Apps Script + GitHub.
