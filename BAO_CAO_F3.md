# Báo cáo Lab F3 – Nhập liệu & Form trong Flutter

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Repo:** https://github.com/thanhtrieu231a310126/F3_231A310126

## 1. Sản phẩm

Form đăng ký học phần (`lib/main.dart`, `pubspec.yaml`): Scaffold → SafeArea → Form (`GlobalKey<FormState>`, `autovalidateMode: onUserInteraction`) → ListView. Đủ 7 loại control: TextFormField (họ tên, MSSV, email), DropdownButtonFormField (học phần), RadioGroup + RadioListTile (hệ đào tạo), CheckboxListTile (buổi học, lưu vào Set), Slider (số tín chỉ 10–24), SwitchListTile (nhận thông báo). Title của MaterialApp là `F3_231A310126`, màn hình có dòng họ tên – MSSV.

Validator: họ tên không rỗng, tối thiểu 3 ký tự; MSSV đúng 10 ký tự chữ/số (MSSV của trường có chữ cái như 231A310126 nên dùng mẫu `^[A-Z0-9]{10}$` sau khi chuẩn hóa chữ hoa, thay cho mẫu 10 chữ số trong hướng dẫn); email đúng định dạng; học phần phải chọn (null là chưa chọn). Ô MSSV chặn ký tự lạ ngay từ bàn phím bằng `FilteringTextInputFormatter.allow(RegExp(r'[A-Za-z0-9]'))` và `LengthLimitingTextInputFormatter(10)`.

Nút ĐĂNG KÝ: gọi `validate()` trước để mọi ô báo lỗi cùng lúc, sau đó kiểm tra control ngoài Form — chưa chọn buổi học thì SnackBar nhắc; hợp lệ thì hiện hộp thoại tóm tắt đúng dữ liệu. Nút Làm lại: `reset()` Form, `clear()` các controller, đưa Dropdown/Radio/Checkbox/Slider/Switch/ngày sinh về giá trị ban đầu (Dropdown dùng `key: ValueKey(_monHoc)` để dựng lại). Ba TextEditingController đều được `dispose()`.

## 2. Bảng đối chiếu control Android ↔ Flutter

| Việc cần làm | Android (Lab A4, A6) | Flutter (Lab F3) | Dòng trong bài của bạn |
|---|---|---|---|
| Nhập văn bản | EditText + inputType | TextFormField + keyboardType | Ô họ tên, MSSV, email |
| Chọn 1 trong danh sách xổ xuống | Spinner + ArrayAdapter | DropdownButtonFormField + items | Ô Học phần đăng ký |
| Chọn 1 trong các lựa chọn hiển thị sẵn | RadioGroup + RadioButton | RadioGroup bao ngoài + RadioListTile | Hệ đào tạo |
| Chọn nhiều mục | CheckBox | CheckboxListTile (lưu vào Set) | Buổi học Sáng/Chiều/Tối |
| Bật / tắt | Switch / ToggleButton | SwitchListTile | Nhận thông báo qua email |
| Chọn giá trị trong khoảng | SeekBar | Slider (min, max, divisions) | Số tín chỉ 10–24 |
| Báo lỗi tại ô nhập | setError(...) | validator trả chuỗi lỗi | Dưới mỗi ô bắt buộc |
| Thông báo ngắn | Toast | SnackBar qua ScaffoldMessenger | Nhắc chọn buổi học/ngày sinh |

## 3. Kiểm thử

Logic validator đã kiểm tra bằng các ca: MSSV `231A310126` và `231a310126` hợp lệ, `123` báo sai định dạng, rỗng báo vui lòng nhập; email `a@b.com` hợp lệ, `abc` báo sai định dạng — đều đúng kỳ vọng. Chưa chạy app thật trên máy ảo/điện thoại nên chưa có ảnh chụp màn hình form báo lỗi và hộp thoại tóm tắt; phần ảnh để bổ sung khi chạy `flutter run`.

Kịch bản kiểm tra thủ công khi chạy app: bấm ĐĂNG KÝ khi form trống → các trường bắt buộc báo đỏ và SnackBar nhắc chọn buổi học; nhập sai MSSV → báo lỗi dưới ô; nhập đủ đúng → hộp thoại tóm tắt; bấm Làm lại → mọi ô trắng, Dropdown chưa chọn, Slider về 15.

## 4. Bài nâng cao

- NC1: chọn ngày sinh bằng `showDatePicker` (1950 đến hôm nay), hiển thị dd/MM/yyyy, bắt buộc chọn trước khi đăng ký, có trong hộp thoại tóm tắt và được xóa khi Làm lại.
- NC2: kiểm tra phụ thuộc — hệ Vừa làm vừa học bắt buộc chọn buổi Tối, sai thì SnackBar nhắc và dừng.
- NC3: đếm ký tự ô Họ tên bằng `maxLength: 50`.

## 5. Câu hỏi ôn tập

**1. Hàm validator trả về gì khi dữ liệu hợp lệ? Khi không hợp lệ?**
Hợp lệ trả `null`. Không hợp lệ trả chuỗi thông báo lỗi; Flutter tự hiển thị chuỗi đó màu đỏ dưới ô nhập.

**2. Vì sao Checkbox, Slider không được validate() kiểm tra? Xử lý thế nào?**
Vì chúng không phải FormField nên không có validator và không nằm trong cơ chế của Form. Phải tự kiểm tra bằng `if` trong hàm xử lý nút ĐĂNG KÝ (sau khi gọi `validate()` để lỗi các ô hiện cùng lúc), báo bằng SnackBar và `return`.

**3. inputFormatters và validator khác nhau ở điểm nào? Vì sao vẫn cần cả hai?**
inputFormatters chặn ngay lúc gõ, người dùng không nhập sai được; validator kiểm tra giá trị cuối cùng khi submit. Vẫn cần validator vì dữ liệu có thể được dán từ nơi khác hoặc đặt bằng code, vượt qua bộ lọc bàn phím.

**4. Vì sao phải dispose() các TextEditingController? Điều này tương ứng với việc gì ở Android?**
Controller giữ tài nguyên và listener; không dispose là rò rỉ bộ nhớ, app càng dùng càng nặng. Tương ứng với việc dọn dẹp trong `onDestroy()` ở Android (ví dụ `handler.removeCallbacks(...)`), còn `dispose()` của State tương ứng `onDestroy()` và `initState()` tương ứng `onCreate()`.

**5. So sánh xử lý form giữa Lab A4/A6 (Android) và Lab F3 (Flutter): 3 khác biệt.**
Một, Android kiểm tra từng EditText thủ công và gọi `setError()`, Flutter gom vào hàm validator và `Form.validate()` chạy hàng loạt. Hai, mỗi control Android có kiểu listener riêng, còn control chọn lựa của Flutter dùng chung khuôn mẫu giá trị trong State + `onChanged` gọi `setState`. Ba, chặn nhập sai ở Android chủ yếu dựa vào `inputType` gợi ý bàn phím, còn Flutter có `inputFormatters` lọc ký tự thật ngay khi gõ; ngoài ra thông báo ngắn Android dùng Toast, Flutter dùng SnackBar.
