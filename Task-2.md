# Read like a Book
    คือเว็บสำหรับเช่าหนังสือออนไลน์ให้ผู้ใช้สามารถเช่าอ่านหนังสือในรูปแบบ e-Book โดยมีหน้าหลักๆ 6 หน้าดังนี้
1. Flow Add Book To A Cart
2. Flow Add From Wishlists
3. Flow Delete From Wishlists
4. Flow Payment
5. Flow Read A Book
6. Flow Search Book
7. Flow View Book Info
8. Flow View Category
9. Flow View My Books
10. Flow View My Wishlists
11. Flow View New Coming
12. Flow View Recommended
------------------------
## 1. Flow Add Book To A Cart



### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20add%20book%20to%20a%20cart.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>

   
### UI Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20add%20book%20to%20cart.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20add%20book%20to%20cart.png" width="900" height="400"/>

    1. สามารถเพิ่มรายการหนังสือที่ต้องการไปที่ตะกร้าสินค้าด้วยการกดปุ่มคำว่า"เพิ่มในตะกร้า"
    2.รายการหนังสือที่ถูกเลือกจะเพิ่มเข้าไปที่ตะกร้าโดยสามารถดูจำนวนได้ที่ไอค่อนตะกร้าด้านบนที่ตำแหน่ง Navigation Bar

### Technical
##### Frontend
<img src="https://i.ibb.co/C2qGMry/1.jpg" data-canonical-src="https://i.ibb.co/C2qGMry/1.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBookIntroByNew : แสดงข้อมูลเบื้องต้นหนังสือทั้งหมดที่เข้ามาใหม่
	- Method [GET] Return [JSON] GetBookIntroByRecommend : แสดงข้อมูลเบื้องต้นหนังสือทั้งหมดที่แนะนำ
	- Method [GET] Return [JSON] GetBookIntroByCategory : แสดงข้อมูลเบื้องต้นหนังสือทั้งหมดตามหมวดหมู่ที่เลือก
- __System Testing__
- __Deploy__ - Heroku

##### Backend
<img src="https://i.ibb.co/k0fG1Wx/2.jpg" data-canonical-src="https://i.ibb.co/k0fG1Wx/2.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book

### Acceptance Test

| Case No.  | Case Name | Case description  | input(String()) | Expected result | Test Result |
| ------------- | ------------- |  ------------- | ------------ | ------------ | ----------- |
| 1 | Search Book Name Success  | ค้นหาชื่อหนังสือที่ต้องการเจอ | บทเรียนรักเส้นทางหัวใจ | แสดงผลหนังสือที่ต้องการหา | Show Main |
| 2 | Search Book Name Failed  | หาชื่อหนังสือไม่เจอ | บทเลียนักเส้นมางกัวใต | แสดงข้อความว่าไม่พบหนังสือที่ต้องการ | Show Main - "Can't find this book"|
| 3 | Add to cart Failed  | นำหนังสือที่ต้องการเข้าตะกร้าไม่สำเร็จ |     -      | แสดงข้อความว่านำหนังสือเข้าตะกร้าไม่สำเร็จเนื่องจากคุณมีอยู่แล้ว | Show Main - "Add to cart failed" |
| 4 | Add to cart Success   | นำหนังสือที่ต้องการเข้าตะกร้าสำเร็จ |    -      | แสดงข้อความว่านำหนังสือเข้าตะกร้าสำเร็จ | Show Main - "Add to cart Success" |
| 5 | Select Book Success  | เลือกดูข้อมูลหนังสือที่ต้องการสำเร็จ |     -      | แสดงหน้าข้อมูลของหนังสือที่เลือก |  Show info  |
------------------------------
## 2. Flow Add To Wishlists

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20add%20from%20wishlists.png?raw=true" data-canonical-src="https://i.ibb.co/tpv71xs/bookinfo.png" width="800" height="400"/>

