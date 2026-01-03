# TP-24: Containerisation Smart Home (Spring Boot & Angular)

Ce projet consiste en la conteneurisation d'une application Smart Home composée d'un backend Spring Boot, d'un frontend Angular et d'une base de données MySQL.

## Structure du Projet

- `Smart_Home_back`: API REST Spring Boot.
- `smartHome-front`: Application Web Angular.
- `docker-compose.yml`: Orchestration des services.

## Prérequis

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

## Lancement de l'application

Pour construire les images et lancer les conteneurs :

```bash
docker-compose up --build -d
```

## Accès aux services

- **Frontend** : [http://localhost](http://localhost)
- **Backend API** : [http://localhost:8085](http://localhost:8085)
- **PHPMyAdmin** : [http://localhost:8081](http://localhost:8081)

## Architecture Docker

- **Base de données** : MySQL 8.0
- **Backend** : Image basée sur `eclipse-temurin:17-jdk-alpine` (multi-stage build avec Maven).
- **Frontend** : Image basée sur `nginx:alpine` (multi-stage build avec Node.js).
  
  <img width="959" height="483" alt="1" src="https://github.com/user-attachments/assets/15103717-dc04-486f-bdbb-52e7ec66f5c6" />
  
<img width="960" height="470" alt="2" src="https://github.com/user-attachments/assets/ef669fb3-f2fc-4cf6-a06d-face3950a925" />

  

