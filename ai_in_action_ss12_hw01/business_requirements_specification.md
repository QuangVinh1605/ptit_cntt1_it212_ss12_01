# TÀI LIỆU ĐẶC TẢ YÊU CẦU NGHIỆP VỤ (BRS)
## DỰ ÁN: MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN TỰ ĐỘNG HOÀN TOÀN (ZERO MANUAL OPERATION)
**Tổ chức thực hiện:** ABC Bank  
**Vai trò:** Senior Business Analyst  
**Phiên bản:** v1.0  
**Ngày lập:** 02/07/2026  

---

## 1. TỔNG QUAN DỰ ÁN (PROJECT OVERVIEW)

### 1.1. Bối cảnh dự án
Trong kỷ nguyên ngân hàng số, việc tối ưu hóa quy trình tiếp cận khách hàng mới (Customer Onboarding) đóng vai trò quyết định khả năng cạnh tranh của ABC Bank. Quy trình mở tài khoản thanh toán trực tuyến hiện tại vẫn còn tồn tại các bước phê duyệt thủ công ở bộ phận vận hành (Back-office), gây trễ hạn SLA (thời gian xử lý mất từ 1 giờ đến 1 ngày làm việc), giảm tỷ lệ chuyển đổi khách hàng và tăng chi phí vận hành (OPEX).

Để giải quyết vấn đề này, ABC Bank triển khai dự án **"Mở tài khoản ngân hàng trực tuyến tự động hoàn toàn"** nhằm số hóa toàn diện quy trình onboarding với tiêu chuẩn **Zero Manual Operation** (Straight-Through Processing - STP đạt 100% đối với các hồ sơ hợp lệ).

### 1.2. Mục tiêu dự án
*   **100% STP (Straight-Through Processing):** Tự động hóa hoàn toàn các bước từ khi khách hàng tải app, đăng ký thông tin, định danh điện tử đến khi cấp số tài khoản và thông tin đăng nhập thành công. Không có sự tham gia của con người ở bất kỳ công đoạn phê duyệt nào trong luồng Happy Path.
*   **Trải nghiệm khách hàng tối ưu:** SLA hoàn thành quy trình dưới **3 phút**, thực hiện 24/7 ở bất kỳ đâu.
*   **Tuân thủ pháp lý & An toàn thông tin:** Tuân thủ **Thông tư 16/2020/TT-NHNN** và đặc biệt là **Quyết định 2345/QĐ-NHNN** về việc đối chiếu sinh trắc học bắt buộc qua căn cước công dân (CCCD) gắn chip kết nối NFC và cơ sở dữ liệu quốc gia (Bộ Công an).
*   **Quản trị rủi ro tự động:** Tự động phát hiện và ngăn chặn 100% các trường hợp giả mạo sinh trắc học, giấy tờ tùy thân giả, trùng lặp thông tin định danh (Deduplication) và nằm trong danh sách đen AML (Anti-Money Laundering)/PEP.

### 1.3. Phạm vi dự án
*   **Kênh triển khai:** Ứng dụng Mobile Banking của ABC Bank trên hai nền tảng iOS và Android.
*   **Phạm vi nghiệp vụ:** Từ bước xác thực số điện thoại, chụp hình/quét chip NFC CCCD, quét sinh trắc học khuôn mặt, kiểm tra thông tin điều kiện rủi ro, cho đến tạo CIF/Tài khoản trên Core Banking và kích hoạt dịch vụ Mobile Banking tự động.

---

## 2. PHÂN TÍCH NGHIỆP VỤ CHI TIẾT (BUSINESS ANALYSIS)

### 2.1. Các tác nhân tham gia hệ thống (Actors)

| STT | Tác nhân (Actor) | Phân loại | Mô tả vai trò |
| :--- | :--- | :--- | :--- |
| 1 | **Khách hàng (Customer)** | Người dùng cuối | Chủ thể thực hiện quy trình mở tài khoản trực tuyến trên ứng dụng di động. |
| 2 | **ABC Mobile App** | Hệ thống (Client) | Giao diện tương tác trực tiếp với Khách hàng, thu thập hình ảnh, thực hiện quét đầu đọc NFC của thiết bị và gửi dữ liệu về máy chủ. |
| 3 | **eKYC Gateway** | Hệ thống (Middleware) | Hệ thống trung tâm điều phối luồng quy trình eKYC, nhận yêu cầu từ client, kết nối các service OCR, Liveness, C06, Core Banking để đưa ra quyết định duyệt/từ chối tự động. |
| 4 | **OCR System** | Hệ thống (Internal Service) | Nhận ảnh chụp CCCD, trích xuất dữ liệu dạng văn bản và chấm điểm độ tin cậy của giấy tờ tùy thân. |
| 5 | **Liveness & Face Matching Service** | Hệ thống (Internal Service) | Kiểm tra tính sống của khuôn mặt (Passive/Active Liveness) và thực hiện so sánh ảnh selfie khuôn mặt thực tế với ảnh lưu trong chip CCCD. |
| 6 | **Hệ thống C06 (Bộ Công an)** | Hệ thống (External Service) | Cung cấp dịch vụ xác thực dữ liệu thẻ căn cước công dân gắn chip để đối chiếu sinh trắc học và thông tin pháp lý gốc của công dân. |
| 7 | **AML & Compliance System** | Hệ thống (Internal Service) | Thực hiện kiểm tra thông tin khách hàng chống trùng lặp danh tính (Deduplication), kiểm tra danh sách đen gian lận (Blacklist) và danh sách phòng chống rửa tiền (AML/PEP). |
| 8 | **Core Banking System (ABC Core)** | Hệ thống (Core Backend) | Lưu trữ thông tin khách hàng (tạo CIF) và tự động cấp số tài khoản thanh toán mới. |
| 9 | **SMS Gateway** | Hệ thống (External Service) | Gửi mã xác thực OTP thông qua tin nhắn SMS tới số điện thoại khách hàng đăng ký. |

