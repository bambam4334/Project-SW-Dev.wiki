## Star Point for Discount
เป็นการใช้คะแนนเพื่อแลกส่วนลดในการเช่าหนังสือ E-Book


 

### User Flow

<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/star%20for%20discount/User%20Flow.png" data-canonical-src="https://i.ibb.co/C2qGMry/1.jpg" width="600" height="150"/>

### User Flow Detail 
ผู้ใช้งานเข้าไปดูหนังสือที่ Main Page หลังจากนั้นทำการเลือกหนังสือที่ต้องการและไปชำระเงินต่อที่หน้า Payment


### UI Flow



<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/star%20for%20discount/1.jpg" data-canonical-src="https://i.ibb.co/C2qGMry/1.jpg" width="500" height="300"/>

<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/star%20for%20discount/2.jpg" data-canonical-src="https://i.ibb.co/C2qGMry/1.jpg" width="500" height="300"/>

#### UI Flow Detail

1. ผู้ใช้งานทำการเลือกหนังสือที่ต้องการใส่ลงในตะกร้า
2. เมื่อผู้ใช้ทำการเลือกหนังสือเรียบร้อยแล้ว เมื่อกด icon ขวาบนสีฟ้าจะเข้าไปที่หน้าชำระเงิน
3. ผู้ใช้ทำการกดเลือกช่องทางการชำระเงิน
4. ผู้ใช้งานทำการชำระเงิน 


### Acceptance test

| Case No.  | Case Name | Case description  | click("ใช้ดาวในคำสั่งซื้อนี้") | Expected result | Test result | 
| ------------- | ------------- |  ------------- | ------------ | ------------ | ------------ | 
| 1 | Use Star point for discount success  | สามารถใช้ดาวเป็นส่วนลดได้สำเร็จ  | ปุ่มสามารถใช้งานได้ | สามารถใช้ดาวเป็นส่วนลดได้ |สามารถชำระโดยใช้ส่วนลดสำเร็จ |  
| 2 |Use Star point for discount failed | ไม่สามารถใช้ส่วนลดได้เนื่องจากไม่มีจำนวนดาวในการลดราคา | ปุ่มไม่สามารถใช้งานได้ | สามารถใช้ดาวเป็นส่วนลดได้ | สามารถชำระโดยใช้ส่วนลดไม่สำเร็จ |

### Frontend

<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/star%20for%20discount/Screen%20Shot%202565-02-05%20at%2012.39.06.png" width="600" height="310"/>

<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/star%20for%20discount/Screen%20Shot%202565-02-04%20at%2023.50.54.png" width="600" height="310"/>


Design - ใช้ Axure RP 10 ในการออกแบบตัวของเว็บไซต์ <br>
Use - ใช้ Vue.js, Node.js ในการเขียน <br>
Test - ใช้ Acceptance Test ในการตรวจสอบ <br>
Deploy - deploy งานลงใน Heroku

### Backend

#### API List
    
| Page  | API Name | 
| :-------------: | ------------- |  
|Main Page | getAllBooks |   
| User Profile Page | getUserInfo |  
| Reward Page |getUserPoint <br /> getAllRewardInfo <br /> addUserPoint <br /> removeUserPoint <br /> createHistoryInfo|  
| Reward History Page | getHistoryInfo <br />  getRewardInfoById |  

#### Main Page

* getAllBooks
   - Endpoint `GET /book`
   - Response
       
         [
          {
			"id": "9786164471955",
			"name": "RADIATION HOUSE VOL.1",
			"price": "70.00",
			"publisher": "Luckpim",
			"author": ["Tomohiro Yokomaku", "Taishi Mori"],
			"cover_img": "",
			"synopsis": "",
			"story": ""
          }
         ]
