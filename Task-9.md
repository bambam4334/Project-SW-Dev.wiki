## OWASP Docker Top 10


* OWASP Docker Top 10 เป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย การควบคุมความปลอดภัยจะมีตั้งแต่การควบคุมความปลอดภัยพื้นฐานไปจนถึงการควบคุมขั้นสูง ขึ้นอยู่กับข้อกำหนดด้านความปลอดภัยของผู้ใช้

## Description
* ระบบนี้มีไว้สำหรับ Developer, Auditor, Architect, System และ Network engineer โดยระบบนี้จะช่วยรักษาความปลอดภัยให้กับผู้ใช้

* ใน  OWASP Docker Top 10 นั้น เราจำเป็นต้องรู้ว่า การนำ Container มาใช้งานจะกระทบกับระบบของเราหลายส่วน ดังนี้ 
    * การ deployment 
    * system
    * network
    * hardware
    * security 

	โดยก่อนที่จะเริ่มต้นทำ project นี้ environment ของเรานั้นควรที่จะต้องคำนึงปลอดภัยก่อนเป็นอันดับแรก

* ความปลอดภัยใน Docker นั้นเคยถูกเข้าใจผิดอยู่บ่อยครั้ง  ดังนั้น ก่อนที่จะรู้จัก OWASP Docker Top 10 ควรที่จะจำลอง Treads ขึ้นมาเพื่อทดลองดูก่อน จะช่วยให้ผู้ใช้เข้าใจผลกระทบด้านความปลอดภัยมากขึ้น และยังช่วยให้ผู้ใช้สามารถจัดลำดับความสำคัญของงานได้อีกด้วย


## Licencing
* The Docker OWASP Top 10 ได้รับอนุญาตภายใต้ CC BY-NC-SA 4.0 และมี ใบอนุญาต Creative Commons Attribution-ShareAlike 4.0

## Roadmap

* Publish and work on a first draft of the documentation
* Complete this first draft
* Better Gitbook integration (help welcome!)
* Get other people involved to review the documentation and provide feedback
* Incorporate feedback into the documentation
* First Release
* Go from Draft to Release
* Being promoted from an Incubator Project to a Lab Project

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
## 12-factor with Docker
คือ ตัวช่วยเพื่อให้เราทราบว่าจะทำ Application Software เพื่อให้บริการผ่านอินเทอร์เน็ต อย่างไร หรือ ทำงานร่วมกับ Cloud อย่างไร ให้มีประสิทธิภาพ


 ###   สรุปเรื่องของ 12-factor
 1. CODEBASE  - การนำSource Code  ในระบบมาควบคุมการแก้ไขให้เป็นแบบรวมศูนย์ และ มีความสัมพันธ์แบบหนึ่งต่อหนึ่งระหว่าง CodebaseและAppเสมอ โดย Source Code ที่เราเก็บไว้ จะต้องเป็นโค้ดที่พร้อม Build และ Deploy สู่ Environment ต่างๆเสมอ ไม่ว่าจะ Development Server / Production Server
 
<img src="https://12factor.net/images/codebase-deploys.png" width="400" height="300"/>

2. DEPENDENCY - 	เมื่อเรามี Source Code ที่พร้อมจะใช้งานแล้ว แต่โค้ดไม่สามารถทำงานได้ด้วยตัวเอง ดังนั้นเราจะต้องกำหนดซอฟต์แวร์ Dependency รวมไปถึง Version ที่จะถูกใช้งานในแต่ละ Environement และทุกครั้งที่มีการแก้ไขเปลี่ยนแปลง Source Code หรือมีการ Build ใหม่เราจะต้องทำการเรียกใช้หรือติดตั้ง Dependency ใหม่เสมอ 

<img src="https://miro.medium.com/max/1172/0*28khGHDxDtoJmTRz.png" width="700" height="350"/>

