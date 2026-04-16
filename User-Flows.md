# 🔄 User Flows - EasySplit

Tài liệu này mô tả luồng thao tác người dùng cho 3 tính năng quan trọng nhất của MVP. Các luồng tương ứng với vòng đời chia tiền hoàn chỉnh:

- 🧱 **Setup**: tạo ngữ cảnh nhóm
- ⚡ **Action**: ghi nhận khoản chi
- ✅ **Result**: xem công nợ để quyết toán

---

## 1. 👥 Tạo nhóm & thêm thành viên (Feature 3.1)

**Loại luồng:** Setup  
**Ý nghĩa:** Đây là điểm khởi đầu. Người dùng cần tạo nhóm trước khi có thể ghi nhận chi tiêu.

<p align="center">
<img src="https://github.com/user-attachments/assets/13dfb451-4b1a-4f5b-baab-a97aacbfe436" width="400"/>
</p>

### Các bước tương tác

1. **Bắt đầu:** Mở app và nhấn nút chính **Tạo nhóm**.
2. **Khai báo:** Nhập tên nhóm (ví dụ: _Đi Đà Lạt_), chọn danh mục (tuỳ chọn).
3. **Thêm thành viên:** Chọn liên hệ hoặc nhập tên thủ công.
4. **Xác nhận:** Kiểm tra danh sách thành viên và nhấn **Tạo**.
5. **Kết quả:** Hệ thống tạo nhóm thành công và chuyển vào màn hình dashboard nhóm.

---

## 2. 🧾 Thêm khoản chi & chia đều (Feature 3.2)

**Loại luồng:** Action  
**Ý nghĩa:** Đây là thao tác diễn ra thường xuyên nhất nên phải thật nhanh và ít ma sát.

<p align="center">
  <img src="https://github.com/user-attachments/assets/60905415-9b65-44e6-9c85-8dd0eca6d5d8" width="400"/>
</p>

### Các bước tương tác

1. **Kích hoạt:** Trong nhóm, nhấn nút **+ Thêm khoản chi**.
2. **Nhập liệu:** Điền số tiền và nội dung chi tiêu (ví dụ: _Mua đồ ăn tối_).
3. **Chọn người trả:** Mặc định là _Bạn đã trả_, có thể đổi sang thành viên khác.
4. **Thiết lập chia:** Mặc định chia đều cho toàn nhóm; bỏ chọn người không tham gia.
5. **Kiểm tra:** Hệ thống tính phần tiền theo số người đã chọn.
6. **Lưu giao dịch:** Nhấn lưu để backend cập nhật công nợ tự động.

---

## 3. 📊 Xem tổng quan công nợ (Feature 3.4)

**Loại luồng:** Result  
**Ý nghĩa:** Đây là màn hình “sự thật dữ liệu”, chuyển dữ liệu thô thành thông tin hành động.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a4480ed4-42a1-4678-9503-68ecc9a188c2" width="400"/>
</p>

### Các bước tương tác

1. **Điều hướng:** Chuyển từ tab **Hoạt động** sang tab **Công nợ/Số dư**.
2. **Xem tổng quan:** Hệ thống hiển thị số dư ròng của từng thành viên.
3. **Xem chi tiết:** Chạm vào một thành viên để mở breakdown công nợ của người đó.
4. **Hiểu nhanh:** Màn hình ghi rõ quan hệ nợ: ai nợ ai, số tiền bao nhiêu.
5. **Quyết toán:** Thành viên dùng thông tin này để thanh toán ngoài ứng dụng (chuyển khoản/tiền mặt).

---

## 📝 Ghi chú UX cho MVP

- Luồng cần tối ưu cho thao tác một tay trên mobile
- Giảm số bước nhập liệu không cần thiết
- Ưu tiên hiển thị thông tin quan trọng: số tiền, người trả, người nợ
- Mọi kết quả tính toán phải rõ ràng và nhất quán giữa các màn hình
