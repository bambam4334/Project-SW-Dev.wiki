# Design Pipeline Frontend
#### [Task 6](https://github.com/bambam4334/Project-SW-Dev/wiki/Task-6)
 ###   Pull Code
```
 checkout scm
```
###   Setup Environment
```
 withEnv(["cookieKey"="RLABWEBAPPLICATION"])
```
 ###   Download Dependencies
```
"dependencies": {
    "axios": "^0.26.1",
    "cookie-session": "^2.0.0",
    "dotenv": "^16.0.0",
    "ejs": "^3.1.6",
    "express": "^4.17.3",
    "node-fetch": "^2.6.7",
    "nodemon": "^2.0.15"
}

"devDependencies": {
    "jest": "^27.5.1"
}
```
 ###  Deploy development branch
```
 echo 'automatic deploy development branch to heroku'
```
 ###  Unit Test
```
 sh 'npm run test-unit'
```
 ###  Component Test
```
 sh 'npm run test-component'
```
 ###  Integration Test
```
 sh 'npm run test-integration'
```
 ###  E2E testing
```
 sh 'npm run test-e2e'
```
 ###  Deploy main branch
```
 echo 'automatic deploy main branch to heroku'
```

# Build
| Date  | Build | Build Success  | Build Failure |
| :-------------: | :-------------: |  :-------------: | :------------: | 
|2022/03/20|9|1|8|
|2022/03/21|6|6|0|
|2022/03/26|1|0|1|
|2022/03/27|1|0|1|
|2022/03/31|4|1|3|

----------
# Design Pipeline  Backend
###  Pull Code
```
 checkout scm
```
###  Setup Environment
```
 withEnv(['SECRET=RLAB', 'MONGODB_URI=mongodb+srv://it-kmitl-book-service:rlYoI93uugf5H4sJ@book-service-east.zgdyk.mongodb.net/plt-book-service? 
 retryWrites=true&w=majority'])
```
 ###  Download Dependencies
```
 sh 'npm install'
```
```
"dependencies": {
  "bcryptjs": "^2.4.3",     
  "cors": "^2.8.5",     
  "cypress": "^9.5.2",     
  "dotenv": "^16.0.0",     
  "express": "^4.17.3",     
  "express-validator": "^6.14.0",     
  "jsonwebtoken": "^8.5.1",     
  "jwt-check-expiration": "^1.0.5",     
  "mongoose": "^6.2.4",     
  "nodemon": "^2.0.15",          
  "typescript": "^4.6.2"
}

"devDependencies": {
    "jest": "^27.5.1"
}
```
 ###  Deploy development branch
```
 echo 'automatic deploy development branch to heroku'
```
 ###  Unit Test
```
 sh 'npm run test-unit'
```
 ### Integration Test
```
 sh 'npm run test-integration'
```
 ###  E2E testing
```
 sh 'npm run test-e2e'
```
 ###  Deploy main branch
```
 echo 'automatic deploy main branch to heroku'
```

# Build
| Date  | Build | Build Success  | Build Failure |
| :-------------: | :-------------: |  :-------------: | :------------: | 
|2022/03/20|6|0|6|
|2022/03/21|1|0|1|
|2022/03/26|1|0|1|
|2022/03/27|13|1|12|
|2022/03/31|2|1|1|

# Docker Hub

- Frontend: https://hub.docker.com/r/nanazaki/team-12-frontend
- Backend: https://hub.docker.com/r/nanazaki/team-12-backend

# How to Create Dockerfile

## Frontend

### Dockerfile
```
# Use Node Version 12
FROM node:12

# Locate Directory
WORKDIR /app

# Copy Dependencies
COPY package*.json ./

# Install Dependencies
RUN npm install

# Copy to Docker
COPY . .

# Setup Environment Variable
ENV PORT=8080
ENV cookieKey=RLABWEBAPPLICATION

# Port to Expose
EXPOSE 8080

# Script for Running
CMD [ "npm", "start" ]
```

### docker-compose.yml

```
version: "3"

services:
  web:
    build: .
    command: npm run start
    ports:
      - "5000:8080"
```

## Backend

### Dockerfile
```
# Use Node Version 12
FROM node:12

# Locate Directory
WORKDIR /app

# Copy Dependencies
COPY package*.json ./

# Install Dependencies
RUN npm install

# Copy to Docker
COPY . .

# Setup Environment Variable
ENV PORT=8080
ENV SECRET=RLAB
ENV MONGODB_URI=mongodb+srv://it-kmitl-book-service:rlYoI93uugf5H4sJ@book-service-east.zgdyk.mongodb.net/plt-book-service?retryWrites=true&w=majority

# Port to Expose
EXPOSE 8080

# Script for Running
CMD [ "npm", "start" ]
```

### docker-compose.yml