3. CONFIG - Source Code ที่ผ่านการทดสอบอย่างสมบูรณ์และ Build พร้อมจะ Deploy เราจะต้องมีการจัดการเรื่องของ Config ไว้ให้เรียบร้อยโดยจัดการ Environment Variable ทุกตัว ของทุกระบบที่เรามีเพื่อไม่ให้สับสน เข้าใจได้ง่าย และปลอดภัย


4. BACKING SERVICES - Service ต่างๆ ที่ถูกใช้ใน Application Software ของเรา โดยเรียกใช้ผ่าน Network เช่น
- Database (อย่าง MySQL, MSSQL)
- Messaging/Queueing Systems (อย่าง RabbitMQ)
- SMTP services เพื่อใช้งาน email (อย่าง Postfix)
- Caching Systems (อย่าง Redis, Memcached)
<img src="https://12factor.net/images/attached-resources.png" width="600" height="350"/>

5. BUILD / RELEASE / RUN - เมื่อ Source Code พร้อมที่จะ Deploy แล้ว เราก็จะทำ 3 ขั้นตอนคือ
- Build stage — คือ แปลงจาก Source Code ไปเป็นซอฟต์แวร์ที่พร้อมจะทำงาน (executable)
- Release stage — คือ นำซอฟต์แวร์ที่ได้จากขั้นตอน Build มารวมกับ Config เพื่อเตรียมนำไปใช้งาน
- Run stage — นำซอฟต์แวร์ไปใช้งานใน Environment ต่างๆ

 <img src="https://12factor.net/images/release.png" width="500" height="300"/>
 
 6. PROCESSES - จะช่วยทำให้Application Software รองรับการทำงานพร้อมกันในหลายๆ Server เพราะเมื่อ Cloud Server มีหลายตัว แต่ Session ถูกสร้างไว้แค่บนเครื่องใดเครื่องหนึ่ง จำทำให้เกิดปัญหาเมื่อผู้ใช้งานเปิดเว็บเราอีกครั้ง แปลว่าอาจถูกเรียก Cloud Server อีกตัวหนึ่ง แล้วผู้ใช้คนนั่นก็จะไม่พบ Session เดิม เช่น ระบบ Member Login เป็นต้น
 
  <img src="https://miro.medium.com/max/1400/0*7Uaozui6GiCONBPD.png" width="450" height="300"/>
  
7. PORT BINDING - ให้ระบุว่า Service เราแต่ละตัวใช้ Port อะไร เวลาเรียกใช้ ก็จะรู้ว่า ถ้าอยู่วง Network เดียวกัน แต่ต่อด้วย Port นี้ จะต้องได้ Service นี้เสมอ

8. CONCURRENCY - เป็นแนวคิดแบบเดียวกับ Microservices ที่แยกการทำงานออกเป็นส่วนๆ เมื่อตัวไหนใช้ทรัพยากรมาก ก็ทำการ Scale out เพิ่มออกไปให้รองรับได้กว้างขึ้น
<img src="https://12factor.net/images/process-types.png" width="500" height="350"/>

9. DISPOSABILITY - Application ของเราจะต้องมีการเริ่มต้นทำงานได้ไว (fast startup) และจบการทำงานได้อย่างสมบูรณ์แบบ (graceful shutdown) โดย Process ต่างๆ จะต้องถูกจัดการได้อย่างดี ตั้งแต่เริ่มต้นจนจบ

10. DEV/PROD PARITY - ต้องทำ Environment ให้มีความแตกต่างกันน้อยที่สุด เช่น Development/SIT/UAT กับ Production ใช้ซอร์ฟแวร์และเวอร์ชั่นเดียวกันทุกตัว มี Config ใกล้เคียงกัน เป็นต้น รวมถึงการทำ Deployment จาก Environment หนึ่งไปยังอีก Environment หนึ่ง จะต้องทำได้รวดเร็ว

<img src="https://miro.medium.com/max/1400/0*Q6BsAWQYGeg4PNLj.png" width="500" height="350"/>

