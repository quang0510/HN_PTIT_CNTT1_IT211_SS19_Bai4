1. Giới thiệu
   Trong các hệ thống hiện đại, đặc biệt là các ứng dụng tài chính, ngân hàng và thanh toán điện tử, JWT (JSON Web Token) được sử dụng rộng rãi để xác thực và phân quyền người dùng.
   Thông thường hệ thống sử dụng hai loại token:
   Access Token: thời gian sống ngắn (5-15 phút), dùng để truy cập tài nguyên.
   Refresh Token: thời gian sống dài hơn (vài ngày hoặc vài tuần), dùng để cấp lại Access Token khi Access Token hết hạn.
   Mặc dù Refresh Token giúp nâng cao trải nghiệm người dùng bằng cách giảm số lần đăng nhập lại, nhưng chính thời gian sống dài của nó lại khiến nó trở thành mục tiêu hấp dẫn đối với tin tặc. Nếu Refresh Token bị đánh cắp, kẻ tấn công có thể liên tục tạo Access Token mới và duy trì quyền truy cập vào tài khoản nạn nhân trong thời gian dài.
   Do đó việc bảo vệ Refresh Token là một trong những yêu cầu quan trọng nhất của hệ thống xác thực hiện đại.

PHẦN 1 - PHÂN TÍCH LOGIC
1. Các kịch bản tấn công Refresh Token
   1.1. Tấn công Cross-Site Scripting (XSS)
   Mô tả
   Kẻ tấn công chèn mã JavaScript độc hại vào website thông qua:
   Form nhập liệu
   Bình luận
   Chat box
   Nội dung HTML chưa được sanitize
   Nếu Refresh Token được lưu trong LocalStorage hoặc SessionStorage, đoạn script trên có thể đọc được token và gửi về máy chủ của kẻ tấn công.
   Hậu quả
   Đánh cắp Refresh Token
   Sinh Access Token mới vô hạn trong thời gian token còn hiệu lực
   Chiếm quyền tài khoản người dùng
   1.2. Tấn công Man-in-the-Middle (MITM)
   Mô tả
   Kẻ tấn công chặn luồng giao tiếp giữa client và server.
   Các tình huống thường gặp:
   WiFi công cộng
   Proxy độc hại
   Mạng nội bộ bị xâm nhập
   Nếu hệ thống không sử dụng HTTPS hoặc cấu hình TLS yếu, Refresh Token có thể bị đọc trực tiếp trên đường truyền.
   Hậu quả
   Đánh cắp Refresh Token
   Mạo danh người dùng hợp pháp
   Truy cập trái phép dữ liệu tài chính

1.3. Lưu trữ không an toàn trên Client
Mô tả
Nhiều hệ thống lưu Refresh Token trong:
LocalStorage
SessionStorage
File cấu hình ứng dụng
Những nơi này có thể bị truy cập bởi:
JavaScript độc hại
Malware
Extension trình duyệt
Người dùng khác trên cùng thiết bị
Hậu quả
Rò rỉ Refresh Token
Tấn công chiếm quyền phiên đăng nhập
Mất quyền kiểm soát tài khoản

1.4. Thiết bị bị mất hoặc đánh cắp
Mô tả
Người dùng đăng nhập trên:
Điện thoại
Laptop
Tablet
Refresh Token được lưu trên thiết bị.
Nếu thiết bị bị mất, kẻ tấn công có thể sử dụng Refresh Token hiện có để tạo Access Token mới.
Hậu quả
Truy cập trái phép kéo dài
Rò rỉ dữ liệu nhạy cảm
Thực hiện giao dịch giả mạo

2. Hậu quả khi Refresh Token bị lộ
   Khi Refresh Token bị đánh cắp, hậu quả nghiêm trọng hơn rất nhiều so với việc mất Access Token.
   Đối với Access Token
   Chỉ sử dụng được trong thời gian ngắn
   Hết hạn nhanh
   Phạm vi khai thác hạn chế
   Đối với Refresh Token
   Kẻ tấn công có thể:
   Liên tục tạo Access Token mới
   Duy trì quyền truy cập lâu dài
   Vượt qua cơ chế hết hạn của Access Token
   Trong hệ thống ngân hàng:
   Xem lịch sử giao dịch
   Xem số dư tài khoản
   Thực hiện chuyển tiền
   Thay đổi thông tin cá nhân
   Thực hiện các giao dịch trái phép
   Nếu không có cơ chế phát hiện, hành vi này có thể kéo dài nhiều ngày hoặc nhiều tuần.

3. Đánh giá cơ chế Revoke Token hiện tại
   Cơ chế hiện tại
   Thông thường:
   Logout -> Delete Refresh Token  -> Token không còn hợp lệ
   Ưu điểm:
   Đơn giản
   Dễ triển khai
   Ít tốn tài nguyên
   Hạn chế
   Trường hợp 1: Token đã bị sử dụng trước khi revoke
   Refresh Token bị đánh cắp -> Attacker đổi lấy Refresh Token mới-> User thực hiện logout -> Chỉ token cũ bị thu hồi
   Token mới của attacker vẫn hoạt động.
   Trường hợp 2: Đăng nhập nhiều thiết bị
   Phone, Laptop, Tablet
   Thu hồi một token không ảnh hưởng các token còn lại.


Trường hợp 3: Không phát hiện hành vi bất thường
Hệ thống không nhận biết:
Đăng nhập từ quốc gia khác
Đổi IP bất thường
Thiết bị lạ
Do đó attacker có thể hoạt động trong thời gian dài mà không bị phát hiện.
Kết luận
Cơ chế revoke truyền thống là cần thiết nhưng chưa đủ để bảo vệ Refresh Token trong môi trường thực tế.

4. Đề xuất chiến lược bảo vệ nâng cao
   4.1. Lưu Refresh Token trong HTTP-Only Cookie
   Cấu hình
   HttpOnly = true
   Secure = true
   SameSite = Strict hoặc Lax
   Lợi ích
   JavaScript không đọc được token
   Chống XSS đánh cắp token
   Chỉ gửi qua HTTPS
   Đây là phương pháp được khuyến nghị cho môi trường production.
   4.2. Phát hiện hành vi bất thường
   Lưu thông tin:
   Device ID
   IP Address
   User Agent
   Quốc gia
   Khoảng cách địa lý không hợp lý.
   Hệ thống:
   Gửi cảnh báo
   Yêu cầu đăng nhập lại
   Thu hồi toàn bộ Refresh Token

4.3. Logout All Devices
Cho phép người dùng:
Đăng xuất mọi thiết bị
Hệ thống:
DELETE ALL REFRESH TOKENS
WHERE user_id = ?
Lợi ích:
Xử lý nhanh khi mất thiết bị
Hạn chế truy cập trái phép

4.4. Giới hạn thời gian sống Refresh Token
Không nên sử dụng:
90 ngày
180 ngày
Khuyến nghị:
7 - 30 ngày
kết hợp với Rotating Refresh Token.

4.5. Ghi log và cảnh báo bảo mật
Ghi nhận:
Refresh thất bại
Token giả mạo
Reuse Refresh Token
Đăng nhập bất thường
Hỗ trợ:
Điều tra sự cố
Phát hiện tấn công sớm
Tuân thủ yêu cầu kiểm toán

