### Step By Step Processes to work with TaskVault - App

#### Prerequisites : Docker Desktop & any one IDE (VSCode Recommended) 

#### Project Directory Structure : (General Structure)
TaskVault/
├── name_service/
│   ├── src/
│   │── .env
│   ├── Dockerfile
│   ├── package.json
│   └── ...
.
.
.
├── resources/
├── docker-compose.yml
└── README.md
 * Each service is defined in the specific folder and has all required codes to run 
 * Resources directory has standalone docker instances to run for postgres, rabbitmq and keycloak
 * env variables need to setup as per requirements as at some points code consists of hard coded ports, will update it soon. 


#### KeyCloak Instance Setup
#### RabbitMQ Insatnce Setup
#### Postgres Instance Setup
#### Services Setup