11. LOGS - ให้ทำ Logs การกระทำต่างๆ มันออกมาในรูปแบบของ stdout (Standard Output) จากนั้นค่อยเอาซอร์ฟแวร์เก็บ Logs มา capture และจัดการข้อมูลเหล่านี้อีกที ข้อดีคือ พอ Application เราส่ง stdout ปุ๊บ เราจะสามารถเห็น logs การกระทำต่างๆ ได้เลย และถ้าต้องการดูย้อนหลัง ค่อยไปดูจากระบบ Logs อีกครั้ง 
<img src="https://miro.medium.com/max/1400/0*brrrBGDZ9FT0Rko7.png" width="650" height="300"/>

12. ADMIN PROCESSES - การแยกชุดคำสั่งที่ใช้ทำงานระดับ Server Admin  ออกจาก Application ของเรา



## 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
## Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |



## 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
## Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

## Build the application

There is a couple of prerequisite to build this application
* Node.js 4.4.5 (LTS)
* mongo 3.2

## Routes exposed
| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

## Setup
* Install Sails.js (it's to Node.js what RoR is to Ruby): sudo npm install sails -g
* Create the application: sails new messageApp && cd messageApp
* Create the message api: sails generate api message
* Launch the application: sails lift

## First tests

* Create new messages

		curl -XPOST http://localhost:1337/message?text=hello
		curl -XPOST http://localhost:1337/message?text=hola


* Get list of messages

      curl http://localhost:1337/message
		[
       {
         "text": "hello",
         "createdAt": "2015-11-08T13:15:15.363Z",
         "updatedAt": "2015-11-08T13:15:15.363Z",
         "id": "5638b363c5cd0825511690bd"
       },
       {
         "text": "hola",
         "createdAt": "2015-11-08T13:15:45.774Z",
         "updatedAt": "2015-11-08T13:15:45.774Z",
         "id": "5638b381c5cd0825511690be"
       }
      	]
      
* Modify a message

		curl -XPUT http://localhost:1337/message/5638b363c5cd0825511690bd?text=hey

* Delete a message

		curl -XDELETE http://localhost:1337/message/5638b381c5cd0825511690be

* Get updates list of messages

		curl http://localhost:1337/message

      [
       {
         "text": "hey",
         "createdAt": "2015-11-08T13:15:15.363Z",
         "updatedAt": "2015-11-08T13:19:40.179Z",
         "id": "5638b363c5cd0825511690bd"
       }
      ]



## 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
## Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

## Build the application

There is a couple of prerequisite to build this application
* Node.js 4.4.5 (LTS)
* mongo 3.2

## Routes exposed
| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

## Setup
* Install Sails.js (it's to Node.js what RoR is to Ruby): sudo npm install sails -g
* Create the application: sails new messageApp && cd messageApp
* Create the message api: sails generate api message
* Launch the application: sails lift

## First tests

* Create new messages

		curl -XPOST http://localhost:1337/message?text=hello
		curl -XPOST http://localhost:1337/message?text=hola


* Get list of messages

      curl http://localhost:1337/message
		[
       {
         "text": "hello",
         "createdAt": "2015-11-08T13:15:15.363Z",
         "updatedAt": "2015-11-08T13:15:15.363Z",
         "id": "5638b363c5cd0825511690bd"
       },
       {
         "text": "hola",
         "createdAt": "2015-11-08T13:15:45.774Z",
         "updatedAt": "2015-11-08T13:15:45.774Z",
         "id": "5638b381c5cd0825511690be"
       }
      	]
      
* Modify a message

		curl -XPUT http://localhost:1337/message/5638b363c5cd0825511690bd?text=hey

* Delete a message

		curl -XDELETE http://localhost:1337/message/5638b381c5cd0825511690be

* Get updates list of messages

		curl http://localhost:1337/message

      [
       {
         "text": "hey",
         "createdAt": "2015-11-08T13:15:15.363Z",
         "updatedAt": "2015-11-08T13:19:40.179Z",
         "id": "5638b363c5cd0825511690bd"
       }
      ]
