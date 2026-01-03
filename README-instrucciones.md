Requisitos Previos

----------------------



Docker



Docker Compose



Git (opcional)



Estructura del Proyecto

--------------------------



/

├── app/                → Código fuente de Spring Boot

├── docker-compose.yml

└── README.md



Puesta en Marcha

----------------



Clonar el repositorio:



git clone https://github.com/usuario/mi-emv-web-ci-cd.git

cd mi-emv-web-ci-cd



Levantar el entorno:

docker compose up -d



Conexión a los Servicios



Aplicación Java

http://localhost:8080



phpMyAdmin

http://localhost:8081

Usuario: devuser

Contraseña: devpassword



MySQL

Host: localhost

Puerto: 3306

Base de datos: emv\_db

Usuario: devuser

Contraseña: devpassword



Pruebas y Validación

---------------------



Verificar que los contenedores están levantados:



docker ps



Entrar al contenedor MySQL:



docker exec -it emv-mysql bash

mysql -u devuser -p



Crear una tabla de prueba:



CREATE TABLE prueba (

id INT AUTO\_INCREMENT PRIMARY KEY,

nombre VARCHAR(50)

);



Comprobar que phpMyAdmin accede correctamente.



Entrega

---------



Sube a GitHub:



docker-compose.yml



README.md



Carpeta app/ con tu proyecto Java

