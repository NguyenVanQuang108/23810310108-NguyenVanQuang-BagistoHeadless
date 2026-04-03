# 23810310108-NguyenVanQuang-BagistoHeadless

Câu 1: So sánh sự khác biệt về lưu lượng dữ liệu (Payload) giữa REST API và GraphQL
REST API thường trả về toàn bộ object của resource (over-fetching). Ví dụ: lấy danh sách sản phẩm qua endpoint /api/products trả về tất cả các trường (id, name, price, description, created_at, updated_at, images, categories, reviews...), dù chỉ cần 3-4 trường.

GraphQL cho phép client chỉ định chính xác các trường cần lấy. Trong bài làm, query chỉ yêu cầu id, name, price, description, url_key → payload nhỏ hơn đáng kể, tiết kiệm băng thông và tăng tốc độ tải trang, đặc biệt hiệu quả trên mobile hoặc mạng chậm.

Câu 2: Thay đổi giá sản phẩm qua Headless API dùng Query hay Mutation?
Sử dụng Mutation.

Giải thích: Trong kiến trúc GraphQL, Query được dùng cho các thao tác đọc dữ liệu (READ), không làm thay đổi dữ liệu trên server. Mutation được dùng cho các thao tác ghi dữ liệu (CREATE, UPDATE, DELETE). Việc thay đổi giá sản phẩm là hành động cập nhật (UPDATE), làm biến đổi trạng thái dữ liệu, do đó phải dùng Mutation để đảm bảo đúng ngữ nghĩa và an toàn dữ liệu.
