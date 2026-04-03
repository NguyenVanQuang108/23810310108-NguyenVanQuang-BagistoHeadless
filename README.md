# 23810310108-NguyenVanQuang-BagistoHeadless

Câu 1: So sánh sự khác biệt về lưu lượng dữ liệu (Payload) giữa REST API và GraphQL
REST API thường trả về toàn bộ object của resource (over-fetching). Ví dụ: lấy danh sách sản phẩm qua endpoint /api/products trả về tất cả các trường (id, name, price, description, created_at, updated_at, images, categories, reviews...), dù chỉ cần 3-4 trường.

GraphQL cho phép client chỉ định chính xác các trường cần lấy. Trong bài làm, query chỉ yêu cầu id, name, price, description, url_key → payload nhỏ hơn đáng kể, tiết kiệm băng thông và tăng tốc độ tải trang, đặc biệt hiệu quả trên mobile hoặc mạng chậm.

Câu 2: Thay đổi giá sản phẩm qua Headless API dùng Query hay Mutation?
Sử dụng Mutation.

Giải thích: Trong kiến trúc GraphQL, Query được dùng cho các thao tác đọc dữ liệu (READ), không làm thay đổi dữ liệu trên server. Mutation được dùng cho các thao tác ghi dữ liệu (CREATE, UPDATE, DELETE). Việc thay đổi giá sản phẩm là hành động cập nhật (UPDATE), làm biến đổi trạng thái dữ liệu, do đó phải dùng Mutation để đảm bảo đúng ngữ nghĩa và an toàn dữ liệu.
![anh1](https://github.com/user-attachments/assets/f7d7aebb-3403-46c7-bb7c-8492cff6a57a)
![anh2](https://github.com/user-attachments/assets/0c810cc6-0828-4d6a-abe4-ee4c7d72812b)
![anh3](https://github.com/user-attachments/assets/d1fb861c-a17f-4b25-a84c-9c69daae63f4)
![anh4](https://github.com/user-attachments/assets/5de949d6-d159-437c-b073-6481e7133f37)
![anh5](https://github.com/user-attachments/assets/19fd9d63-0591-4c90-bdc2-a706792c170c)
![anh6](https://github.com/user-attachments/assets/6ab10d79-6ba4-422b-836f-51c26b368457)
![anh7](https://github.com/user-attachments/assets/03119737-72d7-470d-b22c-ecd4af193ff6)
