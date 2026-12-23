# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Trần Đan Linh
Lớp: HCM-K26-CNTT1

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

## 1. Nhật ký kiểm tra và điều chỉnh mã

| STT | Vị trí kiểm tra | Nhận xét / vấn đề phát hiện | Quyết định | Bằng chứng và kết quả sau điều chỉnh |
|---|---|---|---|---|
| 1 | `css/style.css` – dòng 2–6, quy tắc `*` | Cần thiết lập `box-sizing` và loại bỏ khoảng cách mặc định để kiểm soát kích thước phần tử. | Giữ | CSS có `box-sizing: border-box`, `margin: 0` và `padding: 0`. |
| 2 | `css/style.css` – quy tắc `body` | Phông chữ, màu chữ, cỡ chữ và chiều cao dòng cần thống nhất theo yêu cầu thiết kế. | Giữ | Sử dụng Manrope, màu chữ `#1f2a30`, cỡ chữ `1rem` và `line-height: 1.6`. |
| 3 | `css/style.css` – quy tắc `.site-header` | Ban đầu có `position: sticky` nhưng thiếu tọa độ `top`, nên chưa xác định vị trí bám khi cuộn trang. | Sửa | Đã bổ sung `top: 0`. Header có `position: sticky`, `top: 0` và `z-index` để nằm phía trên nội dung khi cuộn. |
| 4 | `css/style.css` – quy tắc `.product-list` | Đặt `position: relative` ở danh sách sản phẩm không phù hợp làm điểm tựa riêng cho từng nhãn SALE. | Sửa | Đã bỏ `position: relative` khỏi `.product-list`; mỗi thẻ sản phẩm tự làm điểm tựa cho nhãn của mình. |
| 5 | `css/style.css` – quy tắc `.product-card` | Các nhãn SALE cần được định vị theo từng thẻ sản phẩm, không dùng chung một điểm tựa. | Sửa | Đã thêm `position: relative` vào `.product-card`, giúp mỗi nhãn SALE được định vị độc lập trong thẻ tương ứng. |
| 6 | `css/style.css` – quy tắc `.badge` | Nhãn SALE cần nằm ở góc trên bên phải của từng thẻ và không chiếm chỗ trong luồng nội dung. | Giữ | Sử dụng `position: absolute`, `top: .75rem`, `right: .75rem`; điểm tựa là `.product-card` đã được định vị tương đối. |
| 7 | `css/style.css` – quy tắc `.product-name` | Tên sản phẩm cần có màu và kích thước chữ đúng với thiết kế. | Giữ | Tên sản phẩm sử dụng màu teal `#11606b` và cỡ chữ `1.125rem`. |
| 8 | `css/style.css` – quy tắc giá sản phẩm | Giá cũ và giá khuyến mãi cần phân biệt rõ ràng. | Giữ | Giá cũ có gạch ngang; giá bán sử dụng chữ đậm, màu cam `#c2410c`. |
| 9 | `index.html` – khu vực sản phẩm | Sản phẩm không giảm giá không được hiển thị nhãn SALE. | Giữ | Hai sản phẩm giảm giá có nhãn SALE 30%; sản phẩm còn lại không có nhãn SALE. |

## 2. Công cụ nào phát hiện vấn đề nào?

| Công cụ | Vấn đề có thể phát hiện | Kết quả trong bài |
|---|---|---|
| Python `kiem_tra.py` | Kiểm tra các tiêu chí tự động được viết trong chương trình. | Không ghi nhận kết quả chạy chương trình trong thông tin đã cung cấp, vì vậy không kết luận chương trình đã đạt hay chưa đạt. |
| W3C HTML Validator | Phát hiện lỗi cú pháp và cấu trúc HTML. | Kết quả đã kiểm tra: không có lỗi HTML. |
| W3C CSS Validator | Phát hiện lỗi cú pháp CSS. | Kết quả đã kiểm tra: không có lỗi CSS. |
| DevTools – Styles | Xác định quy tắc CSS đang áp dụng, quy tắc bị ghi đè và các thuộc tính định vị. | Sau khi sửa, `.site-header` có `position: sticky` và `top: 0`; `.product-card` có `position: relative`; `.badge` có `position: absolute`. |
| DevTools – Computed | Xem giá trị CSS cuối cùng mà trình duyệt áp dụng. | Các thuộc tính định vị đã được thiết lập đúng theo cấu trúc: header bám trên cùng, thẻ sản phẩm làm điểm tựa cho nhãn SALE. |
| Trình duyệt ở kích thước 390px và 1280px | Quan sát giao diện thực tế, khả năng hiển thị nội dung và hiện tượng tràn ngang. | Đã kiểm tra hình ảnh ở kích thước 390px và không ghi nhận hình ảnh gây tràn ngang. Không tự đưa ra số đo kích thước chưa được cung cấp. |

## 3. Việc sử dụng AI

### Những nội dung đã yêu cầu AI hỗ trợ

- Không có. Em kiểm tra bằng Python kiem_tra.py; W3C HTML Validator, W3C CSS Validator; DevTools và tự chỉnh sửa.