### 2.2. Luồng nghiệp vụ chính (Happy Path) - Quy trình STP 100%

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng
    participant App as ABC Mobile App
    participant GW as eKYC Gateway
    participant OCR as Hệ thống OCR
    participant Face as Liveness & Face Matching
    participant C06 as Hệ thống C06 (BCA)
    participant AML as Hệ thống AML & Risk
    participant Core as Core Banking (ABC Core)
    
    Customer->>App: 1. Tải app & Nhập SĐT đăng ký
    App->>GW: 2. Yêu cầu gửi OTP
    GW->>App: 3. Gửi SMS OTP về máy khách hàng
    Customer->>App: 4. Nhập mã OTP chính xác
    App->>Customer: 5. Yêu cầu đặt CCCD sát mặt sau điện thoại để quét NFC
    Customer->>App: 6. Quét NFC trên thẻ CCCD gắn chip
    App->>GW: 7. Gửi gói dữ liệu NFC đã giải mã + Đã ký số
    GW->>C06: 8. Xác thực chữ ký số & Dữ liệu thẻ chip với C06
    C06-->>GW: 9. Phản hồi Dữ liệu CCCD hợp lệ + Ảnh gốc của Bộ Công an
    GW->>OCR: 10. Gửi dữ liệu văn bản CCCD để đối chiếu cấu trúc thông tin
    OCR-->>GW: 11. Xác nhận thông tin trích xuất trùng khớp & Hợp lệ
    App->>Customer: 12. Yêu cầu quét khuôn mặt (Liveness Check)
    Customer->>App: 13. Camera quét chuyển động khuôn mặt
    App->>GW: 14. Gửi dữ liệu video/hình ảnh khuôn mặt
    GW->>Face: 15. Đối chiếu khuôn mặt thực tế với ảnh gốc của BCA (lấy từ chip)
    Face-->>GW: 16. Phản hồi kết quả sinh trắc học khớp đúng (Tỷ lệ khớp >= 98% & Pass Liveness)
    GW->>AML: 17. Kiểm tra trùng lặp CIF, danh sách đen AML/PEP/Blacklist
    AML-->>GW: 18. Phản hồi kết quả: Khách hàng sạch (No match found / Low risk)
    GW->>Core: 19. Gửi yêu cầu mở CIF & Tạo tài khoản thanh toán tự động
    Core-->>GW: 20. Phản hồi thông tin số tài khoản được tạo thành công
    GW->>Customer: 21. Hiển thị số tài khoản & Gửi mật khẩu kích hoạt qua SMS OTP
