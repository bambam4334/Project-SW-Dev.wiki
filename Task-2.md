#  User Flow

 # UI Flow
<img src="https://ibb.co/8B0vwj7src="https://ibb.co/8B0vwj7" width="250" height="90"/>
 # Acceptance Tests
| Case No. | Case name | Case description | input(int(length=13)) | input(int(length=3)) | input(String()) | input(String(length=5)) | Expected result | Test Result
|  :---:  | :---  | :---  | :---  | :---  | :---  | :---:  | :---  | :---  |
| 1  | Payment Success  | ชำระเงินสำเร็จ | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินเสร็จสิ้นแล้ว | Show Main Page  - "Add purchase books to bookshelf" |
| 2  | Payment Failed| ชำระเงินล้มเหลว CVV ไม่ถูกต้อง | 1234567899 | 502 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 3  | Payment Failed| ชำระเงินล้มเหลว เลขบัตร ไม่ถูกต้อง | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 4  | Payment Failed| ชื่อไม่ถูกต้อง | 1234567899 | 541 | Miss Supwee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 5  | Payment Failed| ปีหมดอายุไม่ถูกต้อง | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/23 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |