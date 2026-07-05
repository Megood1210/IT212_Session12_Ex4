Act as a Senior QA Engineer với hơn 10 năm kinh nghiệm kiểm thử hệ thống Ngân hàng số.

## Bối cảnh
Hệ thống ABC Digital Bank đã hoàn thành chức năng "Đăng ký mở tài khoản cơ bản".

API:

POST /api/accounts/register

Request:

- fullName
- phone
- email
- citizenId

Response:

- accountId
- accountNumber
- status

Service và Controller đã được triển khai bằng Java Spring Boot.

## Nhiệm vụ

Thực hiện đồng thời 3 tác vụ sau.

==================================================

PHẦN 1 - Sinh Test Case

Phân tích từng trường:

- fullName
- phone
- email
- citizenId

Sinh bảng Test Case gồm các cột:

- Test Case ID
- Chức năng
- Điều kiện
- Input
- Expected Result
- Priority

Bao gồm đầy đủ:

1. Positive Test Cases

2. Negative Test Cases

- null
- rỗng
- sai định dạng
- email không hợp lệ
- citizenId không đủ 12 số
- citizenId chứa chữ
- phone sai định dạng
- trùng citizenId

3. Boundary Test Cases

- fullName quá dài
- phone thiếu số
- phone thừa số
- citizenId 11 số
- citizenId 13 số

==================================================

PHẦN 2 - Sinh Mock Data

Sinh 50 dòng dữ liệu CSV.

Định dạng:

fullName,phone,email,citizenId

Yêu cầu:
- tên Việt Nam
- email hợp lệ
- đầu số VN (03,05,07,08,09)
- citizenId đúng 12 số
- không trùng citizenId


PHẦN 3 - Sinh Unit Test

Dựa trên Service và Controller của bài trước.

Sinh:

- AccountServiceTest
- AccountControllerTest

Sử dụng

- JUnit 5
- Mockito
- @Mock
- @InjectMocks
- MockMvc

Bao phủ:

- đăng ký thành công
- email sai
- citizenId sai
- citizenId trùng
- phone sai
- validate lỗi
- repository throw exception

Có JavaDoc và comment tiếng Việt.

Định dạng đầu ra

1. Markdown Table Test Cases

2. CSV Mock Data

3. Java Unit Test