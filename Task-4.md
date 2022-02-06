## Flow use star point for discount

##### User Flow
<img src="https://raw.githubusercontent.com/bambam4334/Project-SW-Dev/main/Pic/Kill%20feature%20pic/star%20dis.png" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/week%204%20tang/2.png?raw=true" width="700" height="300"/>

##### Acceptance Test
     Flow use star point for discount
| Case No.  | Case Name | Case description  | click switch | Expected result 
| ------------- | ------------- |  ------------- | ------------ | ------------ | 
| 1 | use star point for discount success | กดใช้ดาวเพื่อรับส่วนลดสำเร็จ | ปุ่มสวิทซ์เปลี่ยนเป็นสีน้ำเงินวงกลมอยู่ด้านขาว | แจ้งยอดชำระที่ผ่านการหักส่วนลด |   
| 2 | use star point for discount failed | กดใช้ดาวเพื่อรับส่วนลดไม่สำเร็จเนื่องจากไม่มีดาวสะสม	| ปุ่มสวิทซ์แสดงสีเทาวงกลมอยู่ด้านซ้าย | แสดงข้อความ"ไม่สามารถใช้ดาวในคำสั่งนี้ได้"|

##### Database
 
- __Used Attributes__ : UserPoint
 
## Flow Use Star Point for Exchange

##### User Flow
<img src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/Kill%20feature%20pic/star%20ex.png?raw=true" data-canonical-src="https://github.com/bambam4334/Project-SW-Dev/blob/main/Pic/Kill%20feature%20pic/star%20ex.png?raw=true" width="780" height="300"/>

##### Acceptance Test
     Flow use star point for exchange
| Case No.  | Case Name | Case description  | click("แลกรางวัล") | Expected result 
| ------------- | ------------- |  ------------- | ------------ | ------------ | 
| 1 |Flow use star point for exchange success | ทำการแลกของราววัลสำเร็จ | ดาวของฉันถูกหักตามจำนวนดาวที่ต้องใช้ | แสดงหน้ากรอกที่อยู่เพื่อรับรางวัล |  

 
##### Database
- __Used Attributes__ : UserPoint

# Commit Message ที่ทีมเลือกใช้ 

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

## Server ที่ต้องการ Deploy อยู่ที่ใด 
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
## Pull Request
1.ดูว่า Code มีสิ่งที่ไม่จำเป็นขึ้นไปหรือไม่
2.เช็คความเรียบร้อยของงานว่ามีความถูกต้องหรือไม่ 
3.แนะนำการเขียน Code แบบที่ถูกต้อง 
4.ยิงคำถามถึง Reviewers ในบางครั้งเราก็ไม่มั่นใจว่า Function ที่เราเขียนขึ้นมานั้นดีไหม
5.ตรวจสอบทิศทางการเขียน Code ว่าถูกต้องตามมาตรฐานของทีมหรือ เขียน Code เหมือนคนในทีมหรือไม่ 6.ช่วยการ Run test ที่อยู่บน CI 
****** แปะต่อจากคำว่าเช่น******

<img src="https://miro.medium.com/max/1400/1*niyjCawZDfu5IJAExOn7Bg.png" width="800" height="400"/>

## วิธีการทำ Pull Request

<img src="https://www.wikihow.com/images/thumb/8/8e/Create-a-Pull-Request-on-Github-Step-8.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-8.jpg" width="800" height="400"/><br>
1.คลิกแท็บ "pull request" จะอยู่ตามแถบเมนูด้านบนของหน้าพื้นที่เก็บข้อมูลของคุณ

<img src="https://www.wikihow.com/images/thumb/8/88/Create-a-Pull-Request-on-Github-Step-9.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-9.jpg" width="800" height="400"/><br>
2.เลือก Branch ที่คุณสร้างจากรายการ จะแสดงการเปลี่ยนแปลงที่คุณทำเทียบกับเนื้อหาต้นฉบับในbranch หลัก
 
<img src="https://www.wikihow.com/images/thumb/f/f3/Create-a-Pull-Request-on-Github-Step-10.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-10.jpg" width="800" height="400"/><br>
3.คลิก "Create Pull Request" เมื่อพอใจกับการเปลี่ยนแปลงแล้ว

<img src="https://www.wikihow.com/images/thumb/3/37/Create-a-Pull-Request-on-Github-Step-11.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-11.jpg" width="800" height="400"/><br>
4.ป้อนชื่อ / คำอธิบายpull request กรอกข้อมูลคำอธิบายสั้น ๆ เกี่ยวกับการเปลี่ยนแปลงที่ทำกับผู้ทำงานร่วมกันกับคนในทีม

<img src="https://www.wikihow.com/images/thumb/a/ab/Create-a-Pull-Request-on-Github-Step-12.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-12.jpg" width="800" height="400"/><br>
5.คลิก "Create Pull Request" 

## ขั้นตอนการทำ Merge 
<img src="https://www.wikihow.com/images/thumb/d/da/Create-a-Pull-Request-on-Github-Step-13.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-13.jpg" width="800" height="400"/><br>
1.คลิก "merge pull request" ปุ่มจะปรากฏที่ด้านล่างขวาเมื่อสร้างpull requestสำเร็จแล้ว
<img src="https://www.wikihow.com/images/thumb/9/93/Create-a-Pull-Request-on-Github-Step-14.jpg/v4-460px-Create-a-Pull-Request-on-Github-Step-14.jpg" width="800" height="400"/><br>
2.คลิก "confirm merge"
