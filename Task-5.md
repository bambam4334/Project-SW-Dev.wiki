# Task 5
## Project Structure

## Responsibility

## Testing Strategies
**Tools ที่ใช้ในการตรวจสอบ**

- Frontend : Jest
- Backend : Mocha.js
### Unit Testing
**Frontend**

1. Main Page 
    * เมื่อคลิกไปยัง Icon รูป User มุมขวาบน ถ้ายังไม่ทำการ Login/Register ระบบจะทำการให้ Login/Register ก่อนและสามารถไปยังหน้า User Profile ได้
2. User Profile Page
   * เมื่อกดที่ Icon ดินสอจะสามารถทำการเพิ่มฟอร์มให้ผู้ใช้สามารถแก้ไขข้อมูลส่วนตัวได้
3. Redeem Page
   * เมื่อผู้ใช้กดแลกของรางวัลจะแสดง Modal เพื่อยืนยันการแลกของรางวัล หรือ ยกเลิกการแลกของรางวัล ถ้าหากผู้ใช้มีจำนวนดาวไม่เพียงพอหรือของรางวัลที่ผู้ใช้จะแลกหมดแล้วจะแสดง Alert ให้ผู้ใช้ทราบ
4. History Page
   * จะแสดงข้อมูลการแลกของรางวัลของผู้ใช้และบอกเวลาในการแลกอย่างถูกต้อง
   
**Backend**
1. Book 
   * getAllBooks : ทดสอบ  Function ว่าสามารถดึงข้อมูลหนังสือออกมาได้อย่างถูกต้อง

2. User 
   * getUserInfo : ทดสอบ Function ว่าสามารถดึงข้อมูลของผู้ใช้ที่ทำการ register เข้ามาและแสดงผลข้อมูลชื่อ - นามสกุล ที่อยู่ email ของ User ได้อย่างถูกต้อง

   * editUserInfo : ทดสอบ Function ว่าสามารถแก้ไขข้อมูลของผู้ใช้ได้สำเร็จ

   * addUserPoint : ทดสอบ Function ว่าเมื่อได้รับคะแนนเพิ่ม คะแนนของผู้ใช้จะเพิ่มขึ้นตามคะแนนที่ได้รับ
   * removeUserPoint : ทดสอบ Function ว่าเมื่อมีการลดคะแนนจากการแลกของรางวัล คะแนนของผู้ใช้จะลด ตามคะแนนของรางวัล หากคะแนนลูกค้าลดลงจนติดลบจะขึ้นว่าคะแนนไม่เพียงพอ


3. Reward
   * getAllReward : ทดสอบ Function ว่าสามารถดึงข้อมูลของรางวัลออกมาได้อย่างถูกต้อง
   * getRewardById  : ทดสอบ Function ว่าสามารถดึงข้อมูลของรางวัลมาได้อย่างถูกต้อง


4. History
   * createHistoryInfo : ตรวจสอบ Function ว่ามีการสร้างประวัติการแลกคะแนนของผู้ใช้ได้อย่างถูกต้อง
   * getHistoryInfo :  ทดสอบ Function ว่าสามารถดึงประวัติการแลกของรางวัลของผู้ใช้ออกมาได้อย่างถูกต้อง

### Integration Tests

1. Main Page
   * จะเรียก getAllBooks เพื่อแสดงหน้าหนังสือ
2. User Profile Page
   * เมื่อเข้ามายังหน้านี้จะแสดงข้อมูลส่วนตัวด้วย getUserInfo และแสดงผลจำนวนดาวสะสมด้วย getUserPoint
   * เมื่อกดแก้ไขข้อมูลส่วนตัว จะเรียก editUserInfo เพื่อทำการแก้ไขข้อมูลใหม่
3.Redeem Page 
   * มีการเรียก getAllRewardInfo  เพื่อแสดงข้อมูลรางวัลที่แลก
4. History Page
   * มีการดึงข้อมูล getHistoryInfo เพื่อแสดงประวัติการเรียกใช้ได้อย่างถูกต้อง


### Component Testing

 **Frontend**
   * ทดสอบว่าสามารถเรียกหน้า Main Page -> User Profile Page -> Redeem Page -> History Page ได้
   * ทดสอบว่าคะแนนสามารถลดได้เมื่อได้รับแลกของรางวัล
   
**Backend**
   * ทดสอบการเรียกใช้ทุก Function ของระบบ


### End-to-End
**Frontend**
   * ทดสอบการทำงานของทั้งระบบว่าทำงานถูกต้องทั้งหมด
   
**Backend**
   * ทดสอบว่าทุก function ที่ถูกเรียกมีการทำงานถูกต้องหรือไม่



## Testing Our Project

## Testing Result

## Line Change and Commit

