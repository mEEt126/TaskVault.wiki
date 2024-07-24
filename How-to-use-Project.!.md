### Step By Step Processes to work with TaskVault - App

#### Prerequisites : Docker Desktop & any one IDE (VSCode Recommended) 

#### Project Directory Structure : 
`
TaskVault/
├── auth-service/
│   ├── src/
│   │── .env
│   ├── Dockerfile
│   ├── package.json
│   └── ...
├── user-service/
│   ├── src/
│   │── .env
│   ├── Dockerfile
│   ├── package.json
│   └── ...
├── task-service/
│   ├── src/
│   │── .env
│   ├── Dockerfile
│   ├── package.json
│   └── ...
├── event-service/
│   ├── src/
│   │── .env
│   ├── Dockerfile
│   ├── package.json
│   └── ...
├── resources/
│   ├── keycloak/
│   │   ├── Dockerfile
│   │   └── ...
│   ├── rabbitmq/
│   │   ├── Dockerfile
│   │   └── ...
│   ├── postgres/
│   │   ├── Dockerfile
│   │   ├── init-db.sh
│   │   └── ...
├── docker-compose.yml
└── README.md
`

#### KeyCloak Instance Setup
#### RabbitMQ Insatnce Setup
#### Postgres Instance Setup
#### Services Setup


