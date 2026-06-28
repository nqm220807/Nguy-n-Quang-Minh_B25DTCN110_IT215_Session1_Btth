Phần 1: Khái niệm cơ bản
1. Backend là gì?

Backend là phần xử lý phía máy chủ (Server) của một ứng dụng hoặc website. Backend chịu trách nhiệm xử lý dữ liệu, thực hiện các chức năng nghiệp vụ, kết nối với cơ sở dữ liệu và trả kết quả về cho người dùng thông qua giao diện.

Ví dụ: Khi đăng nhập vào Facebook, Backend sẽ kiểm tra tài khoản và mật khẩu có đúng hay không, sau đó trả về kết quả đăng nhập thành công hoặc thất bại.

2. Client – Server là gì?

Mô hình Client – Server là mô hình hoạt động phổ biến trên Internet.

Client là thiết bị hoặc chương trình gửi yêu cầu, chẳng hạn như trình duyệt web hoặc ứng dụng điện thoại.
Server là máy chủ tiếp nhận yêu cầu, xử lý dữ liệu rồi gửi kết quả trở lại cho Client.

Ví dụ: Khi mở một trang web, trình duyệt (Client) gửi yêu cầu đến máy chủ (Server). Máy chủ xử lý và gửi nội dung trang web về để hiển thị.

3. API là gì?

API (Application Programming Interface) là giao diện giúp các phần mềm hoặc ứng dụng có thể giao tiếp với nhau.

API cho phép Client gửi yêu cầu đến Server và nhận dữ liệu mà không cần biết cách Server xử lý bên trong.

Ví dụ: Ứng dụng thời tiết sử dụng API để lấy thông tin nhiệt độ từ máy chủ và hiển thị cho người dùng.

4. JSON là gì?

JSON (JavaScript Object Notation) là định dạng dữ liệu dùng để trao đổi thông tin giữa Client và Server.

JSON có cấu trúc đơn giản, dễ đọc và được hầu hết các ngôn ngữ lập trình hỗ trợ.

Ví dụ:

{
    "name": "Minh",
    "age": 19,
    "major": "Information Technology"
}
Phần 2: Kiến thức Web cơ bản
1. HTTP là gì?

HTTP (HyperText Transfer Protocol) là giao thức truyền dữ liệu giữa Client và Server trên Internet.

Khi người dùng truy cập một website, trình duyệt sẽ gửi yêu cầu HTTP đến Server. Sau khi xử lý, Server sẽ gửi lại dữ liệu như trang HTML, hình ảnh hoặc dữ liệu JSON.

2. GET / POST / PUT / DELETE dùng để làm gì?
GET

Được sử dụng để lấy dữ liệu từ Server.

Ví dụ:

Xem danh sách sinh viên.
Xem thông tin một sản phẩm.
POST

Được sử dụng để tạo hoặc thêm dữ liệu mới lên Server.

Ví dụ:

Đăng ký tài khoản.
Thêm một sản phẩm mới.
PUT

Được sử dụng để cập nhật toàn bộ dữ liệu đã có.

Ví dụ:

Cập nhật thông tin sinh viên.
Sửa thông tin sản phẩm.
DELETE

Được sử dụng để xóa dữ liệu khỏi Server.

Ví dụ:

Xóa tài khoản.
Xóa sản phẩm khỏi hệ thống.
Phần 3: Tìm hiểu FastAPI
1. FastAPI là gì?

FastAPI là một Web Framework mã nguồn mở của Python, được sử dụng để xây dựng API một cách nhanh chóng và hiệu quả.

FastAPI hỗ trợ lập trình bất đồng bộ (Asynchronous Programming), kiểm tra kiểu dữ liệu tự động và tạo tài liệu API ngay trong quá trình phát triển.

2. FastAPI dùng để làm gì?

FastAPI thường được sử dụng để:

Xây dựng RESTful API.
Phát triển Backend cho Website.
Phát triển Backend cho ứng dụng Mobile.
Xây dựng hệ thống quản lý dữ liệu.
Kết nối cơ sở dữ liệu.
Phát triển các dịch vụ AI và Machine Learning.

Nhờ tốc độ xử lý cao và cú pháp đơn giản, FastAPI ngày càng được sử dụng rộng rãi trong các dự án Python.

3. Theo em, FastAPI khác gì so với Web Framework truyền thống?

Theo em, FastAPI có nhiều ưu điểm hơn các Web Framework truyền thống như Flask hoặc Django trong việc xây dựng API.

Một số điểm khác biệt:

Hiệu năng cao nhờ hỗ trợ lập trình bất đồng bộ.
Tự động kiểm tra kiểu dữ liệu bằng Python Type Hint.
Tự sinh tài liệu API (Swagger UI và ReDoc) nên dễ kiểm thử.
Viết ít mã hơn nhưng vẫn đầy đủ chức năng.
Phù hợp để phát triển các hệ thống API hiện đại và các ứng dụng AI.

Tuy nhiên, FastAPI chủ yếu tập trung vào xây dựng API nên nếu cần xây dựng website đầy đủ giao diện thì Django vẫn là lựa chọn phù hợp hơn.

Kết luận

Qua bài thu hoạch này, em đã hiểu được các khái niệm cơ bản về Backend, mô hình Client – Server, API, JSON và giao thức HTTP. Đồng thời, em cũng biết được vai trò của FastAPI trong việc xây dựng Web Backend hiện đại.

Theo em, FastAPI là một framework mạnh mẽ, dễ học, có tốc độ xử lý nhanh và rất phù hợp cho sinh viên mới bắt đầu tìm hiểu về lập trình Web Backend bằng Python.