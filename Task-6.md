# Design Pipeline Frontend
## pipeline
#### Frontend
 - Pull Code
```
```
- Setup Environment
```
```
 - Download Dependencies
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
}
```
 - Unit Test
```
```
 - Component Test
```
```
 - Integration Test
```
```
 - Deploy
```
```
#### Backend
- Pull Code
```
        stage('Pull code') {
            steps {
                git branch: 'development', url: 'https://github.com/pateerapat/book-test-api.git'
            }
```
- Setup Environment
```
stage('Setup environment') {
            steps {
                withEnv(['SECRET=RLAB', 'MONGODB_URI=mongodb+srv://it-kmitl-book-service:rlYoI93uugf5H4sJ@book-service-east.zgdyk.mongodb.net/plt-book-service?retryWrites=true&w=majority']) {
                    // some block
                }
            }
        }
```
 - Download Dependencies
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
 - Unit Test
```
```
 - Integration Test
```
```
 - Deploy
```
```