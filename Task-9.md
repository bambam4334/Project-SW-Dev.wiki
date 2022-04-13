# Task 9

## OWASP Docker Top 10


* OWASP Docker Top 10 เป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย การควบคุมความปลอดภัยจะมีตั้งแต่การควบคุมความปลอดภัยพื้นฐานไปจนถึงการควบคุมขั้นสูง ขึ้นอยู่กับข้อกำหนดด้านความปลอดภัยของผู้ใช้

### Description
* ระบบนี้มีไว้สำหรับ Developer, Auditor, Architect, System และ Network engineer โดยระบบนี้จะช่วยรักษาความปลอดภัยให้กับผู้ใช้

* ใน  OWASP Docker Top 10 นั้น เราจำเป็นต้องรู้ว่า การนำ Container มาใช้งานจะกระทบกับระบบของเราหลายส่วน ดังนี้ 
    * การ deployment 
    * system
    * network
    * hardware
    * security 
## OWASP Docker Top 10 
* ### D1 Secure User Mapping 
	คือ application ใน container ไม่ควร run ด้วย root
    
* ### D2 Patch Management Strategy 
	ไม่ว่าจะเป็นเครื่อง host, base image และเครื่องมือในการจัดการ container อะไรมักจะมี security bug เสมอ ดังนั้นจำเป็นต้องมีการจัดการเรื่องของการทำ patching แบบปกติและฉุกเฉินไว้ด้วย
    
* ### D3 Network Separation and Firewalling 
	คือ การออกแบบ network ของระบบสำคัญมาก ๆ ทั้ง network ของเครื่องมือในการจัดการ ทั้ง network ของ container ต่าง ๆ ว่า container ใดจะเข้าถึงได้จากภายในเท่านั้นหรือภายนอกเท่านั้น
* ### D4 Secure Defaults and Hardening 
	คือ การทำให้แน่ใจว่ามีเพียงสิ่งที่เราต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่ ไม่ว่าจะเป็นที่ host, container และเครื่องมือในการจัดการ
* ### D5 Maintain Security Contexts 
	คือ การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เป็นต้น เพื่อให้สามารถจัดการความปลอดภัยแยกกัน ซึ่งช่วยลดความผิดพลาดได้ดีขึ้น
* ### D6 Protect Secrets 
	คือ การจัดการพวก secret ต่าง ๆ ให้ดีทั้ง password, token และ private key เป็นต้น
* ### D7 Resource Protection 
	คือ การจัดการใช้งาน resource ของแต่ละ container ให้อยู่ในขอบเขตที่กำหนดเสมอ (limit resources) ทั้ง CPU, Memeory, Disk และ Network เพื่อไม่ให้ไปกระทบต่อการทำงานของ container อื่น ๆ
    
* ### D8 Container Image Integrity and Origin 
	คือ การจัดการ Image ที่ปลอดภัย ว่าจะไม่ถูกเปลี่ยนแปลงตั้งแต่ต้นจนถึงการ deploy
* ### D9 Follow Immutable Paradigm 
	คือ container ส่วนใหญ่ไม่ต้องการเขียนข้อมูลหรือ mount ไปยัง file system ดังนั้นกำหนดให้ container ทำงานแบบ read-only ก็พอ ช่วยทำให้มีความปลอดภัยมากขึ้น
* ### D10 Logging 
	คือ ทุก ๆ container, host และเครื่องมือในการ deploy ไม่ว่าจะเกิดเหตุการณ์ใด ๆ ก็ตามจะต้องถูกบันทึกไว้เสมอ เพื่อให้สามารถพิสูจน์การทำงานและตัวตนได้ โดย log ไม่ได้เขียนไว้ใน container แนะนำให้เก็บแบบ remote หรือพวก centralize log ไป
	โดยก่อนที่จะเริ่มต้นทำ project นี้ environment ของเรานั้นควรที่จะต้องคำนึงปลอดภัยก่อนเป็นอันดับแรก

* ความปลอดภัยใน Docker นั้นเคยถูกเข้าใจผิดอยู่บ่อยครั้ง  ดังนั้น ก่อนที่จะรู้จัก OWASP Docker Top 10 ควรที่จะจำลอง Treads ขึ้นมาเพื่อทดลองดูก่อน จะช่วยให้ผู้ใช้เข้าใจผลกระทบด้านความปลอดภัยมากขึ้น และยังช่วยให้ผู้ใช้สามารถจัดลำดับความสำคัญของงานได้อีกด้วย


### Licencing
* The Docker OWASP Top 10 ได้รับอนุญาตภายใต้ CC BY-NC-SA 4.0 และมี ใบอนุญาต Creative Commons Attribution-ShareAlike 4.0

### Roadmap

* Publish and work on a first draft of the documentation
* Complete this first draft
* Better Gitbook integration (help welcome!)
* Get other people involved to review the documentation and provide feedback
* Incorporate feedback into the documentation
* First Release
* Go from Draft to Release
* Being promoted from an Incubator Project to a Lab Project

