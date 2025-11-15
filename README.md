📘 README — Cluster MongoDB con NGINX Load Balancer usando Docker Compose
📌 Descripción del Proyecto

Este proyecto implementa un clúster de MongoDB compuesto por tres instancias configuradas en un Replica Set, acompañado de un balanceador de carga Nginx que distribuye conexiones entrantes usando el módulo stream (nivel TCP).

Todo se orquesta con Docker Compose, permitiendo desplegar la arquitectura completa con un solo comando.

🏗️ Arquitectura del Sistema
                   ┌─────────────────────┐
                   │      Cliente         │
                   │   (mongosh, app)     │
                   └──────────┬──────────┘
                              │ puerto 8080
                       ┌──────┴───────────┐
                       │     NGINX LB      │
                       │   (Balanceador)   │
                       └──────┬───────────┘
       ┌──────────────────────┼────────────────────────┐
       │                      │                        │
┌─────────────┐      ┌─────────────┐        ┌─────────────┐
│  MongoDB 1   │      │  MongoDB 2   │        │  MongoDB 3   │
│   PRIMARY    │      │  SECONDARY   │        │  SECONDARY   │
└─────────────┘      └─────────────┘        └─────────────┘

⚙️ Tecnologías Utilizadas

Docker

Docker Compose

MongoDB 6.x

Nginx (TCP load balancing)

Replica Set de MongoDB

📁 Estructura del Proyecto
📦 proyecto-mongo-cluster
 ┣ 📜 docker-compose.yml
 ┣ 📜 nginx.conf
 ┗ 📜 README.md

🚀 Cómo Ejecutar el Proyecto
1️⃣ Clonar el repositorio
git clone <tu-repo>
cd proyecto-mongo-cluster

2️⃣ Levantar los contenedores
docker compose up -d


Esto creará:

mongo1 (puerto 27017)

mongo2 (puerto 27018)

mongo3 (puerto 27019)

nginx (puerto 8080)

🔧 3️⃣ Inicializar el Replica Set

Conectarse al primer contenedor:

docker exec -it mongo1 mongosh


Ejecutar:

rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" }
  ]
});


Verificar estado:

rs.status()


Debe mostrar 1 PRIMARY y 2 SECONDARY.

🌐 4️⃣ Probar el Balanceador de Carga

Conectarse mediante NGINX (puerto 8080):

mongosh "mongodb://localhost:8080"


Cada conexión será redirigida hacia uno de los nodos del replica set usando least_conn.

🗄️ 5️⃣ Probar la Replicación

Insertar un dato en el PRIMARY:

use testdb
db.items.insertOne({ nombre: "prueba", fecha: new Date() })


Verificar en mongo2:

docker exec -it mongo2 mongosh
use testdb
db.items.find().pretty()


Y en mongo3 también deben aparecer los datos.

📜 docker-compose.yml
services:

  mongo1:
    image: mongo:6
    container_name: mongo1
    ports:
      - "27017:27017"
    networks:
      - mongo-net
    command: ["mongod", "--replSet", "rs0"]

  mongo2:
    image: mongo:6
    container_name: mongo2
    ports:
      - "27018:27017"
    networks:
      - mongo-net
    command: ["mongod", "--replSet", "rs0"]

  mongo3:
    image: mongo:6
    container_name: mongo3
    ports:
      - "27019:27017"
    networks:
      - mongo-net
    command: ["mongod", "--replSet", "rs0"]

  nginx:
    image: nginx:latest
    container_name: mongo-balancer
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - mongo1
      - mongo2
      - mongo3
    networks:
      - mongo-net

networks:
  mongo-net:
    driver: bridge

📜 nginx.conf
events {}

stream {
    upstream mongo_cluster {
        least_conn;
        server mongo1:27017;
        server mongo2:27017;
        server mongo3:27017;
    }

    server {
        listen 80;
        proxy_pass mongo_cluster;
    }
}

🧹 Cómo Detener la Arquitectura
docker compose down


Si deseas borrar datos también:

docker compose down -v

🧪 Pruebas Finales

✔ Replica Set inicializado
✔ MongoDB sincroniza datos
✔ Nginx balancea conexiones
✔ Todos los contenedores activos

📝 Autor

Saúl Cantos — Arquitectura de Sistemas Distribuidos