### UI Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20add%20to%20wishliets.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20add%20to%20wishliets.png" width="900" height="400"/>

    1. การเข้าสู่หน้า wishlist จะมีปุ่มหัวใจบน Navigation Bar โดยมุมขวาบนของ
    2. เมื่อกดเข้าไปแล้วจะเป็นการแสดงหนังสือที่จัดเรียงตามหมวดหมู่โดยจะมาพร้อมกับชื่อเรื่อง,หน้าปก, สำนักพิมพ์, ราคา, ปุ่มหัวใจ, เพิ่มเข้าตะกร้า
    3. ปุ่มหัวใจนั้นมีไว้เพื่อกดเพิ่ม wishlist ให้กับหนังสือเรื่องนั้นๆ
    4. ข้างๆปุ่มหัวใจแล้วก็ยังมีปุ่มเพิ่มเข้าตะกร้าเพื่อที่จะเพิ่มหนังสือนั้นๆเข้าสู่ตะกร้า
    5. จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://i.ibb.co/KKWHPNC/3.jpg" data-canonical-src="https://i.ibb.co/KKWHPNC/3.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBookByName : แสดงข้อมูลหนังสือตามชื่อที่เลือก
- __System Testing__
- __Deploy - Heroku__

##### Backend
<img src="https://i.ibb.co/xs7vLzd/4.jpg" data-canonical-src="https://i.ibb.co/xs7vLzd/4.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book

### Acceptance Test
| Case No.  | Case Name | Case description  | click("เพิ่มในตะกร้า") |  Expected result | Test Result  |
| ------------- | ------------- |  ------------- | ------------ |  ---------- | ------- |
| 1 | Add to Cart Success | Add to Cart Success | นำหนังสือเข้ารถเข็นสำเร็จ | จำนวนเลขขึ้นข้างปุ่มตะกร้า | แสดงข้อความว่าเพิ่มสินค้าในตะกร้าสำเร็จ | Show Book Info Page - "Add to cart Success" |
| 2 | Add to Cart Failed  | นำหนังสือเข้ารถเข็นไม่สำเร็จเพราะมีหนังสือเล่มนี้แล้ว | จำนวนเลขข้างปุ่มตะกร้าไม่เพิ่ม | แสดงข้อความว่าเพิ่มสินค้าในตะกร้าไม่สำเร็จเนื่องจากคุณได้เพิ่มสินค้านี้ไปแล้ว | Show Book Info  Page  - "Add to cart Failed" |
------------------------------
## 3. Flow Delete From Wishlists

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20delete%20from%20wishlists.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>

### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20delete%20from%20wishlists.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20delete%20from%20wishlists.png" width="900" height="400"/>

     1. สามารถเข้าสู่หน้ารายการที่ชื่นชอบได้ด้วยการกดเข้าไปที่รูปไอค่อนหัวใจด้านบนขวา ที่navigaton
     2. เมื่อกดเข้าไปที่ปุ่มสำเร็จแล้วจะเป็นการแสดงหน้าหนังสือที่ชื่นชอบ และสามารถกดเผลี่ยนหนังสือที่ชื่นชอบออกได้ด้วยการกดที่รูปไอค่อนหัวใจ
     3. เมื่อกดที่ไอค่อนหัวใจออกรายการหนังสือที่เราชื่นชอบจะอัพเดท จะนำหนังสือออกไปให้เหลือแค่หนังสือที่เราต้องการ

### Technical
##### Frontend
<img src="https://i.ibb.co/1Q2hxSc/payment-front.jpg"  width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetCart : แสดงข้อมูลหนังสือทั้งหมดที่เก็บไว้ในรถเข็น
	- Method [POST] Return [JSON] BuyBook : ยืนยันการซื้อหนังสือที่เลือก
- __System Testing__
- __Deploy - Heroku__

##### Backend

<img src="https://i.ibb.co/WGqdY4p/payment-back.png"  width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - MyCart

### Acceptance Test
 
| Case No. | Case name | Case description | input(int(length=13)) | input(int(length=3)) | input(String()) | input(String(length=5)) | Expected result | Test Result
|  :---:  | :---  | :---  | :---  | :---  | :---  | :---:  | :---  | :---  |
| 1  | Payment Success  | ชำระเงินสำเร็จ | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินเสร็จสิ้นแล้ว | Show Main Page  - "Add purchase books to bookshelf" |
| 2  | Payment Failed| ชำระเงินล้มเหลว CVV ไม่ถูกต้อง | 1234567899 | 502 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 3  | Payment Failed| ชำระเงินล้มเหลว เลขบัตร ไม่ถูกต้อง | 1234566899 | 541 | Miss Supawee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 4  | Payment Failed| ชื่อไม่ถูกต้อง | 1234567899 | 541 | Miss Supwee Phasuksomwang | 12/24 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |
| 5  | Payment Failed| ปีหมดอายุไม่ถูกต้อง | 1234567899 | 541 | Miss Supawee Phasuksomwang | 12/23 | แสดงข้อความว่าชำระเงินล้มเหลว | Show Payment Page - "Payment Failed " |