```

### 2.3. Các luồng ngoại lệ (Exception Paths)

Với mục tiêu **Zero Manual Operation**, hệ thống sẽ tự động đưa ra quyết định từ chối hoặc yêu cầu thực hiện lại mà không chuyển hồ sơ sang luồng duyệt tay.

#### EX-01: Xác thực số điện thoại thất bại (OTP Fail)
*   *Điều kiện xảy ra:* Khách hàng nhập sai mã OTP quá 3 lần liên tiếp hoặc mã OTP hết hiệu lực (quá 2 phút).
*   *Xử lý hệ thống:* eKYC Gateway gửi chỉ thị hủy phiên giao dịch, thông báo cho ứng dụng hiển thị màn hình khóa đăng ký trong 15 phút. Yêu cầu khách hàng thực hiện lại quy trình sau khi hết thời gian khóa.

#### EX-02: Giấy tờ tùy thân không đủ điều kiện pháp lý (Invalid Document)
*   *Điều kiện xảy ra:* OCR và thông tin giải mã NFC phát hiện CCCD đã hết hạn sử dụng, thông tin ngày sinh cho thấy khách hàng chưa đủ 18 tuổi, hoặc CCCD bị rách nát/mờ nhòe (Confidence Score của OCR dưới 90%).
*   *Xử lý hệ thống:* eKYC Gateway ghi nhận mã lỗi lý do pháp lý, tự động dừng quy trình, hiển thị thông báo chi tiết lỗi trên ứng dụng (ví dụ: "Giấy tờ tùy thân của Quý khách đã hết hạn sử dụng, vui lòng sử dụng giấy tờ hợp lệ").

#### EX-03: Thiết bị không hỗ trợ đọc NFC hoặc đọc NFC thất bại (NFC Reading Fail)
*   *Điều kiện xảy ra:* Thiết bị di động của khách hàng không hỗ trợ đầu đọc NFC hoặc quá trình đặt CCCD để quét chip bị gián đoạn liên tục quá 3 lần thử.
*   *Xử lý hệ thống:* Vì quy định của **Quyết định 2345/QĐ-NHNN** bắt buộc đối chiếu sinh trắc học với dữ liệu lưu trong chip CCCD, việc không quét được NFC đồng nghĩa không thể mở tài khoản tự động trực tuyến theo chuẩn cao nhất. Hệ thống tự động từ chối luồng tự động, hiển thị thông báo hướng dẫn khách hàng di chuyển đến các chi nhánh/phòng giao dịch gần nhất của ABC Bank để được hỗ trợ mở tài khoản tại quầy.

#### EX-04: So khớp sinh trắc học không khớp đúng (Biometrics Matching Fail)
*   *Điều kiện xảy ra:* Kết quả Liveness Detection phát hiện dấu hiệu giả mạo sinh trắc học (Deepfake, ảnh tĩnh chụp lại) HOẶC tỷ lệ so khớp khuôn mặt (Face Matching) giữa ảnh selfie và ảnh gốc trong chip CCCD dưới 98%.
*   *Xử lý hệ thống:* eKYC Gateway ghi nhận đây là giao dịch nghi ngờ gian lận (Fraud Alert), tự động từ chối mở tài khoản, lưu vết địa chỉ IP, IMEI thiết bị để phục vụ hậu kiểm. Đồng thời thông báo lỗi chung trên ứng dụng: "Xác thực sinh trắc học không thành công, vui lòng thử lại hoặc đến quầy giao dịch để được hỗ trợ".

#### EX-05: Khách hàng trùng lặp định danh (Duplicate Customer)
*   *Điều kiện xảy ra:* Số CCCD hoặc Số điện thoại đăng ký trùng khớp với thông tin một mã định danh khách hàng (CIF) hiện hữu tại hệ thống Core Banking ABC.
*   *Xử lý hệ thống:* Hệ thống tự động dừng việc tạo tài khoản mới. Ứng dụng hiển thị thông báo: "Quý khách đã có tài khoản tại ABC Bank. Vui lòng sử dụng tính năng 'Quên mật khẩu' hoặc liên hệ tổng đài để kích hoạt lại tài khoản".

#### EX-06: Phát hiện rủi ro AML / Blacklist (AML/PEP Hit)
*   *Điều kiện xảy ra:* Tên hoặc số định danh của khách hàng trùng khớp với danh sách cấm vận, danh sách đối tượng rửa tiền, PEP (Chính trị gia có rủi ro cao) hoặc danh sách đen gian lận của ngân hàng.
*   *Xử lý hệ thống:* eKYC Gateway tự động từ chối giao dịch ngay lập tức, đưa thông tin vào danh mục giám sát đặc biệt. Để tránh việc kẻ gian phát hiện cơ chế bảo mật, ứng dụng sẽ hiển thị thông báo lỗi kỹ thuật chung: "Hệ thống tạm thời bận, vui lòng thử lại sau hoặc liên hệ Hotline".

---

## 3. DANH SÁCH YÊU CẦU CHỨC NĂNG VÀ PHI CHỨC NĂNG (REQUIREMENTS LIST)

### 3.1. Yêu cầu chức năng (Functional Requirements)

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết chức năng | Độ ưu tiên |
| :--- | :--- | :--- | :--- |
| **FUN-001** | Xác thực SĐT & OTP | Nhập số điện thoại, gửi OTP thời gian thực qua SMS Gateway. Kiểm tra thời hạn OTP và số lần nhập sai. | High (Bắt buộc) |
| **FUN-002** | Đọc dữ liệu chip NFC | Đọc thông tin mã hóa từ chip CCCD qua kết nối NFC trên điện thoại, giải mã dữ liệu cá nhân và ảnh gốc. | High (Bắt buộc) |
| **FUN-003** | Xác thực chữ ký số C06| Gửi chữ ký số của dữ liệu chip CCCD về hệ thống C06 để xác thực tính toàn vẹn và hợp lệ của thẻ. | High (Bắt buộc) |
| **FUN-004** | OCR CCCD dự phòng | Trích xuất thông tin chữ và số trên ảnh chụp bề mặt CCCD trong trường hợp cần đối chiếu thông tin in trên mặt thẻ với thông tin trong chip. | Medium |
| **FUN-005** | Quét khuôn mặt Liveness | Thu thập sinh trắc học khuôn mặt khách hàng thời gian thực qua camera trước, thực hiện kiểm tra thực thể sống chống giả mạo. | High (Bắt buộc) |
| **FUN-006** | So khớp sinh trắc học | So khớp khuôn mặt thu thập được với ảnh gốc trích xuất từ thẻ chip CCCD (tính năng Face Match). | High (Bắt buộc) |
| **FUN-007** | Kiểm tra danh sách đen | Truy vấn tự động thông tin khách hàng trên hệ thống AML/PEP/Blacklist của ABC Bank. | High (Bắt buộc) |
| **FUN-008** | Đối chiếu trùng lặp (Dedup)| Tự động kiểm tra số CCCD trên Core Banking để phát hiện khách hàng đã có CIF từ trước. | High (Bắt buộc) |
| **FUN-009** | Tạo tài khoản tự động | Gọi API Core Banking để tạo CIF, tạo tài khoản thanh toán trực tuyến tự động không cần phê duyệt thủ công. | High (Bắt buộc) |
| **FUN-010** | Gửi thông tin đăng nhập | Tự động gửi SMS thông báo thông tin tài khoản và mật khẩu đăng nhập tạm thời sau khi tạo tài khoản thành công. | High (Bắt buộc) |

### 3.2. Yêu cầu phi chức năng (Non-Functional Requirements)

| Nhóm yêu cầu | Mã yêu cầu | Chỉ tiêu kỹ thuật / Nghiệp vụ tối thiểu |
| :--- | :--- | :--- |
| **Bảo mật (Security)** | **NFR-SEC-001** | Toàn bộ dữ liệu truyền tải giữa Mobile App, eKYC Gateway và các dịch vụ nội bộ/bên ngoài phải được mã hóa qua kênh truyền bảo mật HTTPS sử dụng TLS v1.3. |
| | **NFR-SEC-002** | Thông tin nhạy cảm của khách hàng (số CCCD, ảnh sinh trắc học) không được lưu trữ ở bộ nhớ đệm (cache) của Mobile App sau khi phiên giao dịch kết thúc. |
| | **NFR-SEC-003** | Cơ sở dữ liệu eKYC Gateway lưu trữ thông tin giao dịch phải được mã hóa dữ liệu tĩnh (Encryption at Rest) bằng thuật toán AES-256. |
| **Hiệu năng (Performance)** | **NFR-PER-001** | Thời gian phản hồi xử lý dịch vụ OCR trích xuất thông tin < 1.5 giây đối với mỗi yêu cầu chụp ảnh. |
| | **NFR-PER-002** | Thời gian phản hồi của dịch vụ đối chiếu Face Match và kiểm tra Liveness khuôn mặt < 2.5 giây. |
| | **NFR-PER-003** | SLA hoàn thành luồng mở tài khoản tự động (STP Happy Path) không quá 180 giây (3 phút) kể từ khi bắt đầu đăng ký số điện thoại. |
| **Độ tin cậy (Reliability)** | **NFR-REL-001** | Độ sẵn sàng hoạt động của hệ thống eKYC Gateway đạt tối thiểu 99.9% (Uptime 24/7). |
| | **NFR-REL-002** | Tỷ lệ xử lý lỗi giao dịch hệ thống nội bộ (System Error Rate) phải nhỏ hơn 0.5%. |
| **Khả năng mở rộng** | **NFR-SCA-001** | Hệ thống hỗ trợ xử lý tối thiểu 500 yêu cầu đồng thời (Concurrently Users) và khả năng xử lý lên đến 15,000 lượt mở tài khoản/ngày. |

---

## 4. USER STORIES (PHÂN LOẠI THEO EPIC)

### Epic 1: Đăng ký & Xác thực OTP (Onboarding & OTP Verification)
#### US-01: Xác thực số điện thoại sở hữu
> **As a** Khách hàng mới,  
> **I want** nhập số điện thoại và nhận mã xác thực OTP qua SMS để xác nhận quyền sở hữu số điện thoại,  
> **So that** tôi có thể thiết lập phương thức liên lạc hợp lệ với ngân hàng.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Khi khách hàng nhập số điện thoại hợp lệ (10 chữ số tại Việt Nam) và chọn đồng ý Điều khoản & Điều kiện, nút gửi OTP được kích hoạt.
> *   **AC 2:** Hệ thống gửi mã OTP gồm 6 chữ số qua tin nhắn SMS tới số điện thoại vừa nhập trong vòng 10 giây.
> *   **AC 3:** Trên giao diện hiển thị bộ đếm ngược thời gian hiệu lực của OTP (120 giây).
> *   **AC 4:** Nếu nhập đúng mã OTP trong thời gian hiệu lực, hệ thống chuyển sang bước quét giấy tờ CCCD.
> *   **AC 5:** Nếu nhập sai mã OTP quá 3 lần liên tiếp, phiên giao dịch bị khóa. Hệ thống hiển thị thông báo khóa phiên trong 15 phút.

---

### Epic 2: Định danh điện tử (eKYC & Biometrics Verification)
#### US-02: Đọc dữ liệu chip CCCD qua kết nối NFC
> **As a** Khách hàng mới,  
> **I want** quét thẻ CCCD gắn chip bằng tính năng quét NFC trên điện thoại,  
> **So that** thông tin định danh chính xác và chữ ký số gốc của tôi từ Bộ Công an được trích xuất tự động và an toàn.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Hệ thống hiển thị màn hình hướng dẫn chi tiết cách đặt thẻ CCCD sát đầu đọc NFC của điện thoại tùy theo dòng máy (iOS/Android).
> *   **AC 2:** Khi kết nối NFC được thiết lập, ứng dụng thực hiện đọc thông tin đã mã hóa trên chip bảo mật của thẻ CCCD.
> *   **AC 3:** Dữ liệu trích xuất thành công phải bao gồm: Họ và tên, Ngày sinh, Số định danh cá nhân, Ngày cấp, Ngày hết hạn, Quê quán, Địa chỉ thường trú và ảnh chân dung kỹ thuật số chất lượng cao lưu trong chip.
> *   **AC 4:** Hệ thống tự động gửi chữ ký số của thẻ chip lên hệ thống C06 để xác thực tính toàn vẹn của dữ liệu thẻ (chống việc sửa đổi nội dung chip).
> *   **AC 5:** Nếu đọc NFC lỗi quá 3 lần hoặc dữ liệu chữ ký số không hợp lệ, hệ thống tự động từ chối giao dịch trực tuyến và hiển thị thông tin chỉ dẫn ra quầy giao dịch gần nhất.

#### US-03: Xác thực khuôn mặt Liveness Check và Face Matching
> **As a** Khách hàng mới,  
> **I want** thực hiện quét camera khuôn mặt thời gian thực để đối chiếu sinh trắc học với ảnh lưu trong chip CCCD,  
> **So that** ngân hàng xác thực được tôi là chủ nhân thực sự của giấy tờ và đang thao tác mở tài khoản thực tế.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Hệ thống yêu cầu quyền truy cập camera trước của điện thoại và hiển thị khung hình định vị khuôn mặt.
> *   **AC 2:** Hệ thống thực hiện Passive Liveness Check (chụp hình và phân tích bề mặt da, chiều sâu để chống giả mạo) trong thời gian dưới 2 giây.
> *   **AC 3:** Sau khi vượt qua Liveness Check, hệ thống tự động so khớp hình ảnh khuôn mặt quét thực tế với ảnh chân dung trích xuất từ chip CCCD gốc.
> *   **AC 4:** Nếu tỷ lệ so khớp hình ảnh đạt từ 98% trở lên, hệ thống đánh dấu trạng thái "Hợp lệ" và chuyển sang bước tiếp theo.
> *   **AC 5:** Nếu tỷ lệ so khớp khuôn mặt < 98% hoặc phát hiện dấu hiệu giả mạo sinh trắc học (Liveness fail), hệ thống tự động lưu vết rủi ro và thông báo từ chối mở tài khoản trực tuyến.

---

### Epic 3: Kiểm soát rủi ro & Tuân thủ (Risk Check & AML Compliance)
#### US-04: Tự động kiểm tra danh sách đen phòng chống rửa tiền và chống trùng lặp thông tin định danh
> **As a** Hệ thống eKYC Gateway,  
> **I want** tự động truy vấn thông tin định danh khách hàng trên cơ sở dữ liệu AML/PEP/Blacklist và đối chiếu thông tin tài khoản hiện hữu,  
> **So that** đảm bảo khách hàng mới không vi phạm các chính sách phòng chống rửa tiền và không đăng ký tài khoản thanh toán trùng lặp.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Hệ thống tự động kiểm tra số định danh cá nhân (Số CCCD) trong danh sách khách hàng hiện hữu của Core Banking (Deduplication Check). Nếu trùng, dừng luồng mở tài khoản mới và thông báo khách hàng đã có tài khoản.
> *   **AC 2:** Hệ thống tự động gửi thông tin Họ tên, Ngày sinh, Số CCCD tới hệ thống AML & Compliance để thực hiện kiểm tra Blacklist, danh sách cấm vận, danh sách PEP.
> *   **AC 3:** Nếu có kết quả trùng khớp (AML Hit) hoặc rủi ro cao, hệ thống ghi nhận log cảnh báo và ngầm từ chối giao dịch, hiển thị thông báo lỗi hệ thống chung cho khách hàng.
> *   **AC 4:** Thời gian thực hiện các bước kiểm tra rủi ro tự động phải diễn ra dưới 2 giây.

---

### Epic 4: Cấp tài khoản tự động (Straight-Through Processing Account Provisioning)
#### US-05: Khởi tạo thông tin khách hàng và số tài khoản tự động trên Core Banking
> **As a** Hệ thống eKYC Gateway,  
> **I want** gọi API đến Core Banking để tự động đăng ký CIF mới và tạo số tài khoản thanh toán cho khách hàng hợp lệ,  
> **So that** khách hàng sở hữu tài khoản sử dụng ngay mà không cần nhân viên ngân hàng can thiệp thủ công.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Khi tất cả các bước xác thực sinh trắc học và kiểm tra rủi ro đều hợp lệ, eKYC Gateway tự động gọi API khởi tạo CIF (Customer Information File) trên ABC Core bằng các thông tin cá nhân lấy từ chip CCCD.
> *   **AC 2:** Ngay sau khi có CIF, hệ thống gọi tiếp API khởi tạo tài khoản thanh toán VND trực tuyến cho khách hàng.
> *   **AC 3:** Hệ thống liên kết số điện thoại đăng ký của khách hàng làm số tài khoản thanh toán hoặc tạo số tài khoản theo thuật toán mặc định của ABC Bank.
> *   **AC 4:** Quá trình tạo CIF và Số tài khoản phải hoàn toàn tự động, hoàn thành trong thời gian < 3 giây và phản hồi thông tin số tài khoản về Mobile App.

#### US-06: Kích hoạt dịch vụ Ngân hàng số và gửi thông tin đăng nhập thành công
> **As a** Khách hàng mới đã mở tài khoản thành công,  
> **I want** nhận thông tin số tài khoản và mật khẩu đăng nhập dịch vụ Ngân hàng số tạm thời,  
> **So that** tôi có thể đăng nhập vào ứng dụng và bắt đầu giao dịch trực tuyến ngay lập tức.
>
> **Acceptance Criteria (AC):**
> *   **AC 1:** Khi tạo tài khoản thành công, hệ thống gửi một SMS thông báo chào mừng khách hàng, trong đó chứa Số tài khoản mới mở và đường dẫn tải ứng dụng (nếu cần).
> *   **AC 2:** Đồng thời, một tin nhắn SMS/Email chứa tên đăng nhập (thường là số điện thoại) và mật khẩu tạm thời được gửi riêng biệt bảo mật đến thông tin liên hệ của khách hàng.
> *   **AC 3:** Lần đầu đăng nhập bằng mật khẩu tạm thời, hệ thống bắt buộc khách hàng phải thực hiện đổi mật khẩu mới để đảm bảo an toàn bảo mật.

---

## 5. CHI TIẾT USE CASES (USE CASE SPECIFICATION)

### UC-01: Đăng ký số điện thoại và xác thực OTP

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Đăng ký số điện thoại và xác thực OTP |
| **ID** | UC-01 |
| **Mô tả ngắn** | Khách hàng nhập số điện thoại muốn đăng ký, nhận và nhập mã xác thực OTP gửi qua SMS để xác minh số điện thoại chính chủ. |
| **Tác nhân (Actors)**| Khách hàng, ABC Mobile App, eKYC Gateway, SMS Gateway |
| **Điều kiện tiên quyết**| Khách hàng đã cài đặt ứng dụng ABC Mobile App và thiết bị có kết nối mạng Internet ổn định. |
| **Luồng sự kiện chính (Main Flow)** | 1. Khách hàng mở ứng dụng, chọn tính năng "Mở tài khoản trực tuyến".<br>2. Ứng dụng hiển thị màn hình nhập Số điện thoại và điều khoản sử dụng.<br>3. Khách hàng nhập số điện thoại và nhấn xác nhận đồng ý điều khoản.<br>4. Ứng dụng gửi yêu cầu sinh OTP lên eKYC Gateway.<br>5. eKYC Gateway tạo mã OTP ngẫu nhiên (6 chữ số) có hiệu lực 120 giây và yêu cầu SMS Gateway gửi tin nhắn.<br>6. SMS Gateway gửi tin nhắn chứa OTP đến điện thoại Khách hàng.<br>7. Ứng dụng hiển thị màn hình nhập mã OTP và đếm ngược thời gian.<br>8. Khách hàng nhập đúng mã OTP nhận được.<br>9. Ứng dụng gửi mã OTP lên eKYC Gateway để kiểm tra đối chiếu.<br>10. eKYC Gateway phản hồi mã OTP hợp lệ. Ứng dụng chuyển sang bước tiếp theo. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Alt 1: Khách hàng yêu cầu gửi lại OTP (Resend OTP):**<br>- Tại bước 7, sau 60 giây bộ đếm ngược chạy, nút "Gửi lại OTP" được kích hoạt.<br>- Khách hàng bấm "Gửi lại OTP". Hệ thống gửi mã OTP mới và cập nhật lại thời gian đếm ngược về 120 giây (tối đa 3 lần gửi lại).<br><br>**Exc 1: Mã OTP bị hết hiệu lực:**<br>- Tại bước 8, khách hàng nhập OTP sau khi bộ đếm ngược về 0.<br>- Hệ thống báo mã OTP hết hạn và yêu cầu thực hiện gửi lại OTP từ đầu.<br><br>**Exc 2: Khách hàng nhập sai mã OTP:**<br>- Khách hàng nhập sai mã.<br>- Hệ thống thông báo lỗi: "Mã OTP không chính xác. Số lần thử còn lại: X/3".<br>- Nếu sai quá 3 lần liên tiếp, hệ thống khóa đăng ký đối với số điện thoại này trong 15 phút. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Số điện thoại của khách hàng đã được xác minh thành công. Hệ thống cho phép chuyển sang bước quét CCCD qua NFC. |

---

### UC-02: Đọc thẻ chip CCCD bằng công nghệ NFC

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Đọc thẻ chip CCCD bằng công nghệ NFC |
| **ID** | UC-02 |
| **Mô tả ngắn** | Khách hàng thực hiện áp thẻ CCCD gắn chip vào khu vực đầu đọc NFC của thiết bị di động để quét và giải mã thông tin cá nhân cũng như xác thực tính toàn vẹn của thẻ với Bộ Công an. |
| **Tác nhân (Actors)**| Khách hàng, ABC Mobile App, eKYC Gateway, Hệ thống C06 (Bộ Công an) |
| **Điều kiện tiên quyết**| Thiết bị di động của khách hàng có hỗ trợ NFC và tính năng NFC đã được bật. Số điện thoại đã được xác thực ở UC-01. |
| **Luồng sự kiện chính (Main Flow)** | 1. Ứng dụng hướng dẫn khách hàng các bước đặt thẻ CCCD nằm cố định dưới mặt sau của điện thoại.<br>2. Khách hàng thực hiện áp thẻ CCCD vào điện thoại và nhấn "Bắt đầu quét".<br>3. Ứng dụng khởi động đầu đọc NFC và thực hiện đọc dữ liệu từ chip bảo mật của CCCD.<br>4. Ứng dụng đọc thành công các nhóm thông tin dữ liệu (MRZ, thông tin cá nhân định danh, chữ ký số bảo mật của Bộ Công an và hình chân dung gốc lưu trong chip).<br>5. Ứng dụng mã hóa toàn bộ dữ liệu đọc được và gửi lên eKYC Gateway.<br>6. eKYC Gateway gửi chữ ký số của thẻ cùng dữ liệu liên quan sang hệ thống xác thực C06 (Bộ Công an).<br>7. Hệ thống C06 trả lời kết quả chữ ký số hợp lệ và dữ liệu thẻ không bị can thiệp, chỉnh sửa giả mạo.<br>8. eKYC Gateway phản hồi thông tin CCCD hợp lệ về ứng dụng và lưu thông tin vào bộ nhớ tạm của phiên giao dịch. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Exc 1: Thiết bị không hỗ trợ NFC:**<br>- Hệ thống phát hiện thiết bị không có phần cứng NFC.<br>- Tự động hiển thị màn hình thông báo từ chối luồng mở trực tuyến tự động và hướng dẫn khách hàng ra quầy để thực hiện định danh trực tiếp.<br><br>**Exc 2: Kết nối quét NFC bị gián đoạn giữa chừng:**<br>- Khách hàng di chuyển thẻ CCCD ra khỏi đầu đọc trước khi quá trình quét hoàn tất.<br>- Ứng dụng thông báo: "Kết nối bị gián đoạn. Vui lòng giữ cố định thẻ CCCD và điện thoại và thử lại".<br>- Khách hàng được thử lại tối đa 3 lần quét. Nếu đều thất bại, hệ thống dừng quy trình và hướng dẫn ra quầy giao dịch gần nhất.<br><br>**Exc 3: Hệ thống C06 xác định dữ liệu thẻ giả mạo hoặc không trùng khớp:**<br>- Hệ thống C06 phản hồi chữ ký số không hợp lệ (dấu hiệu ghi đè dữ liệu chip giả mạo).<br>- eKYC Gateway lập tức khóa giao dịch, ghi nhận log gian lận bảo mật và thông báo từ chối dịch vụ cho khách hàng. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Thông tin pháp lý gốc của khách hàng được trích xuất chính xác từ Bộ Công an và được xác minh tính toàn vẹn 100%. |

---

### UC-03: Xác thực khuôn mặt Liveness Check và Face Matching

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Xác thực khuôn mặt Liveness Check và Face Matching |
| **ID** | UC-03 |
| **Mô tả ngắn** | Khách hàng quét khuôn mặt qua camera trước của thiết bị. Hệ thống thực hiện kiểm tra tính sống chống giả mạo sinh trắc học và so khớp khuôn mặt đó với ảnh gốc lấy từ chip CCCD ở bước NFC. |
| **Tác nhân (Actors)**| Khách hàng, ABC Mobile App, eKYC Gateway, Liveness & Face Matching Service |
| **Điều kiện tiên quyết**| Thông tin hình ảnh gốc của khách hàng từ chip CCCD đã được trích xuất thành công ở UC-02. Camera trước hoạt động bình thường. |
| **Luồng sự kiện chính (Main Flow)** | 1. Ứng dụng hiển thị màn hình hướng dẫn quét khuôn mặt (yêu cầu không đeo kính râm, không đội mũ, đảm bảo đủ ánh sáng).<br>2. Khách hàng đưa khuôn mặt vào trong vòng tròn định vị trên camera trước.<br>3. Ứng dụng tự động ghi nhận luồng hình ảnh/video của khuôn mặt thời gian thực và thực hiện Passive Liveness Check.<br>4. Ứng dụng gửi hình ảnh khuôn mặt đã kiểm tra thực thể sống lên eKYC Gateway.<br>5. eKYC Gateway chuyển tiếp hình ảnh khuôn mặt thực tế và ảnh chân dung gốc trích xuất từ chip CCCD đến dịch vụ Face Matching.<br>6. Dịch vụ Face Matching tính toán khoảng cách các điểm đặc trưng khuôn mặt và phản hồi kết quả: Tỷ lệ so khớp đạt 98.5% (đạt ngưỡng tối thiểu >= 98%).<br>7. eKYC Gateway cập nhật trạng thái xác thực khuôn mặt thành công và cho phép chuyển sang bước kế tiếp. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Exc 1: Khách hàng không vượt qua bước kiểm tra tính sống (Liveness Fail):**<br>- Hệ thống phát hiện hình ảnh cung cấp là ảnh chụp lại màn hình, ảnh in giấy, hoặc video/Deepfake giả mạo khuôn mặt.<br>- eKYC Gateway ghi nhận lỗi gian lận sinh trắc học, từ chối mở tài khoản trực tiếp và thông báo lỗi hiển thị cho khách hàng.<br><br>**Exc 2: Tỷ lệ so khớp khuôn mặt không đạt yêu cầu (< 98%):**<br>- Do điều kiện ánh sáng kém, góc chụp hoặc khuôn mặt thực tế có thay đổi lớn so với thời điểm làm CCCD, tỷ lệ khớp khuôn mặt chỉ đạt 94%.<br>- Hệ thống hiển thị thông báo: "Khuôn mặt không trùng khớp với giấy tờ tùy thân. Vui lòng di chuyển ra khu vực đủ ánh sáng, tháo kính/khẩu trang và thử lại".<br>- Khách hàng được thực hiện quét khuôn mặt tối đa 3 lần. Nếu cả 3 lần tỷ lệ so khớp đều dưới 98%, hệ thống tự động từ chối luồng đăng ký online và đề xuất khách hàng ra chi nhánh gần nhất để xác thực. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Sinh trắc học khuôn mặt của khách hàng được xác minh trùng khớp hoàn toàn với giấy tờ gốc. |

---

### UC-04: Kiểm tra Danh sách đen (AML & Blacklist Check)

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Kiểm tra Danh sách đen (AML & Blacklist Check) |
| **ID** | UC-04 |
| **Mô tả ngắn** | Hệ thống tự động truy vấn thông tin khách hàng trên hệ thống kiểm soát rủi ro để phát hiện trùng lặp danh tính và phòng chống rửa tiền, tài trợ khủng bố. |
| **Tác nhân (Actors)**| eKYC Gateway, AML & Compliance System, Core Banking System (ABC Core) |
| **Điều kiện tiên quyết**| Thông tin định danh cá nhân (Số CCCD, họ tên, ngày sinh) đã được xác minh hợp lệ từ bước quét NFC và xác thực khuôn mặt thành công. |
| **Luồng sự kiện chính (Main Flow)** | 1. eKYC Gateway gọi API kiểm tra chống trùng lặp danh tính (Deduplication Check) đến ABC Core dựa trên số CCCD.<br>2. ABC Core phản hồi không tìm thấy thông tin trùng lặp (khách hàng chưa từng có tài khoản tại ABC Bank).<br>3. eKYC Gateway tự động gọi API kiểm soát tuân thủ đến hệ thống AML & Compliance System, truyền các tham số: Họ và tên, Ngày sinh, Số CCCD.<br>4. AML & Compliance System quét cơ sở dữ liệu Blacklist (Danh sách đen của ABC Bank), AML (Anti-Money Laundering list), Sanctions List (Danh sách cấm vận) và PEP (Danh sách chính trị gia).<br>5. AML & Compliance System phản hồi kết quả: Khách hàng không nằm trong danh sách đen và thuộc nhóm phân loại rủi ro thấp (Low Risk).<br>6. eKYC Gateway ghi nhận trạng thái kiểm tra rủi ro hợp lệ và chuẩn bị cho luồng cấp tài khoản tự động. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Alt 1: Phát hiện thông tin định danh đã có CIF trên hệ thống (Deduplication Hit):**<br>- Tại bước 2, ABC Core phản hồi số CCCD này đã gắn liền với một mã CIF hoạt động hoặc tạm khóa tại ngân hàng.<br>- eKYC Gateway từ chối tạo CIF mới, chuyển hướng ứng dụng hiển thị thông báo khách hàng đã có tài khoản và hướng dẫn khách hàng sử dụng dịch vụ khôi phục tài khoản hiện hữu.<br><br>**Exc 1: Khách hàng nằm trong danh sách đen rửa tiền hoặc PEP rủi ro cao:**<br>- Hệ thống AML & Compliance System trả về kết quả trùng khớp (AML/PEP Hit) ở mức độ rủi ro cao.<br>- eKYC Gateway lập tức khóa giao dịch, tạo nhãn cảnh báo đỏ (Red Flag) gửi về hệ thống giám sát rủi ro của ngân hàng.<br>- Ứng dụng di động hiển thị thông báo lỗi hệ thống chung để ngăn chặn việc dò tìm lỗi bảo mật của kẻ xấu. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Khách hàng được xác nhận đủ điều kiện pháp lý và an toàn rủi ro để ngân hàng cấp tài khoản tự động. |

---

### UC-05: Tự động tạo mã CIF và cấp số tài khoản thanh toán (STP Provisioning)

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Tự động tạo mã CIF và cấp số tài khoản thanh toán |
| **ID** | UC-05 |
| **Mô tả ngắn** | Hệ thống tự động tạo mã CIF và số tài khoản thanh toán cho khách hàng trên Core Banking mà không cần bất kỳ phê duyệt thủ công nào từ phía ngân hàng. |
| **Tác nhân (Actors)**| eKYC Gateway, Core Banking System (ABC Core) |
| **Điều kiện tiên quyết**| Khách hàng đã vượt qua tất cả các bước xác thực sinh trắc học và kiểm tra tuân thủ rủi ro (UC-01 đến UC-04). |
| **Luồng sự kiện chính (Main Flow)** | 1. eKYC Gateway thu thập tất cả thông tin cá nhân hợp lệ đã xác thực của khách hàng.<br>2. eKYC Gateway gọi API tạo mới CIF (Create Customer Information File) trên ABC Core.<br>3. ABC Core thực hiện tạo mã CIF mới thành công và trả về mã định danh khách hàng.<br>4. eKYC Gateway tiếp tục gọi API tạo tài khoản thanh toán VND liên kết với mã CIF vừa tạo.<br>5. ABC Core tự động phân bổ số tài khoản thanh toán mới theo định dạng quy định của ABC Bank.<br>6. ABC Core kích hoạt trạng thái hoạt động (Active) cho số tài khoản vừa tạo.<br>7. ABC Core phản hồi thông tin Số tài khoản thành công về eKYC Gateway.<br>8. eKYC Gateway ghi nhận giao dịch thành công và chuyển thông tin sang bước thông báo cho khách hàng. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Exc 1: Hệ thống Core Banking gặp sự cố không phản hồi (Downtime/Timeout):**<br>- Khi gọi API tại bước 2 hoặc bước 4, hệ thống Core Banking không phản hồi trong vòng 10 giây hoặc trả về mã lỗi hệ thống.<br>- eKYC Gateway thực hiện cơ chế tự động thử lại (Retry Mechanism) tối đa 3 lần.<br>- Nếu sau 3 lần vẫn lỗi, hệ thống ghi nhận giao dịch lỗi hệ thống, tự động hoàn trả (Rollback) các bước đã thực hiện (nếu có).<br>- Ứng dụng hiển thị thông báo lỗi kỹ thuật và đề nghị khách hàng thử lại sau ít phút hoặc liên hệ Hotline hỗ trợ kỹ thuật. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Khách hàng đã được tạo CIF định danh và sở hữu một tài khoản thanh toán hoạt động chính thức trên hệ thống Core Banking của ABC Bank. |

---

### UC-06: Tự động kích hoạt dịch vụ Ngân hàng số và gửi thông tin đăng nhập

| Trường thông tin | Chi tiết đặc tả |
| :--- | :--- |
| **Tên Use Case** | Tự động kích hoạt dịch vụ Ngân hàng số và gửi thông tin đăng nhập |
| **ID** | UC-06 |
| **Mô tả ngắn** | Hệ thống tự động kích hoạt tài khoản Digital Banking cho khách hàng và gửi thông tin tài khoản kèm mật khẩu đăng nhập tạm thời qua kênh SMS bảo mật để khách hàng sử dụng ngay. |
| **Tác nhân (Actors)**| Khách hàng, eKYC Gateway, Core Banking System, SMS Gateway, ABC Mobile App |
| **Điều kiện tiên quyết**| CIF và Số tài khoản thanh toán đã được tạo thành công trên hệ thống ở UC-05. |
| **Luồng sự kiện chính (Main Flow)** | 1. eKYC Gateway gọi API đăng ký dịch vụ Ngân hàng số (E-Banking Enrolment) cho CIF của khách hàng trên hệ thống quản lý người dùng.<br>2. Hệ thống tạo tên đăng nhập (chính là số điện thoại của khách hàng) và mật khẩu tạm thời ngẫu nhiên.<br>3. eKYC Gateway yêu cầu SMS Gateway gửi một tin nhắn chào mừng kèm số tài khoản mới mở.<br>4. Đồng thời, eKYC Gateway yêu cầu SMS Gateway gửi một tin nhắn bảo mật chứa mật khẩu đăng nhập tạm thời đến số điện thoại khách hàng.<br>5. Ứng dụng Mobile App hiển thị màn hình chúc mừng mở tài khoản thành công, công bố số tài khoản và hướng dẫn khách hàng kiểm tra SMS để lấy mật khẩu đăng nhập lần đầu.<br>6. Khách hàng nhập mật khẩu tạm thời để đăng nhập lần đầu vào app.<br>7. Hệ thống tự động bắt buộc khách hàng phải đổi sang mật khẩu mới trước khi truy cập vào màn hình trang chủ của ứng dụng. |
| **Luồng sự kiện phụ (Alternative / Exception Flows)** | **Exc 1: Lỗi gửi SMS mật khẩu tạm thời:**<br>- Hệ thống SMS Gateway gặp lỗi kỹ thuật hoặc nghẽn mạng khiến tin nhắn mật khẩu tạm thời không tới được máy khách hàng sau 5 phút.<br>- Khách hàng bấm nút "Chưa nhận được thông tin mật khẩu" trên màn hình thành công của App.<br>- Hệ thống eKYC Gateway sinh lại mật khẩu tạm thời mới và yêu cầu SMS gửi lại.<br><br>**Exc 2: Khách hàng không thực hiện đổi mật khẩu đăng nhập lần đầu:**<br>- Tại bước 7, khách hàng đăng nhập thành công bằng mật khẩu tạm thời nhưng cố tình đóng ứng dụng hoặc bỏ qua bước đổi mật khẩu.<br>- Trong các lần truy cập tiếp theo, hệ thống tiếp tục chặn giao dịch và giữ màn hình yêu cầu đổi mật khẩu cho đến khi khách hàng hoàn tất việc đổi mật khẩu. |
| **Kết quả sau khi hoàn thành (Post-conditions)** | Dịch vụ Ngân hàng số của khách hàng đã được kích hoạt, mật khẩu tạm thời được đổi thành mật khẩu cá nhân an toàn. Khách hàng bắt đầu thực hiện các giao dịch tài chính. |

---

## 6. CÁC GIẢ ĐỊNH VÀ QUY TẮC NGHIỆP VỤ (ASSUMPTIONS & RULES)

### 6.1. Giả định hệ thống (System Assumptions)
*   **Hạ tầng phần cứng thiết bị khách hàng:** Mặc định điện thoại của khách hàng có camera hoạt động tốt với độ phân giải tối thiểu 5 Megapixels, có kết nối internet ổn định (3G/4G/5G/Wifi) và có hỗ trợ chip NFC phục vụ quét thẻ CCCD. Thiết bị không nằm trong trạng thái bẻ khóa bảo mật hệ điều hành (No Jailbreak/Rooted).
*   **Tính sẵn sàng của các cổng tích hợp bên thứ ba:** Hệ thống C06 (Bộ Công an) và SMS Gateway hoạt động liên tục với Uptime tối thiểu 99.9% để không làm gián đoạn luồng xử lý thời gian thực của ngân hàng.
*   **Tính pháp lý của Cơ sở dữ liệu quốc gia:** Dữ liệu hình ảnh và thông tin của công dân trên Cơ sở dữ liệu quốc gia (Bộ Công an) là chính xác và luôn sẵn sàng để đối chiếu trực tuyến.

### 6.2. Quy tắc nghiệp vụ bắt buộc (Business Rules)

| Mã quy tắc | Tên quy tắc | Nội dung đặc tả quy tắc nghiệp vụ |
| :--- | :--- | :--- |
| **BR-001** | **Ngưỡng so khớp khuôn mặt (Face Match)** | Tỷ lệ khớp điểm sinh trắc học giữa ảnh chân dung quét trực tiếp (sau khi vượt qua Liveness Check) và ảnh gốc lưu trữ trong chip CCCD phải **đạt tối thiểu 98%**. Nếu dưới 98%, hệ thống tự động từ chối giao dịch trực tuyến và hướng dẫn khách hàng ra quầy. |
| **BR-002** | **Độ tuổi mở tài khoản** | Khách hàng phải có độ tuổi **từ đủ 18 tuổi trở lên** tại thời điểm đăng ký mở tài khoản (tính chính xác theo Ngày/Tháng/Năm sinh trích xuất từ dữ liệu chip CCCD gốc đối chiếu với ngày hiện tại). |
| **BR-003** | **Thời hạn sử dụng giấy tờ** | Thẻ CCCD gắn chip phải **còn hạn sử dụng** tại ngày thực hiện đăng ký (ngày hiện tại phải nhỏ hơn ngày hết hạn của CCCD được giải mã từ chip). |
| **BR-004** | **Quốc tịch khách hàng** | Khách hàng mở tài khoản trực tuyến qua eKYC tại ABC Bank bắt buộc phải có quốc tịch **Việt Nam**. |
| **BR-005** | **Hạn mức tài khoản eKYC** | Theo Thông tư 16/2020/TT-NHNN, tổng hạn mức giao dịch qua tài khoản thanh toán mở bằng eKYC không vượt quá **100 triệu đồng/tháng/khách hàng**. Hệ thống tự động cấu hình hạn mức này ngay khi tạo tài khoản thành công. |
| **BR-006** | **Chống trùng lặp tài khoản (Dedup)** | Một số định danh cá nhân (Số CCCD) chỉ được phép liên kết duy nhất với **01 mã định danh khách hàng (CIF) hoạt động** tại ABC Bank. Không cho phép tạo CIF mới cho khách hàng cũ. |
| **BR-007** | **Zero Manual Approval (Quy tắc STP)** | Bất kỳ bước kiểm tra xác thực hoặc rủi ro nào trả về kết quả lỗi hoặc không đạt chuẩn bảo mật/pháp lý đều phải **tự động kết thúc phiên và từ chối cấp tài khoản**. Tuyệt đối không cho phép tạo hồ sơ chờ phê duyệt thủ công của nhân viên Back-office để đảm bảo mục tiêu Zero Manual Operation. |
