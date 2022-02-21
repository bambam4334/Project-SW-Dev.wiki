# Design Flow , Technial Design and Task
ครั้งที่แล้วอาจารย์ยังไม่ได้ตรวจให้ค่ะ<br>
[Task 2 Edit ](https://github.com/bambam4334/Project-SW-Dev/wiki/Task-2)<br>
[Task 3 ](https://github.com/bambam4334/Project-SW-Dev/wiki/Task-3)<br>
[Jira](https://62070095.atlassian.net/jira/software/projects/PMT/boards/1)

# Deployment
https://plttestapp.herokuapp.com

# User Flow 
### Use Star Point For Exchange

<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/Kill%20feature%20pic/user%20flow%20killer%20.png" data-canonical-src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/Kill%20feature%20pic/user%20flow%20killer%20.png" width="750" height="200"/>

- __User Flow Details__
1. เมื่อเข้าสู่หน้า Main Page แล้วจะทำการกดไปที่หน้าโปรไฟล์หลัก 
2. จากนั้นเมื่อเข้าสู่หน้าโปรไฟล์หลักแล้วก็จะสามารถเช็คคะแนนปัจจุบันของผู้ใช้
ในขณะนั้นได้
3. ในหน้าโปรไฟล์จะมีปุ่มที่สามารถพาเข้าไปสู่หน้าแลกรางวัลได้
4. ในขั้นตอนการแลกรางวัลนั้นให้ผู้ใช้กดปุ่มแลกของรางวัลที่ card หลังจากนั้นผู้ใช้จะได้รับ
pop-up ยืนยันการแลกรางวัลหากคะแนนไม่เพียงพอจะ Alert เพื่อเตือนผู้ใช้งานว่าคะแนนไม่เพียงพอ
5. หลังจากผู้ใช้งานแลกของรางวัลเสร็จแล้วจะพาผู้ใช้กลับสู่หน้า User Profile

# UI Flow

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/Kill%20feature%20pic/UI%20Flow%20lastest/Screen%20Shot%202565-02-09%20at%2022.07.22.png?raw=true" width="780" height="300"/>

    ผู้ใช้เริ่มต้นที่หน้าหลักจากนั้นทำการกดที่สัญลักษณ์คน🧑🏻‍💼 บริเวณ navigation bar เพื่อเข้สู่หน้า user profile
    จากนั้นผู้ใช้กดที่ปุ่ม"แลกของรางวัล" เพื่อเข้าสู่หน้าแลกรางวัล ผู้ใช้ทำการกดที่ปุ่ม"แลกรางวัล"เพื่อแลกรางวัล
    รายการนั้น แสดงหน้า pop-up สรุปรายละเอียดของรางวัลที่จะแลก

# Acceptance Test
| Case No.  | Case Name | Case description  | click("แลกรางวัล") | Expected result | Test result | 
| ------------- | ------------- |  ------------- | ------------ | ------------ | ------------ | 
| 1 |Flow use star point for exchange success | ทำการแลกของรางวัลสำเร็จ | คลิกปุ่มแลกรางวัลที่สีเข้ม (Opacity 100%)| alert "ของรางวัลจะถูกส่งตามที่อยู่ที่ทำการลงทะเบียนไว้" | ทำการแลกของรางวัลสำเร็จ |  
| 2 |Flow use star point for exchange failed | ไม่สามารถแลกของรางวัลได้เนื่องจากกดเลือกสินค้าที่ใช้ดาวมากกว่าดาวที่มี | คลิกปุ่มแลกราววัลที่สีจาง (Opacity 50%) | alert "ไม่สามารถทำการแลกรางวัลได้เนื่องจากจำนวนดาวไม่เพียงพอ" | ทำการแลกของรางวัลไม่สำเร็จ |

# Frontend

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/frontend/all.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/frontend/all.png" width="800" height="500"/>

1. Design - Axure RP 10
2. Use - Vue.js, Node.js
3. Test - Acceptance Test
4. Deploy - Heroku

# Backend
## API List
    
| Page  | API Name | 
| :-------------: | ------------- |  
|Main Page | getAllBooks |   
| User Profile Page | getUserInfo |  
| Reward Page |getUserPoint <br /> getAllRewardInfo <br /> addUserPoint <br /> removeUserPoint <br /> createHistoryInfo|  
| Reward History Page | getHistoryInfo <br />  getRewardInfoById |  
---
### Main Page

##### getAllBooks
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
 ---
### User Profile Page

##### getUserInfo
   - Endpoint `GET /userinfo/:id`
   - Header `Authorization : Bearer Token`
   - Response
       
         {
           "name": "ธิติวุธ",
           "lastname": "สุขอารมณ์",
           "user_address": "",
           "email": "62070093@it.kmitl.ac.th"
         }
---
### Reward Page

**getUserPoint**
   - Endpoint `GET /userpoint/:id`
   - Header `Authorization : Bearer Token`
   - Response
       
         {
           "point": "200"
         }
**getAllRewardInfo**
   - Endpoint `GET /reward`
   - Response
       
         [
          {
			"id": "10",
			"name": "Iphone X",
			"price": "1000",
			"cover_img": "",
			"in_stock": "5"
          }
         ]
         
  **addUserPoint**
   - Endpoint `POST /addpoint`
   - Header `Authorization : Bearer Token`
   - Request 
         
         body
         {
           "point": "20"
         }
   - Response
         
         200 OK
   
   **removeUserPoint**
   - Endpoint `POST /removepoint`
   - Header `Authorization : Bearer Token`
   - Request 
         
         body
         {
           "point": "20"
         }
   - Response
         
         200 OK
**createHistoryInfo**
   - Endpoint `POST /rewardhistory`
   - Header `Authorization : Bearer Token`
   - Request 
    
         body
         {
           "redeem_id": "",
           "user_id": "62070093",
           "reward_id": "10",
           "time": "Wed Feb 09 2022 17:13:27 GMT+0700"
         }
   - Response
         
         200 OK
  ---

### Reward History Page

**getHistoryInfo**
   - Endpoint `GET /rewardhistory`
   - Header `Authorization : Bearer Token`
   - Response
       
         [
          {
			"name" "Iphone X":,
			"price": "1000",
			"time_exchange": "Wed Feb 09 2022 17:13:27 GMT+0700"
          }
         ]
 **getRewardInfoById**
   - Endpoint `GET /reward/:id`
   - Response
       
         {
            "id": "10",
            "name": "Iphone X",
            "price": "1000",
            "cover_img": "",
            "in_stock": "5"
         }
  ---

# Database

| Table Name | name | type  | Required | Unique |
| ------------- | ------------- |  ------------- |  :-------------: |  :-------------: |
| Reward_History |`redeem_id`<br/>`user_id`<br/>`reward_id`<br/>`time_exchange`| `ObjectId` <br/>`ObjectId`<br/>`ObjectId`<br/>`ObjectId`<br/>| ✔︎<br/>✔︎<br/>✔︎<br/><br/> |✔︎<br/><br/><br/><br/>|   
| Reward | `reward_id`<br/>`reward_name`<br/>`reward_price`<br/>`reward_img`<br/>`reward_stock`|`ObjectId` <br/>`String`<br/>`String`<br/>`String`<br/>`String`| ✔︎<br/><br/><br/><br/><br/>| ✔︎<br/><br/><br/><br/><br/> |
| User | `user_id`<br/>`user_password`<br/>`name`<br/>`lastname`<br/>`user_address`<br/>`email`<br/>`user_point` |`ObjectId` <br/>`String`<br/>`String`<br/>`String`<br/>`String`<br/>`String`<br/>`String` |✔︎<br/><br/><br/><br/><br/><br/><br/>| ✔︎<br/><br/><br/><br/><br/><br/><br/>| 
| Owned_Book |`book_id`<br/>`user_id`|`ObjectId` <br/>`ObjectId` |✔︎<br/>✔︎|✔︎<br/>✔︎| 
| Book |`book_id`<br/>`book_name`<br/>`book_price`<br/>`book_publisher`<br/>`book_author`<br/>`book_cover`<br/>`synopsis`<br/>`story` |`ObjectId` <br/>`String`<br/>`String`<br/>`String`<br/>`String`<br/>`String`<br/>`String`<br/>`Object`|✔︎<br/><br/><br/><br/><br/><br/><br/><br/> | ✔︎<br/><br/><br/><br/><br/><br/><br/><br/> |  


# Commit Message Format

## Commit Type ที่ต้องการให้ทีมเรานำมาใช้งานจริง 
| Commit Type  | Pattern  | Description  | Example |
| ------------- | ------------- |  ------------- | ------------- |
| feat | add (feature) (description) (commit no.)  | เมื่อบุคคลภายในทีมมีการเพิ่ม Feature ใหม่ (เพิ่มระบบแสดงความคิดเห็นต่อหนังสือที่อ่าน) | add search bar to search specific books (#00001) |
| fix |  fix (description) (commit no.)  | เมื่อบุคคลภายในทีมมีการแก้ไข Bug ที่เกิดขึ้น (แก้ไขการแสดงหนังสือที่ไม่เกี่ยวข้อง ขณะใช้ระบบค้นหาหนังสือ) |  fix a bug causes a book to appear more than one (#00002) |
| docs | (action) (file) (change) (commit no.)  |  เมื่อบุคคลภายในทีมมีการแก้ไขข้อมูลภายใน Changelog (แก้ไข Record ภายใน Changelog) | update changelog instruction (#00003) |
| style | (action) (description) (commit no.) | เมื่อบุคคลภายในทีมมีการแก่ไขความสวยงาม หรือรูปแบบของ Code ที่จะไม่ทำให้เกิดการกระทบต่อระบบ (เพิ่ม Semi-Colons(;), Whitespaces( ) หรืออื่นๆ) | fix formatting (#00004) |
| refactor | (action) (description) (commit no.)  |  เมื่อบุคคลภายในทีมมีการแก้ไข Code ที่ไม่ได้เกี่ยวข้องกับการเพิ่ม Feature หรือการแก้ Bug (แก้ไขตัวแปรภายใน Code) | remove redundant styles (#00005) |
| perf | (action) (description) (commit no.)  | เมื่อบุคคลภายในทีมมีการปรับปรุง Code ให้มีประสิทธิภาพมากขึ้น (แก้ไขการค้นหาหนังสือ ให้ใช้เวลาน้อยลง และค้นหาได้เร็วขึ้น) |  change payment working flow (#00006) |
| test | (action) (description) (commit no.)  |  เมื่อบุคคลภายในทีมมีการเพิ่ม Testcase ภายในระบบ (เพิ่มการตรวจสอบ Credit Card ที่ถูกต้อง) | fix tests (#00007) |
| build | (type) (action) (package) (commit no.)  | เมื่อบุคคลภายในทีมมีการ Build (ใช้คำสั่ง npm หรือมีการเพิ่ม External Dependencies) | npm update fsevents to 1.0.14 (#00008) |
| chore | (action) (description) (commit no.)  | เมื่อบุคคลภายในทีมมีการแก้ไขไฟล์ที่ไม่เกี่ยวของกับ Source Files หรือ Test Files (แก้ไข .Gitignore)|edit gitignore (#00009) |
| revert | revert to from (commit no.) to (commit no.)  | เมื่อบุคคลภายในทีมมีการย้อน Commit กลับไปเป็น Version ก่อนหน้า | revert to from (#00010) to (#00009)  |

# Deployment on Target Server 
   ใช้ Heroku ในการ Deploy

## วิธีการ Deploy เว็บไซต์ลง Heroku

   1. สร้าง Procfile ใน Repository ใส่ web: node <your-app-name>.js
   2. กำหนด port ใน app.js เป็น process.env.PORT เพื่อให้ Heroku สามารถกำหนด port ได้ หรือ ถ้าไม่มีให้ใช้ตามที่เรากำหนด 
   3. ไฟล์ .env ในที่นี้บางโปรเจคอาจจะมีอยู่แล้ว แต่ถ้าหากโปรเจคไหนยังไม่มีก็สามารถสร้างเองได้ 

* ต้องทดสอบว่า Project นี้ ยังสามารถทำงานที่ Local ได้ตามปกติ และ Heroku ได้ สามารถทดสอบได้ด้วยคำสั่ง $ heroku local web

* ต้องทำการติดตั้ง Heroku CLI และยังไม่ได้ $ heroku login

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/6.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/6.png?raw=true" width="800" height="400"/>

* จากนั้น ถ้า Project ใครยังไม่เป็น Repository (.git) จะต้องสร้างขึ้นมาก่อน โดย

> $ git init

> $ git add .

> $ git commit -m "Initial Project"

* หรือสามารถทำอีกวิธีหนึ่งโดยการสร้าง และ commit ด้วย Git Client 

* จากนั้น สร้าง heroku app ด้วยคำสั่ง $ heroku create แล้วเราก็จะได้ ชื่อ Heroku app และ Heroku app url 

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/1.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/1.png?raw=true" width="800" height="400"/>

* หลังจากนั้นให้เข้าไปดูใน Heroku Dashboard (https://dashboard.heroku.com/apps) ก็จะเจอ Heroku

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/2.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/2.png?raw=true" width="800" height="400"/>

และเมื่อเข้าไปใน url ที่ได้จาก $ heroku create ก็จะขึ้นหน้าต่าง ดังรูป ( ยังไม่ได้ push ขึ้นไปบน Heroku Remote )

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/4.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/4.png?raw=true" width="800" height="400"/>

* หลังจากนั้นให้กลับไป ที่ Terminal ของเรา ทำการ push ขึ้นไป
> $ git push <heroku-git-url> master

> ซึ่ง heroku-git-url ก็ได้มาหลังจากเราสั่ง $ heroku create

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/7.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/7.png?raw=true" width="800" height="400"/>

* เมื่อ push ขึ้นไปเสร็จแล้วก็จะขึ้งหน้าต่าง ดังรูป

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/3.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/3.png?raw=true" width="800" height="400"/>

* เมื่อสำเร็จแล้วจะสามารถ request ไปที่ heroku app ของเราได้

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/5.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/5.png?raw=true" width="800" height="400"/>

# Pull Request

1. ดูว่า Code มีสิ่งที่ไม่จำเป็นขึ้นไปหรือไม่
2. เช็คความเรียบร้อยของงานว่ามีความถูกต้องหรือไม่ 
3. แนะนำการเขียน Code แบบที่ถูกต้อง 
4. ยิงคำถามถึง Reviewers ในบางครั้งเราก็ไม่มั่นใจว่า Function ที่เราเขียนขึ้นมานั้นดีไหม
5. ตรวจสอบทิศทางการเขียน Code ว่าถูกต้องตามมาตรฐานของทีมหรือ เขียน Code เหมือนคนในทีมหรือไม่ 
6. ช่วยการ Run test ที่อยู่บน CI 

<img src="https://miro.medium.com/max/1400/1*niyjCawZDfu5IJAExOn7Bg.png" width="800" height="400"/>

## วิธีการทำ Pull Request

1. เลือกแท็บ "Pull Request" จะอยู่ตามแถบเมนูด้านบนของหน้าพื้นที่เก็บข้อมูลของคุณ

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/1.png?raw=true" width="800" height="400"/><br>

2. เลือก Branch ที่คุณสร้างจากรายการ จะแสดงการเปลี่ยนแปลงที่คุณทำเทียบกับเนื้อหาต้นฉบับในbranch หลัก

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/2.png?raw=true" width="800" height="400"/><br>

3. เลือก "Create Pull Request" เมื่อพอใจกับการเปลี่ยนแปลงแล้ว 

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/3.png?raw=true" width="800" height="400"/><br>

4. ป้อนชื่อ / คำอธิบายpull request กรอกข้อมูลคำอธิบายสั้น ๆ เกี่ยวกับการเปลี่ยนแปลงที่ทำกับผู้ทำงานร่วมกันกับคนในทีม

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/4.png?raw=true" width="800" height="400"/><br>

5. เลือก "Create Pull Request" 

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/5.png?raw=true" width="800" height="400"/><br>

## วิธีการทำ Merge 

1. เลือก "Merge Pull Request" ปุ่มจะปรากฏที่ด้านล่างขวาเมื่อสร้างpull requestสำเร็จแล้ว

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/6.png?raw=true" width="800" height="400"/><br>
2. เลือก "Confirm Merge"

<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/pull%20request/7.png?raw=true" width="800" height="400"/><br>
