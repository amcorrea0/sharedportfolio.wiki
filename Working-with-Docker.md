**# Docker**

**## Jenkins**

Instalar Jenkins en el contenedor:

% docker pull jenkins/jenkins

<img width="585" alt="image" src="https://user-images.githubusercontent.com/121843579/220181484-49df465f-eeaf-43b8-81c0-133137d25ddb.png">

% docker images

<img width="503" alt="image" src="https://user-images.githubusercontent.com/121843579/220178677-afbe8937-98fc-4939-abea-6a91a8794a50.png">

% mkdir -p Documents/jenkins/jenkins_home

<img width="568" alt="image" src="https://user-images.githubusercontent.com/121843579/220181961-af684aa0-1813-451e-b5af-786ea5f50a94.png">

Create docker-compose.yml

https://github.com/amcorrea0/sharedportfolio/blob/dev/jenkins/docker-compose.yml

% docker-compose up -d

<img width="1228" alt="image" src="https://user-images.githubusercontent.com/121843579/220191188-2b27f2d9-d2a2-451d-a942-52129519760d.png">

Password Inicial: /var/jenkins_home/secrets/InitialAdminPassword

Para ingresar al contenedor:

% docker exec -ti jenkins bash

<img width="984" alt="image" src="https://user-images.githubusercontent.com/121843579/220192462-6489e356-2dbe-4770-879e-62fa742b9d1c.png">