-------------------------------
## 4. Flow Payment

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20payment.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>


### UI Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20payment.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20payment.png" width="900" height="400"/>

    1. สามารถเข้าสู่หน้าชำระเงินได้ที่ปุ่มตะกร้าสีฟ้าที่หน้า Navigation Bar
    2. เมื่อกดเข้าไปที่ปุ่มสำเร็จแล้วจะเป็นการแสดงตัวเลือกช่องทางการชำระเงิน, มีลิสต์หนังสือที่กดเพิ่มเข้ามาและจะมียอดรวมชำระในบรรทัดสุดท้ายและปุ่มชำระเงิน
    3. ในช่องทางการชำระเงินจะมี 3 ตัวเลือกก็คือ ชำระด้วยบัตรเครดิตหรือบัตรเดบิต, True Money และ พร้อมเพย์
    4. สามารถกดปุ่มชำระเงินเพื่อจ่ายเงินจะเป็นการเสร็จสิ้นการซื้อขาย
    5. จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://i.ibb.co/YWK6Wcs/5.jpg" data-canonical-src="https://i.ibb.co/YWK6Wcs/5.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBookshelf : แสดงข้อมูลหนังสือที่ซื้อแล้วทั้งหมด
- __System Testing__
- __Deploy__ - Heroku

##### Backend
<img src="https://i.ibb.co/M6X1Xs7/6.jpg" data-canonical-src="https://i.ibb.co/M6X1Xs7/6.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - MyShelf

### Acceptance Test
| Case No.  | Case Name | Case description  | input(String()) | Expected result | Test result  |
| ------------- | ------------- |  ------------- | ------------ | ---------| -----------|
| 1 | Search Book Name Success  |  ค้นหาชื่อหนังสือที่ต้องการเจอ | ดาบพิฆาตอสูร | แสดงผลหนังสือที่ต้องการหา    |    Show MyShelf Page |
| 2 | Search Book Name Failed   | ค้นหาชื่อหนังสือที่ต้องการไม่เจอ | ดสบพิฆาตอสูน |  แสดงข้อความว่าไม่พบหนังสือที่ต้องการ |  She MyShelf Page - "Can't find this Book."   |

-----------------------------
## 5. Flow Read A Book

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20read%20a%20book.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>

### UI Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20read%20a%20book.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20read%20a%20book.png" width="900" height="400"/>

    1. สามารถเข้าสู่หน้าหนังสือของฉันได้ที่ปุ่มชั้นหนังสือตรงnavigation bar เพื่อไปหน้าหนังสือที่ซื้อแล้ว
    2. เมื่อกดเข้าไปที่ปุ่มสำเร็จแล้วจะเป็นการแสดงหน้าหนังสือของฉัน และสามารถเลือกหน้าสือที่อยากอ่านได้
    3. สามารถกดเข้าไปที่รูปหนังสือเพื่อเข้าไปอ่านหนังสือ ในรายการที่เราชำระเงินแล้วได้

### Technical
##### Frontend
<img src="https://i.ibb.co/kH67hyM/7.jpg" data-canonical-src="https://i.ibb.co/kH67hyM/7.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [Get] Return [JSON] GetWishlist : แสดงข้อมูลหนังสือที่ต้องการซื้อ
- __System Testing__
- __Deploy__ - Heroku

##### Backend
<img src="https://i.ibb.co/vxphRKx/8.jpg" data-canonical-src="https://i.ibb.co/vxphRKx/8.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - MyWishlist

### Acceptance Test

