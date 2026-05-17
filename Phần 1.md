Client không đọc được JSON vì method đang trả về String:

return products.toString();

products.toString() chỉ tạo ra chuỗi mô tả object Java, ví dụ kiểu:

[ProductController$Product@1a2b3c, ProductController$Product@4d5e6f]

Đây không phải JSON hợp lệ, nên frontend/mobile không thể parse bằng JSON.parse() hoặc thư viện HTTP client.

Nguyên nhân gốc rễ:
Bạn đã tạo đúng List<Product>, nhưng lại ép nó thành String thủ công. Khi dùng @RestController, Spring Boot có thể tự chuyển Java object/List thành JSON, miễn là ta trả về trực tiếp List<Product>.