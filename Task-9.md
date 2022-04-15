## Update Pipeline
- [Frontend](http://128.199.188.21:8080/job/team-12-frontend/) (team-12-frontend)
- [Backend](http://128.199.188.21:8080/job/team-14-backend/) (team-12-backend)

## New Feature 

* [our new feature](https://github.com/bambam4334/Project-SW-Dev/wiki/New-Feature) 
## Deploy ไปยังเครื่อง Server ด้วย Docker หรือ Docker compose ที่กำหนดให้
- Frontend - http://159.65.12.177:2515/
- Backend - http://159.223.45.216:2515/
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

### OWASP Docker Top 10 
* #### D1 Secure User Mapping 
	คือ application ใน container ไม่ควร run ด้วย root
    
* #### D2 Patch Management Strategy 
	ไม่ว่าจะเป็นเครื่อง host, base image และเครื่องมือในการจัดการ container อะไรมักจะมี security bug เสมอ ดังนั้นจำเป็นต้องมีการจัดการเรื่องของการทำ patching แบบปกติและฉุกเฉินไว้ด้วย
    
* #### D3 Network Separation and Firewalling 
	คือ การออกแบบ network ของระบบสำคัญมาก ๆ ทั้ง network ของเครื่องมือในการจัดการ ทั้ง network ของ container ต่าง ๆ ว่า container ใดจะเข้าถึงได้จากภายในเท่านั้นหรือภายนอกเท่านั้น
* #### D4 Secure Defaults and Hardening 
	คือ การทำให้แน่ใจว่ามีเพียงสิ่งที่เราต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่ ไม่ว่าจะเป็นที่ host, container และเครื่องมือในการจัดการ
* #### D5 Maintain Security Contexts 
	คือ การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เป็นต้น เพื่อให้สามารถจัดการความปลอดภัยแยกกัน ซึ่งช่วยลดความผิดพลาดได้ดีขึ้น
* #### D6 Protect Secrets 
	คือ การจัดการพวก secret ต่าง ๆ ให้ดีทั้ง password, token และ private key เป็นต้น
* #### D7 Resource Protection 
	คือ การจัดการใช้งาน resource ของแต่ละ container ให้อยู่ในขอบเขตที่กำหนดเสมอ (limit resources) ทั้ง CPU, Memeory, Disk และ Network เพื่อไม่ให้ไปกระทบต่อการทำงานของ container อื่น ๆ
    
* #### D8 Container Image Integrity and Origin 
	คือ การจัดการ Image ที่ปลอดภัย ว่าจะไม่ถูกเปลี่ยนแปลงตั้งแต่ต้นจนถึงการ deploy
* #### D9 Follow Immutable Paradigm 
	คือ container ส่วนใหญ่ไม่ต้องการเขียนข้อมูลหรือ mount ไปยัง file system ดังนั้นกำหนดให้ container ทำงานแบบ read-only ก็พอ ช่วยทำให้มีความปลอดภัยมากขึ้น
* #### D10 Logging 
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



### 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
### Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |



### 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
### Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

### Build the application

There is a couple of prerequisite to build this application
* Node.js 4.4.5 (LTS)
* mongo 3.2

### Routes exposed
| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

### Setup
* Install Sails.js (it's to Node.js what RoR is to Ruby): sudo npm install sails -g
* Create the application: sails new messageApp && cd messageApp
* Create the message api: sails generate api message
* Launch the application: sails lift

### First tests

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



### 12 Factor Application

- ปัจจุบันแอปพลิเคชันจำนวนมากใช้บริการในระบบคลาวด์ บนโครงสร้างพื้นฐานของผู้ให้บริการระบบคลาวด์ เช่น Amazon AWS, Google Compute Engine, DigitalOcean, Rackspace, OVH เป็นต้น

		Heroku คือ PaaS ที่อาศัย Amazon AWS และทำให้การปรับใช้แอปพลิเคชันทำได้ง่ายเหมือนกับ git push heroku master 
    
### Organisation of this lab
 - เริ่มต้นด้วยการสร้างแอปพลิเคชัน Node.js เป็น HTTP Rest API exposing CRUD (Create / Read / Update / Delete)

| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

### Build the application

There is a couple of prerequisite to build this application
* Node.js 4.4.5 (LTS)
* mongo 3.2

### Routes exposed
| Commit Type  | Pattern  | Description  |
| ------------- | ------------- |  ------------- | 
| GET | /message  | list all message |
| POST | /message  | get message with ID |
| PUT | /message/ID  | modify message with ID |
| DELETE | /message/ID | delete message with ID |

### Setup
* Install Sails.js (it's to Node.js what RoR is to Ruby): sudo npm install sails -g
* Create the application: sails new messageApp && cd messageApp
* Create the message api: sails generate api message
* Launch the application: sails lift

### First tests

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
##### 1 . Codebase
- Create a repo on Github
- Put the code under git
		
        $ echo "# messageApp" >> README.md
		$ git init
		$ git add .
		$ git commit -m 'First commit'
		$ git remote add origin git@github.com:GITUSER/messageApp.git
		$ git push origin master
        
##### 2 . Dependencies

Declaration are done in package.json file.

Let's add sails-mongo (mongodb driver) as we'll need it very quicky

		npm install sails-mongo --save

The package.json file should look like the following:

    {
      "name": "messageApp",
      "private": true,
      "version": "0.0.0",
      "description": "a Sails application",
      "keywords": [],
      "dependencies": {
        "ejs": "2.3.4",
        "grunt": "0.4.5",
        "grunt-contrib-clean": "0.6.0",
        "grunt-contrib-coffee": "0.13.0",
        "grunt-contrib-concat": "0.5.1",
        "grunt-contrib-copy": "0.5.0",
        "grunt-contrib-cssmin": "0.9.0",
        "grunt-contrib-jst": "0.6.0",
        "grunt-contrib-less": "1.1.0",
        "grunt-contrib-uglify": "0.7.0",
        "grunt-contrib-watch": "0.5.3",
        "grunt-sails-linker": "~0.10.1",
        "grunt-sync": "0.2.4",
        "include-all": "~0.1.6",
        "rc": "1.0.1",
        "sails": "~0.12.3",
        "sails-disk": "~0.10.9",
        "sails-mongo": "^0.12.0"  // Newly added dependency
      },
      "scripts": {
        "debug": "node debug app.js",
        "start": "node app.js"
      },
      "main": "app.js",
      "repository": {
        "type": "git",
        "url": "git://github.com/GITUSER/messageApp.git"
      },
      "author": "AUTHOR",
      "license": ""
		}
        
Dependencies are isolated within node-modules folder where all the npm libraries are compiled and installed.

    $ ls node_modules/
    ejs                  grunt-contrib-coffee grunt-contrib-cssmin grunt-contrib-uglify grunt-sync           sails
    grunt                grunt-contrib-concat grunt-contrib-jst    grunt-contrib-watch  include-all          sails-disk
    grunt-contrib-clean  grunt-contrib-copy   grunt-contrib-less   grunt-sails-linker   rc                   sails-mongo
    
   #### 3 . Configuration
   In config/connections.js, we define the mongo connection and use MONGO_URL environment variable to pass the mongo connection string.

    module.exports.connections = {
      mongo: {
        adapter: 'sails-mongo',
        url: process.env.MONGO_URL
      }
	};
In config/model.js, we make sure the mongo connection defined above is the one used.

    module.exports.models = {
      connection: 'mongo',
      migrate: 'safe'
    };
Those changes enable to provide a different MONGO_URL very easily as it's defined in the environment.

#### 4 . External services
Handle external services as external resources of the application.

Examples:

- database 
- log services
- ...

This ensure the application is loosely coupled with the services so it can easily switch provider or instance if needed

#### 5 . Build / Release / Run
We'll use Docker in the whole development pipeline. We will start by adding a Dockerfile that will help define the build phase (during which the dependencies are compiled in node-modules folder)

    FROM node:4.4.5
    ENV LAST_UPDATED 20160617T185400

    # Copy source code
    COPY . /app

    # Change working directory
    WORKDIR /app

    # Install dependencies
    RUN npm install

    # Expose API port to the outside
    ENV PORT 80
    EXPOSE 80

    # Launch application
    CMD ["npm","start"]
Let's build our application $ docker build -t message-app:v0.1 .

And verify the resulting image is in the list of available images

      $ docker images
      REPOSITORY        TAG           IMAGE ID           CREATED             SIZE
      message-app       v0.1          f35464cf4b0b       2 seconds ago       769 MB
Now the image (build) is available, execution environment must be injected to create a release.

There are several options to inject the configuration in the build, among them

- create a new image based on the build 
- define a Compose file
We'll go for the second option and define a docker-compose file where the MONGO_URL will be set with the value of the execution environment


    version: '3'
    services:
      mongo:
        image: mongo:3.2
        volumes:
          - mongo-data:/data/db
        expose:
          - "27017"
      app:
        image: message-app:v0.1
        ports:
          - "8000:80"
        links:
          - mongo
        depends_on:
          - mongo
        environment:
          - MONGO_URL=mongodb://mongo/messageApp
    volumes:
      mongo-data:
      
This file defines a release as it considers a given build and inject the execution environment.

The run phase can be done manually with Compose CLI or through an orchestrator (Docker Cloud).

Compose CLI enables to run the global application as simple as docker-compose up -d

#### 6 - Processes
An application is made up of several processes.

Each process must be stateless and must not have local storage (sessions, ...).

This is required

- for scalability
- fault tolerance (crashes, ...)

### What does that mean for our application ?
  
In config/sessions.js, we need to modify the adapter to store session in a distributed Redis kv store (MongoDB is another possible option).

    module.exports.session = {
      ...
      adapter: 'redis',
      host: process.env.REDIS_HOST || 'localhost',
      ...
    };
Once done, the app needs to be rebuilt docker build -t message-app:v0.2 .

REDIS_HOST needs to be added to the docker-compose file as the new release will run against this kv store.

    version: '3'
    services:
      mongo:
        image: mongo:3.2
        volumes:
          - mongo-data:/data/db
        expose:
          - "27017"
      kv:
        image: redis:alpine
        volumes:
          - redis-data:/data
        expose:
          - "6379"
      app:
        image: message-app:v0.2 # New version taking into account REDIS_URL
        ports:
          - "8000:80"
        links:
          - mongo
        depends_on:
          - mongo
        environment:
          - MONGO_URL=mongodb://mongo/messageApp
          - REDIS_URL=redis
    volumes:
      mongo-data:
      redis-data:

#### 7 . Port binding
* Docker already handles that for us, as we can see in the docker-compose file. The app container exposes port 80 internally and the host maps it against its port 8000.

      version: '3'
      services:
        mongo:
          image: mongo:3.2
          volumes:
            - mongo-data:/data/db
          expose:
            - "27017"
        kv:
          image: redis:alpine
          volumes:
            - redis-data:/data
          expose:
            - "6379"
        app:
          image: message-app:v0.2 # New version taking into account REDIS_URL
          ports:
            - "8000:80"     // app service is exposed on the port 8000 of the host
          links:
            - mongo
          depends_on:
            - mongo
          environment:
            - MONGO_URL=mongodb://mongo/messageApp
            - REDIS_URL=redis
        volumes:
          mongo-data:
          redis-data:

	If several instances of the app services needs to be deployed, the configuration above cannot be used as a given port on the host cannot map several ports in the containers.

	In this case, we can use a load balancer to which the host will map a port. The load balancer will then be in charge to balance the traffic on the different instances of the services.
   
   
   #### 8 . Concurrency
   Horizontal scalability with the processes model.

The app can be seen as a set of processes of different types

- web server
- worker
- cron

Each process needs to be able to scale horizontally, it can have its own internal multiplexing.
   


 #### 9 . Disposability
 Below is an example of how Kafka (and zookeeper) could be added to our docker-compose file. Of course, this means the application has been slightly changed to be able to write and read to/from Kafka.

      #Kafka message broker
      zookeeper:
        image: wurstmeister/zookeeper
        ports:
          - "2181:2181"
      kafka:
        image: wurstmeister/kafka
        ports:
          - "9092:9092"
        links:
          - zookeeper:zk
        environment:
          KAFKA_ADVERTISED_HOST_NAME: 192.168.99.100
          KAFKA_CREATE_TOPICS: "DATA:1:1"
        volumes:
          - /var/run/docker.sock:/var/run/docker.sock

 #### 10 . Dev / Prod parity
 
The docker-compose file we built so far can be ran on the local machine or on any Docker Host. So Docker really shines at this level as it handles everything for us.

The exact same application can run on each environment.


 #### 11 . Logs
 In order to centralize the logs, we can add a log service in our docker-compose file. The API token (provided by logentries) needs to be added to the service.

As we can see in the volume section, the Docker socket needs to be mounted so logentries container can retrieve each logs emitted by the running containers and send them to logentries external service.

    log:
      command: '-t XXXXXX-XXXXX-XXXXX-XXXXX'
      image: 'logentries/docker-logentries’
      restart: always
      volumes:
        - '/var/run/docker.sock:/var/run/docker.sock'

 #### 12 . Admin processes
 In the docker-compose file we could define an admin service that is ran at the same time as the application and in which we could 
 
 	jump docker exec -ti ADMIN_CONTAINER_ID bash 
    
   to execute some admin tasks. The container is able to access all the other containers of the application (provided it belongs to the same networks)
  
## ข้อมูลการทำงานของทีม
* สรุปจำนวนครั้งในการ build แบบอัตโนมัติของทุกวันในสัปดาห์นี้ (2022/04/11 - 2022/04/17)

* ข้อมูลของ stat จาก wiki และ code