```
version: '3'

services:
  web:
    build: .
    command: npm run start
    ports:
      - "3000:8080"
```

### .dockerignore
```
node_modules/
```

# Best Practices for Writing Dockerfile

### Create Ephemeral Containers

```
Image ที่กำหนดโดย Dockerfile ควรสร้าง Container แบบชั่วคราว หมายความว่า Container 
สามารถหยุดและทำลายได้ จากนั้นจึงสามารถสร้างใหม่และแทนที่ด้วย Configuration ขั้นต่ำที่สุดที่เป็นไปได้
```

### Understand Build Context

```
เมื่อใช้คำสั่ง docker build Directory ของการทำงานปัจจุบันจะเรียกว่า Build Context ตามค่าเริ่มต้น
Dockerfile จะถูกสร้างไว้ที่นี่ แต่จะสามารถระบุตำแหน่งอื่นได้ด้วย File Flag (-f) ไม่ว่า Dockerfile
จะอยู่ที่ใด Recursive Comment ทั้งหมดของไฟล์และ Directory ปัจจุบันจะถูกส่งไปยัง Docker daemon เป็น Build Context
```

### Pipe Dockerfile through stdin

```
Docker สามารถสร้าง Image โดยการ Piping Dockerfile ผ่าน stdin ด้วย Build Context 
ในเครื่อง การ Piping Dockerfile ผ่าน stdin อาจมีประโยชน์ในการสร้างแบบครั้งเดียวโดยไม่ต้องเขียน 
Dockerfile ลง Disk หรือในสถานการณ์ที่สร้าง Dockerfile และไม่ควรคงอยู่ในภายหลัง
```

### Exclude with .dockerignore

```
หากต้องการแยกไฟล์ที่ไม่เกี่ยวข้องกับ Build (โดยไม่ปรับโครงสร้างที่เก็บ Source ใหม่) สามารถใช้ไฟล์ .dockerignore ได้ 
ไฟล์นี้สนับสนุนรูปแบบการยกเว้นที่คล้ายกับไฟล์ .gitignore
```

### Use Multi-Stage Builds

```
Multi-Stage Builds ช่วยให้ลดขนาดของ Image สุดท้ายได้อย่างมาก โดยไม่ต้องพยายามลดจำนวนเลเยอร์และไฟล์ระดับกลาง
```

### Don’t Install Unnecessary Packages

```
เพื่อลดความซับซ้อนของขนาดไฟล์ Dependencies และเวลาสร้าง ควรหลีกเลี่ยงการติดตั้งแพ็คเกจพิเศษ
ที่ไม่จำเป็นเพียงเพราะอาจ "ดีที่จะมี"
```

### Decouple Applications

```
แต่ละ Container ควรมีข้อกังวลเพียงข้อเดียว การแยก Application ออกเป็นหลาย Container ช่วยให้สามารถ
Scale Horizontally และนำ  Container กลับมาใช้ใหม่ได้ง่ายขึ้น
```

# Dockerfile Instruction (Used)

### FROM

```
Whenever possible, use current official images as the basis for your images.
```

### WORKDIR

```
You should always use absolute paths for your WORKDIR. Also, you should use WORKDIR 
instead of proliferating instructions like RUN cd … && do-something, which are hard to read, 
troubleshoot, and maintain.
```

### ADD OR COPY

```
Although ADD and COPY are functionally similar, generally speaking, COPY is preferred.
That’s because it’s more transparent than ADD. COPY only supports the basic copying of
local files into the container, while ADD has some features 
(like local-only tar extraction and remote URL support) that are not immediately obvious.
Consequently, the best use for ADD is local tar file auto-extraction into the image, 
as in ADD rootfs.tar.xz /.
```

### RUN

```
Split long or complex RUN statements on multiple lines separated with 
backslashes to make your Dockerfile more readable, understandable, and maintainable.
```

### ENV

```
To make new software easier to run, you can use ENV to update the PATH environment variable
for the software your container installs.
```

### EXPOSE

```
Indicates the ports on which a container listens for connections.
```

### CMD

```
The CMD instruction should be used to run the software contained in your image,
along with any arguments. CMD should almost always be used in the form of 
CMD ["executable", "param1", "param2"…].
```

# Line Change and Commit
| Case No.  | Name | Line Change (%)  | No. of Commit (%) |
| :-------------: | :-------------: |  :-------------: | :------------: | 
| 1 |bambam4334| 538    (18%) |82     (28%)|
| 2 |Phuwadech153| 410    (13%) |27     (9%)| 
| 3 |aynipus|397    (13%)|63     (21%)|
| 4 |pateerapat |651    (21%)|25     (8%)|
| 5 |Supisaraporn |557    (18%)|43     (14%)|
| 6 |TheonlyEuro |491    (16%)|57     (19%)|