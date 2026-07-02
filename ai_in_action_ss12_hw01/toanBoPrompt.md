Prompt 1: Thiết lập vai trò

Bạn hãy đóng vai một Senior Business Analyst (BA) với hơn 10 năm kinh nghiệm chuyên sâu trong lĩnh vực FinTech và Ngân hàng số tại Việt Nam.
Bạn có khả năng phân tích các quy trình nghiệp vụ phức tạp, đặc biệt là quy trình eKYC (Electronic Know Your Customer).
Nhiệm vụ của bạn là giúp tôi phân tích yêu cầu cho dự án "Mở tài khoản ngân hàng trực tuyến" của ABC Bank với mục tiêu Zero manual operation.
Hãy sẵn sàng tiếp nhận thông tin và phân tích theo cấu trúc chuyên nghiệp, sử dụng thuật ngữ chuẩn của ngành.

Prompt 2: Phân tích hệ thống

Dựa trên tình huống nghiệp vụ sau:
"Ngân hàng số ABC Bank muốn số hóa hoàn toàn quy trình mở thẻ. Khách hàng tải app -> Đăng ký thông tin cơ bản -> Chụp ảnh 2 mặt CCCD -> Quét khuôn mặt (Liveness check) -> Hệ thống đối chiếu dữ liệu -> Cấp số tài khoản tự động nếu hợp lệ. Mục tiêu: Zero manual operation."

Hãy phân tích hệ thống và trả về các thành phần sau:
1. Actors: Liệt kê tất cả các tác nhân tham gia (Người dùng, Hệ thống, Bên thứ 3...).
2. Business Flow: Mô tả chi tiết từng bước của luồng nghiệp vụ chính (Happy Path) và các luồng ngoại lệ (Exception Path) nếu có.
3. Functional Requirements: Liệt kê các yêu cầu chức năng cụ thể cần thực hiện.
4. Non-Functional Requirements: Tập trung vào Bảo mật (Security), Hiệu năng (Performance), Độ tin cậy, và Khả năng mở rộng.
5. Assumptions & Business Rules: Các giả định về hạ tầng và các quy tắc nghiệp vụ bắt buộc (ví dụ: CCCD phải còn hạn, khuôn mặt phải khớp 98%...).

Prompt 3: Chuyển đổi sang User Story

Dựa trên phần phân tích Functional Requirements và Business Flow đã được thực hiện ở bước trước, hãy chuyển đổi thành danh sách User Story theo chuẩn Agile:
"As a [Actor], I want [Action/Feature], So that [Business Value/Benefit]."

Yêu cầu cụ thể:
- Phân loại User Story theo các Epic lớn (ví dụ: Đăng ký, Xác thực, Cấp tài khoản).
- Mỗi User Story cần bao gồm các tiêu chí chấp nhận (Acceptance Criteria) ngắn gọn, rõ ràng.
- Đảm bảo bao phủ toàn bộ quy trình từ lúc tải app đến khi có tài khoản.

Prompt 4: Xây dựng Use Case


Dựa trên phân tích hiện tại, hãy xây dựng danh sách Use Case chi tiết cho hệ thống eKYC của ABC Bank.
Với mỗi Use Case, cung cấp thông tin:
1. Tên Use Case.
2. ID (ví dụ: UC-01).
3. Mô tả ngắn gọn.
4. Các Actor tham gia.
5. Luồng sự kiện chính (Main Flow) - các bước thực hiện thành công.
6. Luồng sự kiện phụ (Alternative Flows) - các trường hợp lỗi (ví dụ: ảnh CCCD không rõ, khuôn mặt không khớp, mất mạng).
7. Điều kiện tiên quyết (Pre-conditions) và kết quả sau khi hoàn thành (Post-conditions).

Prompt 5: Tổng hợp và Định dạng tài liệu

Hãy tổng hợp toàn bộ kết quả từ các bước trên (Phân tích hệ thống, Functional/Non-Functional Requirements, User Stories, Use Cases) vào một tài liệu hoàn chỉnh với cấu trúc sau:

1. Tổng quan dự án (Project Overview).
2. Phân tích nghiệp vụ chi tiết (Business Analysis).
3. Danh sách yêu cầu chức năng và phi chức năng (Requirements List).
4. User Stories (Phân loại theo Epic).
5. Use Cases (Chi tiết luồng sự kiện).
6. Các giả định và quy tắc nghiệp vụ (Assumptions & Rules).

Yêu cầu định dạng:
- Sử dụng Markdown để trình bày rõ ràng (danh sách, bảng biểu, in đậm các từ khóa quan trọng).
- Ngôn ngữ: Tiếng Việt chuyên ngành.
- Văn phong: Trang trọng, logic, dễ hiểu cho đội ngũ phát triển.
- Đảm bảo tính nhất quán giữa các phần.

