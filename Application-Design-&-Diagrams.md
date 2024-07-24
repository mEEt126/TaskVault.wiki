### TaskVault App - Architecture Diagram. 
![Diagram](https://github.com/mEEt126/TaskVault/blob/dev_meet/Data/architeture_final1.jpg)

### Task Vault App - Database Design (ER Diagram). 
![Diagram](https://github.com/mEEt126/TaskVault/blob/dev_meet/Data/taskVault_ERDiagram.jpg)

### TaskVault App - Sequence Diagram

![Diagram](https://github.com/mEEt126/TaskVault/blob/dev_meet/Data/TaskVault_SequenceDiagram.jpg)

1. User or Admin logs into application using login api (POST /auth/login & POST /auth/logout apis are not protected using Keycloak)

2. Auth Service verify it using Keycloak REST APIs where user has to provide username & password. 

3. Keycloak verifies the credentials and generates access token along with refresh token and sends back to users/UI. Access token is JWT token which has all information regarding users and authorization permissions. 

** Now user has been authenticated and it has certain authorization permission in the application.

4. Token will be shared to user. 

5. User(All user with Admin role) can register new user and provide credentials to user for application. 

6. User can perform certain task such as view all users from database and task associated with particular user. 

7. User can create task and assign certain task to other users. User can update ask and view status and due date of tasks.     

a,b,c : Here all protected APIS/resources will validate user's/requests access token with Keycloak and verifies its role and scope of actions before each requests. 

8. Notification will generated/publish to RabbitMQ instance and it will persist it for async coomunication. As of now, task related messages can be generated and passed to event service for history/tracking. 

9. As and when Event service is available, it consumes all messages and generates notification to user. As of now, mail will be send to user which updates about the task events

10. Mail will be send to users. 

11. Users can log-out from applications.  


### TaskVault App - Deployment Diagram
![Diagram](https://github.com/mEEt126/TaskVault/blob/dev_meet/Data/deployment-taskvault1.jpg)


