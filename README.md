## Objetivo

Aplicacion con el objetivo de asignar un valor estimado a tareas que forman parte de un proyecto SCRUM

## Arquitectura

Navegador -> Node Gateway -> PHP API -> MySQL
Navegador -> Node Gateway -> Python ML API

## Servicios

- gateway: frontend y API Gateway.
- php-api: CRUD de tareas.
- python-ml: prediccion de puntos Scrum.
- mysql: base de datos relacional.

## Endpoints principales

- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/:id/status
- POST /api/predict

## Base de datos

Tabla principal: tasks.

## Como ejecutar localmente

docker compose up --build

## URL desplegada

http://miniscrumdistribuido-dockertest-a0jw4t-e7a076-10-14-255-94.traefik.me/

## Evidencias

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)


## Retrospectiva

Que salio bien: La aplicacion fue desplegada exitosamente y parece que funciona segun se busca

Que fue dificil: Los errores a la hora de hacer el despliegue

Que mejoraria: Creo que el sistema de tareas registradas no funciona del todo