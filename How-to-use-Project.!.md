### Step By Step Processes to work with TaskVault - App

#### Prerequisites : Docker Desktop & any one IDE (VSCode Recommended) 

#### Project Directory Structure : (General Structure)
TaskVault/ <br />
├── name_service/ <br />
│   ├── src/ <br />
│   │── .env <br />
│   ├── Dockerfile <br />
│   ├── package.json <br />
│   └── ... <br />
.  <br />
. <br />
. <br />
├── resources/ <br /> 
├── docker-compose.yml <br />
└── README.md <br />
 * Each service is defined in the specific folder and has all required codes to run 
 * Resources directory has standalone docker instances to run for postgres, rabbitmq and keycloak
 * env variables need to setup as per requirements as at some points code consists of hard coded ports, will update it soon. 


#### KeyCloak Instance Setup 
* Go to ` cd /TaskVault/resources/keycloak`
* Use command : `docker build -t tag_name .`
* Now as we have our image file, run command docker : `docker run -p 8080:8080 tag_name`
* This will setup keycloak instance inside docker environment and it will expose 8080 port to outside 
* Now from resources we can create realm for our project and make default users for our use cases. 

#### RabbitMQ Insatnce Setup
* Go to `cd /TaskVault/resources/RabbitMQ`
* Use command: `docker build -t tag_name .`
* Now this will build image file for RabbitMQ instance, to run use command: `docker run -p 5672:5672 -p 15672:15672 tag_name`
* Now this will set up rabbitMQ instance inside docker environment and it will expose port 5672 for amqp protocol and 15672 for rabbitMQ management UI, to monitor queues. 

#### Postgres Instance Setup
* Go to `cd /TaskVault/resources/postgres`
* Use command: `docker build -t tag_name .`
* To run: `docker run -p 5432:5432 -d tag_name`
* This will run in detached mode and set up 3 require databases for services
* Important to check permission of init-db.sh file. It must be executable file. 

#### pgadmin Instance Setup
* This is require to monitor and view database table records for different tables and analysis of APIs. 
* run: `docker run --name pgadmin-container -p 0.0.0.0:5050:80 -e PGADMIN_DEFAULT_EMAIL=admin@domain.com -e PGADMIN_DEFAULT_PASSWORD=admin -e PGADMIN_LISTEN_ADDRESS=0.0.0.0 -d dpage/pgadmin4`
* This will expose port 5050 for pgAdmin web ui. User: admin@domain.com and password: admin
* Need to connect to our databases which is exposed at 5432 port using local server setup

#### Services Setup
* For starting all service follow these steps for each. <br />
&nbsp; - Go inside specific service directory <br />
&nbsp; - Build image file using cmd: `docker build -t tag_name . ` <br />
&nbsp; - Run image file using cmd: `docker run -p 300x:300x tag_name`  <br />
&nbsp;&nbsp; (here 0:AuthService, 1: User Service, 2: Task Service, 3: Event Service) <br />
&nbsp; - We can make it with Docker-compose file as well. (PENDING) <br />
