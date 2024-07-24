### APIs for TaskVault Project 


* You can find postman collection file at `cd /Data/POSTMAN/`

## Keycloak 

POST: http://localhost:8080/realms/TaskVault_Core/protocol/openid-connect/token  (to fetch access token) <br />
POST: http://localhost:8080/admin/realms/TaskVault_Core/users (to create/register user in the keycloak) <br />

## Authentication Service
POST: http://localhost:3000/auth/register (To register new user) <br />
POST: http://localhost:3000/auth/login (Login into application) <br />
POST: http://localhost:3000/auth/logout (Log out from application) <br />

## User Service
POST: http://localhost:3001/users/registerUser (To create new user in the application) <br />
GET: http://localhost:3001/users/4 (To get specific user with user id) <br />
GET: http://localhost:3001/users/ (To fetch all users in the system) <br />
PUT: http://localhost:3001/users/1 (To update users) <br />
DEL: http://localhost:3001/users/1 (To delete user with userId) <br />

## Task Service
POST: http://localhost:3002/tasks/ (To create new task) <br />
POST: http://localhost:3002/tasks/assign (To assign a task to specific user) <br />
PUT: http://localhost:3002/tasks/1 (To Update specific task) <br />
GET: http://localhost:3002/tasks/ (To fetch all task) <br />
GET: http://localhost:3002/tasks/1 (To fetch task with taskId) <br />
GET: http://localhost:3002/tasks/tasks/3 (To fetch all tasks with userId) <br />
GET: http://localhost:3002/tasks/2/users (To fetch all users with taskID) <br />
GET: http://localhost:3002/tasks/6/status (To fetch the status of task with taskId) <br />

## Event Service
GET: http://localhost:3003/events/ (To fetch all events) <br />

 

