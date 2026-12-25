# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không truy cập được: máy chủ W3C trả trang chặn truy cập (System intrusion) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (`#ffffff`); bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ (0-1-1), mạnh hơn `h1, h2, h3` chỉ có 1 thẻ (0-0-1) nên vẫn thắng dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (`#1f5f8b`); cả `h2` và `h1, h2, h3` đều có 1 thẻ (0-0-1), không có lớp nào; quy tắc `h1, h2, h3` đứng sau nên thắng theo thứ tự viết |
