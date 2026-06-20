BÀI 1: PHÂN TÍCH & LỰA CHỌN
Đáp án lựa chọn: B
Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của một Prompt chất lượng cao.

1. Role (Vai trò)

Prompt xác định rõ:

"Hãy đóng vai trò là một Java Developer chuyên nghiệp"

Điều này giúp AI sinh mã theo tư duy và chuẩn mực của một lập trình viên có kinh nghiệm.

2. Goal (Mục tiêu)

Prompt nêu rõ nhiệm vụ:

"Viết class UserService xử lý đăng ký tài khoản (registerUser)"

AI biết chính xác phải tạo thành phần nào và chức năng gì.

3. Context (Ngữ cảnh)

Prompt cung cấp:

"Dự án sử dụng Spring Boot 3.x và Java 17"

Điều này giúp AI lựa chọn cú pháp, annotation và API phù hợp với phiên bản công nghệ đang sử dụng.

4. Constraint (Ràng buộc)

Prompt đưa ra đầy đủ yêu cầu nghiệp vụ:

Kiểm tra email bằng userRepository.existsByEmail().
Nếu trùng email phải ném DuplicateEmailException.
Mật khẩu phải được mã hóa bằng PasswordEncoder.

Các ràng buộc giúp AI sinh mã đúng yêu cầu ngay từ lần đầu.

5. Format (Định dạng đầu ra)

Prompt yêu cầu:

"Trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"

Nhờ đó kết quả dễ đọc, dễ kiểm tra và dễ sử dụng.

Nhược điểm của phương án A

Prompt:

"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Thiếu
Không có Role.
Không nêu rõ phiên bản Java/Spring Boot.
Không chỉ rõ phải dùng existsByEmail().
Không yêu cầu ném DuplicateEmailException.
Không quy định định dạng đầu ra.
Hệ quả

AI có thể:

Tạo logic khác yêu cầu.
Sử dụng exception khác.
Không có chú thích.
Mã nguồn không đồng nhất với dự án.
Nhược điểm của phương án C

Prompt:

"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Thiếu
Không có Role.
Không nêu Java 17 và Spring Boot 3.x.
Không yêu cầu PasswordEncoder.
Không mô tả rõ class cần tạo.
Không yêu cầu chú thích giải thích.
Hệ quả

AI dễ:

Bỏ sót bước mã hóa mật khẩu.
Sinh code không đúng chuẩn dự án.
Thiếu giải thích và tài liệu hóa.
Kết luận

Phương án B là lựa chọn tốt nhất vì chứa đầy đủ:

Role (Vai trò)
Goal (Mục tiêu)
Context (Ngữ cảnh)
Constraint (Ràng buộc)
Format (Định dạng đầu ra)

Nhờ đó AI có thể sinh mã nguồn chính xác, đầy đủ và sát yêu cầu nghiệp vụ ngay từ lần đầu tiên, giảm tối đa việc chỉnh sửa thủ công sau khi nhận kết quả.