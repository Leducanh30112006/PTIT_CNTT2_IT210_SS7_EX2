1. Nguyên tắc lập trình bị vi phạm
   Việc lặp lại đoạn code lấy dữ liệu ở cả 3 hàm đang vi phạm nguyên tắc DRY (Don't Repeat Yourself) – Đừng lặp lại chính mình. Đây là một trong những nguyên tắc cơ bản nhất để giữ cho mã nguồn gọn gàng và dễ quản lý.

2. Rủi ro về mặt bảo trì khi hệ thống mở rộng
   Nếu hệ thống mở rộng ra 20 trang hoặc quy mô lớn hơn, rủi ro sẽ là:

Khó thay đổi: Nếu nhà hàng muốn thêm một nhóm món ăn mới (ví dụ: "Món khai vị"), bạn sẽ phải đi tìm và sửa ở 20 chỗ khác nhau. Chỉ cần quên 1 chỗ là dữ liệu giữa các trang sẽ không đồng nhất.

Dễ sai sót: Copy-paste quá nhiều dẫn đến việc quản lý biến (variable name) bị loạn, gây khó khăn cho việc Unit Test.

Phình to Controller: Controller sẽ đầy rẫy những dòng code lặp đi lặp lại, che mất các logic nghiệp vụ quan trọng khác.