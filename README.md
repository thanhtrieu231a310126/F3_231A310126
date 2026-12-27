# Lab F3 – Nhập liệu & Form trong Flutter (đăng ký học phần)

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD

Form đăng ký học phần bằng Flutter (Material 3): `Form` + `GlobalKey<FormState>`, `TextFormField` với validator, `DropdownButtonFormField`, `RadioGroup` + `RadioListTile`, `CheckboxListTile`, `SwitchListTile`, `Slider`. MSSV kiểm tra đúng 10 ký tự chữ/số (MSSV của trường có chữ cái, ví dụ 231A310126), chặn ký tự lạ bằng `inputFormatters`, báo lỗi ngay khi gõ (`AutovalidateMode.onUserInteraction`), kiểm tra control ngoài Form (buổi học) bằng SnackBar, hộp thoại tóm tắt khi hợp lệ, nút Làm lại đưa form về trạng thái ban đầu, `dispose()` đủ các controller.

Bài nâng cao đã làm: NC1 chọn ngày sinh bằng `showDatePicker` hiển thị dd/MM/yyyy; NC2 hệ Vừa làm vừa học bắt buộc chọn buổi Tối; NC3 đếm ký tự ô Họ tên bằng `maxLength: 50`.

## Chạy thử

```bash
flutter create --org vn.edu.vhu.ltdd f3_form   # tạo khung project (nếu chưa có)
# chép lib/main.dart và pubspec.yaml của repo này vào project
flutter pub get
flutter run
```

Yêu cầu Flutter 3.35 trở lên (dùng `RadioGroup` và `initialValue` của Dropdown). Bản cũ hơn: đổi `initialValue:` thành `value:` và đặt `groupValue`/`onChanged` trên từng `RadioListTile`.

Báo cáo chi tiết: xem `BAO_CAO_F3.md`.