| Case No.  | Case Name | Case description  | input(String()) | Expected result | Test result  |
| ------------- | ------------- |  ------------- | ------------ | ---------| -----------|
| 1 | Search Book Name Success |  ค้นหาชื่อหนังสือที่ต้องการเจอ | มหาเวทย์ผนึกมาร เล่ม 1 | แสดงผลหนังสือที่ต้องการหา   |Show Wishlist Page |
| 2 | Search Book Name Failed   | ค้นหาชื่อหนังสือที่ต้องการไม่เจอเพราะไม่มีใน Wishlist | มหาเวฎผนึกฒ์มาณ |  แสดงข้อความว่าไม่พบหนังสือที่ต้องการ | Show Wishlist Page - "Can't find this book."  |
| 3 | Search Book Name Failed   | ค้นหาชื่อหนังสือที่ต้องการไม่เจอเพราะไม่มีใน Wishlist | มหาเวทย์ผนึกมาร เล่ม 5 |  แสดงข้อความว่าไม่มีหนังสือที่คุณต้องการ | Show Wishlist Page  - "Can't find this book."   |

------------------------------
## 6. Flow Search Book

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20search%20book.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="200"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20search%20book.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20search%20book.png" width="1200" height="400"/>

     1. สามารถค้นหาหนังสือได้ด้วยการกดบาร์ค้นหาด้านบนและพิมชื่อหนังสือที่ต้องการค้นหา
     2. เมื่อเจอหนังสือที่ต้องการแล้วสามารถกดไปที่รูปหนังสือเพื่อเข้าสู่หน้าอ่านรายละเอียดหนังสือ

### Technical
##### Frontend
<img src="https://i.ibb.co/pPG0pTL/9.jpg" data-canonical-src="https://i.ibb.co/pPG0pTL/9.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------

## 7. Flow View Book Info

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20book%20info.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="200"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20book%20info.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20book%20info.png" width="900" height="400"/>

     1. สามารถดูข้อมูลหนังสือได้ด้วยการกดไปที่หน้าปกของหนังสือที่ต้องการ
     2.เมื่อกดเข้าไปแล้วจะเป็นการแสดงรายละเอียดของหนังสือที่เราเลือกกดเข้าไปโดยในหน้านั้นจะมี Header ที่จะเขียนว่ารายละเอียดหนังสือ 
        และจะมี container ที่ประกอบไปด้วยภาพหน้าปก, ชื่อหนังสือ(จะแสดงเป็นข้อความตัวหนา), ชื่อสำนักพิมพ์, ราคา, ปุ่มหัวใจ, และ ปุ่มเพิ่มในตะกร้า
     3. ปุ่มหัวใจนั้นมีไว้เพื่อกดเพิ่ม wishlist ให้กับหนังสือเรื่องนั้นๆ
     4. ข้างๆปุ่มหัวใจแล้วก็ยังมีปุ่มเพิ่มเข้าตะกร้าเพื่อที่จะเพิ่มหนังสือนั้นๆเข้าสู่ตะกร้า
     5. จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://i.ibb.co/pPG0pTL/9.jpg" data-canonical-src="https://i.ibb.co/pPG0pTL/9.jpg" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
## 8. Flow View Category

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20category.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20category.png" data-canonical-src="https://i.ibb.co/BV9bKgq/6.png" width="900" height="400"/>

    1. การเข้าสู่หน้ามาใหม่จะเข้าได้ด้วยการกด text คำว่า หมวดหมู่
    2. เมื่อกดเข้าไปแล้วจะเป็นการแสดงหนังสือที่จัดเรียงตามหมวดหมู่โดยจะมาพร้อมกับชื่อเรื่อง,หน้าปก, สำนักพิมพ์, ราคา, ปุ่มหัวใจ, ปุ่มเพิ่มเข้าตะกร้า
    3. ปุ่มหัวใจนั้นมีไว้เพื่อกดเพิ่ม wishlist ให้กับหนังสือเรื่องนั้นๆ
    4. ข้างๆปุ่มหัวใจแล้วก็ยังมีปุ่มเพิ่มเข้าตะกร้าเพื่อที่จะเพิ่มหนังสือนั้นๆเข้าสู่ตะกร้า
    5.จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20category.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20category.png" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
## 9. Flow View My Books

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20my%20books.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20books.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20books.png" width="900" height="400"/>

      1. สามารถเข้าสู่หน้าหนังสือของฉันได้ที่ปุ่มชั้นหนังสือตรงnavigation bar เพื่อไปหน้าหนักสือที่ซื้อแล้ว
      2. เมื่อกดเข้าไปที่ปุ่มสำเร็จแล้วจะเป็นการแสดงหน้าหนังสือของฉัน และสามารถเลือกหนังสือที่อยากอ่านได้

