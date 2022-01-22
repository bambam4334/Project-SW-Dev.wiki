# User Flow

# UI Flow

# Acceptance Tests
| Case No. | Case name | Case description | input(int(length=13)) | input(int(length=3)) | input(String()) | input(String(length=5)) | Expected result | Test Result
|  :---:  | :---  | :---  | :---  | :---  | :---  | :---:  | :---  | :---  |
| 1  | Payment Success  | ชำระเงินสำเร็จ | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินเสร็จสิ้นแล้ว | Show Main Page  - "Add purchase books to bookshelf" |
| 2  | Payment Failed| ชำระเงินล้มเหลว CVV ไม่ถูกต้อง | 1234567899 | 502 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |