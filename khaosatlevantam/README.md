# Khảo sát chất lượng học sinh – Trường Tiểu học Lê Văn Tám

Bản sao của web `taphoi/khaosattaphoi`, chạy với máy chủ Apps Script và Google Sheet riêng của trường.

- Địa chỉ: https://gdlaocailci.github.io/thlevantam/khaosatlevantam/index.html
- Tệp riêng của trường: `config.js` (URL Web App và mã truy cập `API_KEY`). Các tệp còn lại giữ giống bản Tả Phời; khi bản Tả Phời cập nhật thì chép lại các tệp đó, **không** chép đè `config.js`.
- `ChamBaiPDF.gs`, `BaiKiemTra.gs` chỉ là bản lưu mã máy chủ, web không dùng.
- Máy chủ (Apps Script): Config.gs trỏ tới Sheet "LVT Quản lý & Theo dõi Chất lượng Giáo dục Hàng tháng" và thư mục Drive "ĐỀ KHẢO SÁT" của trường; Script Properties phải có `API_KEY` = giá trị trong `config.js`.
