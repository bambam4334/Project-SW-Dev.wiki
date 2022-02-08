# Commit Message

##  Commit Message คืออะไร
     คือตัวช่วยในการทำงาน โดยทำงานเป็นช่องทางการสื่อสารภายในทีมเพื่ออธิบายการเปลี่ยนแปลง Source Code
     จากการแก้ไขของคนในทีมโดยประกอบไปด้วยส่วนของ หัวข้อ[types]
                                            เนื้อหา[description]

## Commit Message ที่ดี
     1. ต้องเว้น 1 บรรทัดระหว่างหัวข้อกับเนื้อหา 
     2. ความยาวของหัวข้อไม่เกิน 50 ตัวอักษร
     4. หัวข้อห้ามลงท้ายด้วยจุด (.)
     5. หัวข้อต้องสอดคล้องกับเนื้อหา อ่านแล้วเข้าใจว่าคำสั่งนี้ทำอะไร
     6. ความยาวเนื้อหายไม่เกิน 72 ตัวอักษร
     7. ต้องทำให้ในทีมอ่านแล้วเข้าใจว่ามีการเปลียนแปลงอะไรไป เปลี่ยนทำไม

## การใช้งาน Commit Message ของทีม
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

# Branch
  
  คือการทำงานแบ่งแยกย่อยออกมาจากโค้ดหลักเพื่อเวลาเพิ่มฟังก์ชันการทำงานต่างๆ 
  จะได้ไม่ต้องกระทบกับโค้ดที่ใช้งานไปแล้ว

## Working Process
- Fork งานจาก Repository ไปที่ Github ของตน
- Clone งานจาก Repository ของตน ไปที่ Local Machine ด้วยคำสั่ง git clone
- ใช้คำสั่ง git commit เพื่อ push ไปที่ Repository หลักของงาน

## Branch Strategy
- Trunk Branch -> Branch หลักสำหรับการ Release งานสู่ Public
- Development Branch -> Branch สำหรับการทดสอบการทำงานจาก Feature Branch ก่อนมีการ Merge เข้ากับ Trunk Branch
- Feature Branch -> Branch สำหรับการทดสอบการทำงาน Feature ในแต่ละส่วนก่อนมีการ Merge เข้ากับ Development Branch
- Hotfix Branch -> Branch สำหรับการแก้ไขงานเล็กๆ ที่เกิดขึ้นในช่วงเวลาหนึ่ง

## การเปิด Pull Request
   คือ ช่องทางที่จะสื่อสารกับคนภายในทีมได้ว่า โค้ดจาก Feature branch ที่เราจะเอาขึ้นนั้นมีการเปลี่ยนแปลง อะไรบ้าง และยังเป็นช่องทางที่เอาไว้สำหรับสนทนากันระหว่าง Reviewers (ผู้ตรวจสอบ) และ Author (ผู้สร้าง PR)  เช่น 
| ข้อกำหนดที่ถูกต้อง  | ข้อกำหนดที่ไม่ถูกต้อง |
| ------------- | ------------- |
| Feature -> Development -> Trunk | Feature -> Trunk |
| Commit Message ต้องรวบรัด และอ่านเข้าใจได้ในทันที | ผู้ส่ง Pull Request ไม่สามารถทำการ Merge Branch ด้วยตนเองได้ |
| Pull Request จะถูก Merge โดยหัวหน้างานเท่านั้น | ต้องได้รับการรับรอง Pull Request จากหัวหน้างานเท่านั้น |
     