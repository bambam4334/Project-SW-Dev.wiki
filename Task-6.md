# Design Pipeline Frontend
 ###   Pull Code
```
git branch: 'development', url: 'https://github.com/pateerapat/read-like-a-book.git'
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
    "cypress": "^9.5.2",
    "dotenv": "^16.0.0",
    "ejs": "^3.1.6",
    "express": "^4.17.3",
    "node-fetch": "^2.6.7",
    "nodemon": "^2.0.15"
  }
```
 ###  Unit Test
```
 sh 'npx cypress run --spec "cypress/integration/unit-testing.js"'
```
 ###  Component Test
```
sh 'npx cypress run --spec "cypress/integration/component-testing.js"'
```
 ###  Integration Test
```
sh 'npx cypress run --spec "cypress/integration/integration-testing.js"'
```
 ###  E2E testing
```
sh 'npx cypress run --spec "cypress/integration/e2e-testing.js"'
```
 ###  Deploy
```
Deploy with Docker🐋 on Heroku
```
----------
# Design Pipeline  Backend
###  Pull Code
```
git branch: 'development', url: 'https://github.com/pateerapat/book-test-api.git'
```
###  Setup Environment
```
withEnv(['SECRET=RLAB',
'MONGODB_URI=mongodb+srv://it-kmitl-book-service:rlYoI93uugf5H4sJ@book-service-east.zgdyk.mongodb.net/plt-book-service?retryWrites=true&w=majority'])
```
 ###  Download Dependencies
```
 sh 'npm install'
```
```
"dependencies": {    
  "@cypress/code-coverage": "^3.9.12",     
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
```
 ###  Unit Test
```
 sh 'npx cypress run --spec "cypress/integration/unit-testing.js"'
```
 ### Integration Test
```
sh 'npx cypress run --spec "cypress/integration/integration-testing.js"'
```
 ###  E2E testing
```
sh 'npx cypress run --spec "cypress/integration/e2e-testing.js"'
```
 ###  Deploy
```
Deploy with Docker🐋 on Heroku
```
# Line Change and Commit
| Case No.  | Name | Line Change (%)  | No. of Commit (% |
| :-------------: | :-------------: |  :-------------: | :------------: | 
| 1 |bambam4334| 537    (21%) |81     (28%)|
| 2 |Phuwadech153| 410    (16%) |27     (9%)| 
| 3 |aynipus|397    (15%)|63     (22%)|
| 4 |pateerapat |345    (13%)|21     (7%)|
| 5 |Supisaraporn |557    (21%)|43     (15%)|
| 6 |TheonlyEuro |362    (14%)|54     (19%)|