### Technical
##### Frontend
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20books.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20books.png" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
## 10. Flow View My Wishlists

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20my%20wishlists.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20wishlists.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20wishlists.png" width="900" height="400"/>

     1. สามารถเข้าสู่หน้า Wishlists เพื่อดูรายการหนังสือที่อยากได้โดยการกดไอค่อนรูปหัวใจบนแถบ Navigation Bar เพื่อไปยังหน้าหนังสือที่ชื่นชอบ
     2. เมื่อกดแล้วจะกลายเป็นหน้า Wishlists ที่แสดงข้อมูลหนังสือที่ได้ทำการกด Add To Wishlists

### Technical
##### Frontend
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20wishlists.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20my%20wishlists.png" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
## 11. Flow View New Coming

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20new%20coming.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20new%20coming.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20new%20coming.png" width="900" height="400"/>

    1. การเข้าสู่หน้ามาใหม่จะเข้าได้ด้วยการกด text คำว่า มาใหม่
    2.เมื่อกดเข้าไปแล้วจะเป็นการแสดงหนังสือที่พึ่งเข้าเว็บล่าสุดโดยจะมาพร้อมกับชื่อเรื่อง,หน้าปก,สำนักพิมพ์, ราคา, ปุ่มหัวใจ, เพิ่มเข้าตะกร้า 
       และจะมีป้ายมาใหม่อยู่ที่ด้านบนมุมซ้าย
    3. ปุ่มหัวใจนั้นมีไว้เพื่อกดเพิ่ม wishlist ให้กับหนังสือเรื่องนั้นๆ
    4. ข้างๆปุ่มหัวใจแล้วก็ยังมีปุ่มเพิ่มเข้าตะกร้าเพื่อที่จะเพิ่มหนังสือนั้นๆเข้าตะกร้า
    5. จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20new%20coming.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20new%20coming.png" width="800" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
## 12. Flow View Recommended

### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/userflow/flow%20view%20recommended.png?raw=true" data-canonical-src="https://i.ibb.co/mNF61vs/main.png" width="900" height="250"/>
     
### UI Flow
 <img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20recommended.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/ui%20flow/ui%20flow%20view%20recommended.png" width="900" height="400"/>

    1. การเข้าสู่หน้ามาใหม่จะเข้าได้ด้วยการกด text คำว่า แนะนำ
    2.เมื่อกดเข้าไปแล้วจะเป็นการแสดงหนังสือที่แนะนำให้แก่ผู้ใช้นั้นๆโดยจะมาพร้อมกับชื่อเรื่อง,หน้าปก, สำนักพิมพ์, ราคา, ปุ่มหัวใจ, ปุ่มเพิ่มเข้าตะกร้า
    3. ปุ่มหัวใจนั้นมีไว้เพื่อกดเพิ่ม wishlist ให้กับหนังสือเรื่องนั้นๆ
    4. ข้างๆปุ่มหัวใจแล้วก็ยังมีปุ่มเพิ่มเข้าตะกร้าเพื่อที่จะเพิ่มหนังสือนั้นๆเข้าสู่ตะกร้า
    5. จะมีแถบ Navigation Bar อยู่ด้านบน

### Technical
##### Frontend
<img src="https://i.ibb.co/pPG0pTL/9.jpg" data-canonical-src="https://i.ibb.co/pPG0pTL/9.jpg" width="1200" height="400"/>

- __UI Design__ - Vue.js
- __Coding__ - Vue.js
- __Test API__
	- Method [GET] Return [JSON] GetBook : แสดงหน้าหนังสือเพื่ออ่านเล่มนั้น
- __System Testing__
- __Deploy__ - Heroku
##### Backend
<img src="https://i.ibb.co/zGP7y2G/10.jpg" data-canonical-src="https://i.ibb.co/zGP7y2G/10.jpg" width="800" height="400"/>

- __Path Connector__ - Node.js
- __Test API__ - POSTMAN
- __Deploy__ - Heroku

##### Database
- __Used Attributes__ - Book, MyShelf

##### Main Database
<img src="https://i.ibb.co/q7HQ27N/DBBB.png" data-canonical-src="https://i.ibb.co/q7HQ27N/DBBB.png" width="750" height="400"/>


---------------------------------
