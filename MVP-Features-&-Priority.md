# 🚀 MVP Features & Priority - EasySplit

## 1. 🎯 Mục tiêu MVP

Mục tiêu bản phát hành đầu tiên là giải quyết vấn đề cốt lõi:

> Người dùng gặp khó khăn khi chia tiền thủ công, dẫn đến sai số, nhầm lẫn và tranh cãi.

MVP chỉ tập trung vào các chức năng thiết yếu để:

- Ghi nhận khoản chi chung
- Tự động tính công nợ
- Minh bạch thông tin tài chính trong nhóm

Các tính năng nâng cao sẽ triển khai sau khi xác thực nhu cầu thực tế.

---

## 2. 🧮 Ưu tiên tính năng theo ma trận Impact - Effort

| Tính năng                  | Tác động             | Nỗ lực     | Mức ưu tiên      |
| -------------------------- | -------------------- | ---------- | ---------------- |
| Tạo nhóm & thêm thành viên | Cao                  | Thấp       | Cao              |
| Thêm khoản chi (chia đều)  | Rất cao              | Trung bình | Rất cao          |
| Tự động tính công nợ       | Rất cao              | Trung bình | Rất cao          |
| Xem tổng quan công nợ      | Cao                  | Thấp       | Cao              |
| Lịch sử chi tiêu           | Cao                  | Trung bình | Cao              |
| Chia tiền tùy chỉnh        | Trung bình           | Cao        | Sau MVP          |
| Thống kê / biểu đồ         | Trung bình           | Cao        | Sau MVP          |
| Tích hợp thanh toán online | Thấp (giai đoạn đầu) | Rất cao    | Chưa đưa vào MVP |

---

## 3. ✅ Các tính năng cốt lõi trong MVP

### 3.1 👥 Tạo nhóm & thêm thành viên

**Mô tả**

- Tạo nhóm mới (ví dụ: chuyến đi, nhóm ở trọ, nhóm project)
- Thêm thành viên vào nhóm

**Lý do ưu tiên**

- Đây là nền tảng của toàn bộ hệ thống
- Không có nhóm/thành viên thì không thể quản lý chi phí chung

**Tác động:** Cao  
**Nỗ lực:** Thấp (CRUD cơ bản)

### 3.2 🧾 Thêm khoản chi (chia đều)

**Mô tả**

- Nhập số tiền
- Chọn người trả
- Chọn người tham gia
- Hệ thống tự chia đều cho các thành viên tham gia

**Lý do ưu tiên**

- Giải quyết trực tiếp pain point lớn nhất: tính tay dễ sai và mất thời gian

**Tác động:** Rất cao  
**Nỗ lực:** Trung bình (logic chia + kiểm tra dữ liệu)

### 3.3 ⚖️ Tự động tính công nợ (logic lõi)

**Mô tả**

- Tự động xác định ai nợ ai
- Cập nhật số dư sau mỗi giao dịch
- Tính lại công nợ khi có khoản chi mới

**Lý do ưu tiên**

- Đây là giá trị khác biệt cốt lõi của EasySplit
- Giảm nhầm lẫn và xung đột khi quyết toán

**Tác động:** Rất cao  
**Nỗ lực:** Trung bình (xử lý logic backend)

### 3.4 📊 Màn hình tổng quan công nợ

**Mô tả**
Hiển thị rõ:

- Tổng chi tiêu nhóm
- Số dư của từng thành viên
- Quan hệ nợ: ai nợ ai, bao nhiêu

**Lý do ưu tiên**

- Người dùng cần một màn hình duy nhất để nắm toàn cảnh
- Thay thế cách theo dõi rời rạc qua chat/note

**Tác động:** Cao  
**Nỗ lực:** Thấp (UI + tổng hợp dữ liệu)

### 3.5 🕒 Lịch sử chi tiêu

**Mô tả**
Hiển thị danh sách khoản chi gồm:

- Thời gian
- Người thanh toán
- Số tiền
- Thành viên tham gia

**Lý do ưu tiên**

- Tránh thất lạc thông tin
- Hỗ trợ đối soát cuối kỳ nhanh và minh bạch

**Tác động:** Cao  
**Nỗ lực:** Trung bình (lưu trữ và truy vấn dữ liệu có cấu trúc)

---

## 4. ⏭️ Tính năng chưa đưa vào MVP

Các tính năng được chủ động để sau:

- Chia tiền tùy chỉnh theo phần trăm/số tiền
- Dashboard thống kê, biểu đồ
- Tích hợp thanh toán (ngân hàng/ví điện tử)
- Xuất báo cáo Excel/PDF
- Chat trong ứng dụng
- Thông báo nâng cao

**Lý do:**

- Nỗ lực phát triển cao
- Chưa cần thiết để kiểm chứng giá trị cốt lõi
- Có thể bổ sung từng bước dựa trên phản hồi người dùng

---

## 5. 📌 Tóm tắt phạm vi MVP

MVP EasySplit bao gồm:

- Quản lý nhóm và thành viên
- Tạo khoản chi chia đều
- Tự động tính công nợ
- Xem tổng quan số dư
- Theo dõi lịch sử giao dịch

Phạm vi này đảm bảo:

- Giải quyết trọn vẹn bài toán cốt lõi
- Kiểm soát tốt thời gian phát triển
- Sẵn sàng demo và thu thập phản hồi
- Có nền tảng mở rộng cho các phiên bản sau
