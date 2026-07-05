| TC ID | Chức năng              | Input                                 | Expected Result  | Loại     |
| ----- | ---------------------- | ------------------------------------- | ---------------- | -------- |
| TC001 | Đăng ký                | Dữ liệu hợp lệ                        | ACTIVE/PENDING   | Positive |
| TC002 | fullName rỗng          | ""                                    | Validation Error | Negative |
| TC003 | phone rỗng             | ""                                    | Validation Error | Negative |
| TC004 | email sai              | abc.com                               | Validation Error | Negative |
| TC005 | citizenId 11 số        | 12345678901                           | Validation Error | Boundary |
| TC006 | citizenId 13 số        | 1234567890123                         | Validation Error | Boundary |
| TC007 | citizenId chứa chữ     | 12345ABC7890                          | Validation Error | Negative |
| TC008 | phone 9 số             | 091234567                             | Validation Error | Boundary |
| TC009 | phone 11 số            | 09123456789                           | Validation Error | Boundary |
| TC010 | citizenId đã tồn tại   | 001234567890                          | Duplicate Error  | Negative |
| TC011 | fullName dài 256 ký tự | ...                                   | Validation Error | Boundary |
| TC012 | email trùng            | [abc@gmail.com](mailto:abc@gmail.com) | Duplicate Error  | Negative |
| TC013 | email hợp lệ           | [abc@gmail.com](mailto:abc@gmail.com) | Success          | Positive |
| TC014 | phone hợp lệ           | 0987654321                            | Success          | Positive |
| TC015 | citizenId hợp lệ       | 001234567890                          | Success          | Positive |
