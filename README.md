# inventario-app

Catálogo de inventario con interfaz web y base de datos local. Este repositorio es el **punto de partida** de la tarea de CI/CD — no incluye `Dockerfile`, workflow de GitHub Actions ni manifiestos de Kubernetes: esos tres se construyen como parte del trabajo asignado.

## Qué es

Una app Node.js/Express con:

- **Interfaz web** (`public/index.html`, `public/app.js`, `public/styles.css`): una tabla de productos con formulario para agregar y botón para eliminar.
- **Base de datos local** (`db.js`): un archivo JSON en `data/products.json` que persiste los productos entre reinicios del proceso — sin motor de base de datos externo ni dependencias nativas.
- **API REST** consumida por la interfaz.

## Ejecutar en local

```bash
npm install
npm start
# abrir http://localhost:3000
```

## Pruebas

```bash
npm test
```

## Endpoints

| Método y ruta              | Qué hace                                                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `GET /health`              | Estado de salud: `200` si el proceso y el archivo de base de datos son accesibles, `500` si no (o si `SIMULATE_FAILURE=true`). |
| `GET /version`             | Devuelve `version`, `color` y `hostname` — configurables por variables de entorno `APP_VERSION` / `APP_COLOR`.                 |
| `GET /api/products`        | Lista todos los productos.                                                                                                     |
| `GET /api/products/:id`    | Devuelve un producto por id.                                                                                                   |
| `POST /api/products`       | Crea un producto (`name`, `sku`, `stock`, `price`).                                                                            |
| `PATCH /api/products/:id`  | Actualiza campos de un producto.                                                                                               |
| `DELETE /api/products/:id` | Elimina un producto.                                                                                                           |
| `GET /`                    | Sirve la interfaz web.                                                                                                         |

## Variables de entorno

| Variable           | Por defecto            | Para qué                                                                |
| ------------------ | ---------------------- | ----------------------------------------------------------------------- |
| `PORT`             | `3000`                 | Puerto del servidor.                                                    |
| `APP_VERSION`      | `v1`                   | Se muestra en `/version` y en el encabezado de la interfaz.             |
| `APP_COLOR`        | `blue`                 | Color del encabezado — útil para distinguir versiones en un despliegue. |
| `SIMULATE_FAILURE` | `false`                | Si es `true`, `/health` responde siempre `500`.                         |
| `DB_PATH`          | `./data/products.json` | Ruta del archivo de base de datos local.                                |

# **Preparación para el examen de Sistemas Distribuidos**

Por el ejemplo del ciclo anterior, el examen parece evaluar dos cosas:

1. **Análisis:** entender qué sucede al ejecutar comandos Docker, identificar errores y justificar las decisiones.
2. **Práctica:** construir una solución desde cero utilizando únicamente la terminal y el Bloc de notas, sin depender de VS Code.

La clave es que no memorices solamente los comandos. Debes saber qué hace cada uno y por qué lo utilizas.

# **1. Primera parte: análisis de comandos Docker**

Estas serían mis respuestas para las tres preguntas, utilizando un lenguaje sencillo, como si estuvieras respondiendo directamente en el examen.

### **Pregunta 1**

El segundo comando tarda mucho menos porque Docker ya construyo la imagen anteriormente. Como no se modifico ningun archivo, aprovecha lo que ya tenia guardado y no necesita repetir todo el proceso.

### **Pregunta 2**

El contenedor `srv1` funciona porque utiliza el puerto 5000 del equipo. El `srv2` no puede iniciarse correctamente porque intenta utilizar el mismo puerto, que ya esta ocupado por `srv1`.

Despues de ejecutar `docker tag` aparecen dos entradas en `docker images`: `miapp:v1` y `miapp:latest`. Las dos apuntan a la misma imagen, por eso comparten el mismo ID y los mismos archivos. No se crea otra imagen, solamente se le asigna otro nombre.

### **Pregunta 3**

El comando falla porque detener un contenedor no significa eliminarlo. Aunque `srv1` este detenido, todavia existe y sigue utilizando esa imagen.

Primero hay que eliminar los contenedores con `docker rm srv1` y, si `srv2` tambien quedo creado, eliminarlo igualmente. Despues se puede eliminar la etiqueta `miapp:v1`.

La etiqueta `miapp:latest` se mantiene porque es otro nombre que apunta a la misma imagen. Para eliminarla completamente tambien tendria que ejecutar `docker rmi miapp:latest`.

**Algo importante para el examen:** cuando un comando falla, no significa necesariamente que no haya creado nada. Por eso es importante revisar `docker ps -a`.

# **2. Segunda parte: resolución práctica**

Vamos a tomar como referencia la práctica de Spring Boot que compartiste.

Primero, hay una condición importante: el profesor pide una sola imagen Docker que contenga y levante tres servicios:

## **Arquitectura solicitada**

**Navegador**

[http://localhost](http://localhost?utm_source=chatgpt.com)

**Nginx**

Servidor web y entrada por el puerto 80

**Spring Boot**

API REST - puerto 5000

**PostgreSQL**

Base de datos - puerto 5432

**Volumen Docker**

Conserva los datos aunque se reinicie el contenedor

Los tres servicios se ejecutan dentro de un mismo contenedor, según lo exige el enunciado.

Para levantar varios servicios dentro de un único contenedor necesitaremos un administrador de procesos llamado **Supervisor**. Este inicia y vigila PostgreSQL, Spring Boot y Nginx.

Normalmente se recomienda separar cada servicio en su propio contenedor, pero aquí respetaremos lo que pide el profesor.

## **2.1. Antes de comenzar: revisar el proyecto**

Estoy tomando Windows y PowerShell como entorno de trabajo.

El enlace del ZIP de la práctica redirige al inicio de sesión institucional de la UPS. Por eso todavía no puedo comprobar el contenido exacto de `pom.xml`, los campos de `Producto` ni las rutas del CRUD. La guía que sigue utiliza la estructura que proporciona el enunciado.

### **Paso 1. Descargar y extraer el proyecto**

Descarga `app.zip` desde el aula virtual y guárdalo en Descargas.

Abre PowerShell:

```
# Crear carpeta de trabajo
mkdir C:\examen-docker

# Entrar a la carpeta
cd C:\examen-docker

# Extraer el proyecto
Expand-Archive "$HOME\Downloads\app.zip" -DestinationPath . -Force

# Revisar los archivos
Get-ChildItem -Recurse
```

Entrar al proyecto:

```
cd .\app
```

La carpeta actual debe contener `pom.xml` y `src`.

### **Paso 2. Revisar la versión de Java y la configuración**

Antes de escribir el Dockerfile, comprueba qué versión utiliza el proyecto:

```
Get-Content .\pom.xml
```

Busca las siguientes propiedades:

```
Select-String -Path .\pom.xml -Pattern 'java.version|maven.compiler'
```

En los ejemplos siguientes usaré Java 17.

**Importante:** si el proyecto indica Java 21, utiliza Java 21 tanto en la imagen de construcción como en la instalación del entorno final. No mezcles versiones.

Revisa también la conexión con PostgreSQL:

```
Get-Content .\src\main\resources\application.properties
```

Comprueba que exista la dependencia de PostgreSQL:

```
Select-String -Path .\pom.xml -Pattern 'postgresql'
```

Ahora revisa los controladores y el modelo:

```
Get-Content .\src\main\java\com\distribuidos\inventario\controller\ProductoController.java

Get-Content .\src\main\java\com\distribuidos\inventario\controller\HealthController.java

Get-Content .\src\main\java\com\distribuidos\inventario\model\Producto.java
```

Esto te permitirá identificar las rutas reales del CRUD y los campos que necesitas enviar al crear un producto.

## **2.2. Crear los archivos necesarios**

Vamos a crear cuatro archivos:

| Archivo            | Para qué sirve                              |
| ------------------ | ------------------------------------------- |
| `Dockerfile`       | Construye la imagen con los tres servicios. |
| `nginx.conf`       | Configura el servidor web.                  |
| `supervisord.conf` | Inicia y controla los tres servicios.       |
| `.dockerignore`    | Evita copiar archivos innecesarios.         |

### **Paso 3. Crear el Dockerfile**

Ejecuta:

```
notepad Dockerfile
```

Copia el siguiente contenido:

```

# ETAPA 1: CONSTRUIR LA APLICACION
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

# Copiar primero las dependencias
COPY pom.xml .

RUN mvn -B dependency:go-offline

# Copiar el codigo
COPY src ./src

# Compilar Spring Boot
RUN mvn -B clean package -DskipTests

# Preparar el archivo JAR
RUN JAR_FILE=$(find target -maxdepth 1 -type f -name "*.jar" ! -name "*.jar.original" | head -n 1) \
    && test -n "$JAR_FILE" \
    && cp "$JAR_FILE" target/app.jar


# ETAPA 2: IMAGEN FINAL
# PostgreSQL 16 como imagen base
FROM postgres:16.16-bookworm

# Configuracion de PostgreSQL y Spring Boot
ENV POSTGRES_DB=inventario \
    POSTGRES_USER=inventario \
    POSTGRES_PASSWORD=inventario123 \
    SPRING_DATASOURCE_URL=jdbc:postgresql://127.0.0.1:5432/inventario \
    SPRING_DATASOURCE_USERNAME=inventario \
    SPRING_DATASOURCE_PASSWORD=inventario123 \
    SERVER_PORT=5000

# Instalar Java, Nginx, Supervisor y Curl
RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-17-jre-headless \
    nginx \
    supervisor \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/inventario

# Copiar el JAR construido
COPY --from=build /app/target/app.jar ./app.jar

# Copiar las configuraciones
COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# Solo se publica el servidor web
EXPOSE 80

# Iniciar los procesos
CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/supervisord.conf"]

```

Guarda y cierra el Bloc de notas.

**¿Qué estamos haciendo?**

- Primera etapa: Maven compila la aplicación y genera el JAR.
- Segunda etapa: PostgreSQL sirve como base del entorno final. Instalamos Java, Nginx y Supervisor.
- El JAR se copia desde la primera etapa.
- Solo exponemos el puerto 80 porque Nginx será la entrada de la aplicación.

Esto es una construcción por etapas. La imagen final no necesita conservar Maven ni el código fuente utilizado para compilar. Es una de las técnicas que aparecen en la página 22 de tu PDF.&#x20;

Cap03_dockers_v3(1).pdf

[image](https://www.google.com/s2/favicons?domain=https://docs.docker.com&sz=32)

Docker Docs+1

Nota: la contraseña del ejemplo es únicamente para la demostración. No se deben publicar credenciales reales dentro de una imagen pública.

### **Paso 4. Crear la configuración de Nginx**

Ejecuta:

```
notepad nginx.conf
```

Contenido:

```

server {
    listen 80;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

Guarda el archivo.

Nginx recibe las peticiones por el puerto 80 y las envía a Spring Boot, que escucha en el puerto 5000.

### **Paso 5. Crear la configuración de Supervisor**

Ejecuta:

```
notepad supervisord.conf
```

Contenido:

```

[unix_http_server]
file=/tmp/supervisor.sock
chmod=0700

[supervisord]
nodaemon=true
logfile=/dev/null
pidfile=/tmp/supervisord.pid

[rpcinterface:supervisor]
supervisor.rpcinterface_factory=supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock


[program:postgres]
command=/usr/local/bin/docker-entrypoint.sh postgres
user=postgres
priority=10
autostart=true
autorestart=true
startsecs=5
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
stderr_logfile=/dev/fd/2
stderr_logfile_maxbytes=0


[program:api]
command=/bin/bash -c "until pg_isready -h 127.0.0.1 -p 5432 -U inventario; do sleep 1; done; exec java -jar /opt/inventario/app.jar"
priority=20
autostart=true
autorestart=true
startsecs=20
startretries=30
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
stderr_logfile=/dev/fd/2
stderr_logfile_maxbytes=0


[program:nginx]
command=/bin/bash -c "until curl -fsS http://127.0.0.1:5000/health > /dev/null; do sleep 1; done; exec nginx -g 'daemon off;'"
priority=30
autostart=true
autorestart=true
startsecs=3
startretries=30
stdout_logfile=/dev/fd/1
stdout_logfile_maxbytes=0
stderr_logfile=/dev/fd/2
stderr_logfile_maxbytes=0

```

Guarda el archivo.

**Este archivo es uno de los más importantes de la práctica.**

Su función es iniciar los servicios en este orden:

1. PostgreSQL inicia primero.
2. Spring Boot espera hasta que PostgreSQL acepte conexiones.
3. Nginx espera hasta que Spring Boot responda correctamente en `/health`.

Así evitamos que Nginx comience a atender solicitudes cuando la API todavía no está lista.

El tiempo de inicio de Spring Boot puede ser de 15 segundos, pero nuestra configuración comprueba que realmente esté funcionando antes de iniciar Nginx.

### **Paso 6. Crear .dockerignore**

Ejecuta:

```
notepad .dockerignore
```

Contenido:

```

.git
.gitignore
.vscode
.idea
target
*.log
.env

```

Guarda el archivo.

Esto evita copiar archivos innecesarios al construir la imagen.

### **Paso 7. Configurar la conexión de Spring Boot**

Abre:

```
notepad .\src\main\resources\application.properties
```

Asegúrate de que la configuración de la base de datos sea compatible con estas propiedades:

```
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://127.0.0.1:5432/inventario}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:inventario}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:inventario123}
```

Si ya existen esas propiedades, reemplaza sus valores en lugar de duplicarlas.

No modifiques los controladores ni el modelo.

La dirección `127.0.0.1` funciona aquí porque PostgreSQL y Spring Boot están dentro del mismo contenedor.

## **2.3. Construir y ejecutar la imagen**

### **Paso 8. Comprobar que todos los archivos existen**

Ejecuta:

```
Get-ChildItem
```

Deberías ver algo parecido a esto:

```
app/
├── Dockerfile
├── nginx.conf
├── supervisord.conf
├── .dockerignore
├── pom.xml
└── src/
    └── main/
        ├── resources/
        │   └── application.properties
        └── java/
```

### **Paso 9. Comprobar Docker**

```
docker version

docker info
```

Si aparece un error de conexión con Docker, abre Docker Desktop y espera a que esté iniciado.

### **Paso 10. Construir la imagen**

Primero, reemplaza `TU_USUARIO` por tu usuario real de Docker Hub.

```
docker build -t TU_USUARIO/inventario:1.0 .
```

Este comando:

- Lee el Dockerfile.
- Descarga las imágenes base si es necesario.
- Compila Spring Boot.
- Prepara PostgreSQL, Java, Nginx y Supervisor.
- Genera la imagen final.

Cuando termine, revisa las imágenes:

```
docker images
```

Consulta también el historial:

```
docker history TU_USUARIO/inventario:1.0
```

Y comprueba los datos de la imagen:

```
docker image inspect TU_USUARIO/inventario:1.0
```

### **Paso 11. Crear el volumen para PostgreSQL**

Ejecuta:

```
docker volume create inventario_datos
```

Comprueba que se creó:

```
docker volume ls
```

El volumen es importante porque los datos no deben depender de que el contenedor siga existiendo.

La documentación de PostgreSQL recomienda montar el volumen en `/var/lib/postgresql/data` para las versiones 17 y anteriores. Estamos utilizando PostgreSQL 16 precisamente con esa estructura.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://hub.docker.com&sz=32)

Docker Hub+1

### **Paso 12. Ejecutar el contenedor**

```
docker run -d `
  --name inventario `
  --restart unless-stopped `
  -p 8080:80 `
  -v inventario_datos:/var/lib/postgresql/data `
  TU_USUARIO/inventario:1.0
```

Puedes escribirlo también en una sola línea:

```
docker run -d --name inventario --restart unless-stopped -p 8080:80 -v inventario_datos:/var/lib/postgresql/data TU_USUARIO/inventario:1.0
```

Comprueba su estado:

```
docker ps
```

Revisa todos los contenedores:

```
docker ps -a
```

### **Paso 13. Revisar los registros de funcionamiento**

```
docker logs inventario
```

Para ver los registros continuamente:

```
docker logs -f inventario
```

Para salir de esa visualización sin detener el contenedor, presiona:

```
CTRL + C
```

También podemos comprobar cada servicio por separado:

```
docker exec inventario supervisorctl status
```

Deberías encontrar los tres servicios:

```
postgres    RUNNING
api         RUNNING
nginx       RUNNING
```

Comprueba PostgreSQL:

```
docker exec inventario pg_isready -U inventario -d inventario
```

Comprueba Nginx:

```
docker exec inventario nginx -t
```

Y prueba directamente la API desde dentro del contenedor:

```
docker exec inventario curl -i http://127.0.0.1:5000/health
```

### **Paso 14. Probar la aplicación desde el navegador**

La aplicación debería responder a través de Nginx.

Abre:

[Probar el endpoint de salud de la API](http://localhost:8080/health?utm_source=chatgpt.com)

También puedes utilizar PowerShell:

```
curl.exe -i http://localhost:8080/health
```

Lo importante es que la petición llegue a Spring Boot pasando por Nginx.

## **2.4. Probar las operaciones CRUD**

El enunciado pide demostrar que se pueden crear, consultar, actualizar y eliminar productos.

Primero identifica las rutas exactas:

```
Select-String -Path .\src\main\java\com\distribuidos\inventario\controller\ProductoController.java -Pattern '@RequestMapping|@GetMapping|@PostMapping|@PutMapping|@PatchMapping|@DeleteMapping'
```

Esto te muestra qué direcciones utiliza cada operación.

### **Paso 15. Preparar los datos de prueba**

Crea un archivo JSON:

```
notepad producto.json
```

Dentro debes escribir un objeto con los campos que realmente utiliza `Producto.java`.

Por ejemplo, no copies campos inventados: comprueba primero cómo se llaman los atributos del modelo.

### **Paso 16. Crear un producto**

La estructura del comando es:

```
curl.exe -i -X POST "http://localhost:8080/RUTA_REAL" -H "Content-Type: application/json" --data-binary "@producto.json"
```

Reemplaza `RUTA_REAL` con la ruta que encontraste en el controlador.

### **Paso 17. Consultar los productos**

```
curl.exe -i "http://localhost:8080/RUTA_REAL"
```

Debes comprobar que el producto creado aparece en la respuesta.

### **Paso 18. Actualizar un producto**

```
curl.exe -i -X PUT "http://localhost:8080/RUTA_REAL/ID" -H "Content-Type: application/json" --data-binary "@producto.json"
```

Reemplaza `ID` por el identificador real del producto.

### **Paso 19. Eliminar un producto**

```
curl.exe -i -X DELETE "http://localhost:8080/RUTA_REAL/ID"
```

Vuelve a consultar los productos para comprobar que ya no aparece.

Los comandos CRUD son plantillas porque el código fuente de los controladores no está disponible todavía. Las rutas, los métodos HTTP y los nombres de los campos deben coincidir con el proyecto entregado.

## **2.5. Demostrar la persistencia de datos**

Esta parte es muy importante para la calificación.

### **Paso 20. Crear un producto antes de reiniciar**

Utiliza el POST anterior para guardar un producto.

Después consulta los registros:

```
curl.exe -i "http://localhost:8080/RUTA_REAL"
```

### **Paso 21. Detener el contenedor**

```
docker stop inventario
```

Comprueba:

```
docker ps -a
```

El contenedor aparece detenido.

### **Paso 22. Volver a iniciarlo**

```
docker start inventario
```

Espera a que los servicios estén listos:

```
Start-Sleep -Seconds 20
```

Comprueba:

```
docker ps

docker logs inventario
```

### **Paso 23. Verificar los datos**

Ejecuta nuevamente:

```
curl.exe -i "http://localhost:8080/RUTA_REAL"
```

El producto creado anteriormente debe seguir existiendo.

### **Paso 24. Comprobar que también persiste al recrear el contenedor**

Esta prueba es todavía más interesante porque demuestra que los datos no dependen del contenedor.

Primero elimina el contenedor:

```
docker stop inventario

docker rm inventario
```

**No elimines el volumen.**

Vuelve a crearlo utilizando exactamente el mismo volumen:

```
docker run -d --name inventario --restart unless-stopped -p 8080:80 -v inventario_datos:/var/lib/postgresql/data TU_USUARIO/inventario:1.0
```

Espera y comprueba:

```
Start-Sleep -Seconds 20

docker ps

docker logs inventario
```

Finalmente:

```
curl.exe -i "http://localhost:8080/RUTA_REAL"
```

El producto debe continuar apareciendo.

La razón es que el contenedor se eliminó, pero el volumen siguió existiendo y conservó los archivos de PostgreSQL.

## **2.6. Publicar la imagen en Docker Hub**

### **Paso 25. Iniciar sesión**

```
docker login
```

Introduce tus credenciales de Docker Hub.

### **Paso 26. Crear otra etiqueta para la imagen**

```
docker tag TU_USUARIO/inventario:1.0 TU_USUARIO/inventario:latest
```

Comprueba:

```
docker images
```

### **Paso 27. Publicar las imágenes**

```
docker push TU_USUARIO/inventario:1.0
```

Después:

```
docker push TU_USUARIO/inventario:latest
```

Entra a Docker Hub desde el navegador y comprueba que el repositorio esté configurado como público.

### **Paso 28. Probar que se puede descargar desde Docker Hub**

Para simular una instalación sin la imagen guardada localmente:

```
# Detener el contenedor
docker stop inventario

# Eliminar el contenedor
docker rm inventario

# Eliminar las etiquetas locales
docker rmi TU_USUARIO/inventario:1.0 TU_USUARIO/inventario:latest

# Descargar la imagen publicada
docker pull TU_USUARIO/inventario:1.0
```

Ahora ejecuta la imagen descargada:

```
docker run -d --name inventario --restart unless-stopped -p 8080:80 -v inventario_datos:/var/lib/postgresql/data TU_USUARIO/inventario:1.0
```

Comprueba:

```
docker ps

docker logs inventario

curl.exe -i http://localhost:8080/health
```

Y vuelve a consultar el CRUD para verificar los datos.

## **2.7. Comandos adicionales que debes conocer**

Estos son comandos que podrían ayudarte si el profesor cambia alguna parte de la práctica.

| Comando                                  | Para qué sirve                           |
| ---------------------------------------- | ---------------------------------------- |
| `docker images`                          | Mostrar imágenes disponibles.            |
| `docker ps`                              | Mostrar contenedores ejecutándose.       |
| `docker ps -a`                           | Mostrar todos los contenedores.          |
| `docker logs inventario`                 | Revisar errores y registros.             |
| `docker logs -f inventario`              | Seguir los registros en tiempo real.     |
| `docker exec -it inventario bash`        | Entrar al contenedor.                    |
| `docker stop inventario`                 | Detenerlo.                               |
| `docker start inventario`                | Iniciarlo nuevamente.                    |
| `docker restart inventario`              | Reiniciarlo.                             |
| `docker rm inventario`                   | Eliminar el contenedor.                  |
| `docker rmi imagen`                      | Eliminar una imagen o etiqueta.          |
| `docker volume ls`                       | Listar volúmenes.                        |
| `docker volume inspect inventario_datos` | Revisar información del volumen.         |
| `docker inspect inventario`              | Consultar información del contenedor.    |
| `docker stats`                           | Revisar el consumo de recursos.          |
| `docker image history imagen`            | Revisar cómo se construyó una imagen.    |
| `docker system df`                       | Revisar el espacio utilizado por Docker. |

Para entrar a la terminal del contenedor:

```
docker exec -it inventario bash
```

Una vez dentro:

```
# Revisar procesos
ps aux

# Revisar PostgreSQL
pg_isready -U inventario -d inventario

# Revisar Nginx
nginx -t

# Revisar servicios
supervisorctl status

# Entrar a PostgreSQL
psql -U inventario -d inventario

# Salir de PostgreSQL
\q

# Salir del contenedor
exit
```

# **3. Respuestas de análisis de la práctica**

Estas son las tres preguntas que debes poder contestar durante el examen.

### **Pregunta 1. Orden de los archivos en el Dockerfile**

**Respuesta para el examen:**

Primero se copia el `pom.xml` porque ahi estan las dependencias del proyecto. Despues se descargan esas dependencias y finalmente se copia el codigo fuente.

Esto permite que Docker aproveche lo que ya descargo cuando solamente cambia el codigo. Si copiamos todo primero, cualquier cambio en el codigo puede hacer que se tenga que repetir la descarga de dependencias, haciendo mas lento el proceso.

**Lo que debes comprender:** Docker guarda los resultados de cada paso. Si cambia un paso, los siguientes pueden tener que ejecutarse otra vez.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.docker.com&sz=32)

Docker Learn+1

### **Pregunta 2. Información para publicar en Docker Hub**

**Respuesta para el examen:**

Publicaria una descripcion de la aplicacion, la version de la imagen, los puertos que utiliza, los comandos para descargarla y ejecutarla, las variables de configuracion necesarias y las rutas disponibles de la API. Tambien explicaria como utilizar el volumen para conservar los datos de PostgreSQL.

**Lo que debes comprender:** otra persona debe poder descargar y utilizar tu imagen sin tener que revisar tu codigo fuente.

### **Pregunta 3. Diferencia de tiempo entre Nginx y Spring Boot**

**Respuesta para el examen:**

El problema es que Nginx puede empezar a recibir solicitudes cuando Spring Boot todavia no esta funcionando. En ese momento las peticiones pueden fallar y mostrar un error 502.

Para solucionarlo, haria que Nginx espere hasta comprobar que Spring Boot esta respondiendo correctamente mediante el endpoint `/health`. Asi se evita enviar solicitudes a una aplicacion que todavia no esta lista.

**Lo que debes comprender:** no basta con que el proceso haya comenzado, tambien debe estar listo para recibir solicitudes.

# **4. Justificaciones técnicas que debes preparar**

El profesor puede cambiar la pregunta y pedirte que justifiques por qué elegiste cada cosa. Estas son respuestas que puedes estudiar y adaptar.

| Decisión                | Cómo justificarla                                                                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Imagen base PostgreSQL  | Utilice la imagen oficial porque ya incluye PostgreSQL y su proceso de inicializacion, evitando instalar y configurar la base de datos manualmente.                                      |
| Construcción por etapas | Utilice dos etapas para compilar la aplicacion con Maven y despues copiar solamente el JAR a la imagen final. Asi evito incluir herramientas de compilacion que no necesito al ejecutar. |
| Supervisor              | Lo utilice porque necesito ejecutar y controlar PostgreSQL, Spring Boot y Nginx dentro de un mismo contenedor.                                                                           |
| Nginx                   | Lo utilice para recibir las solicitudes y enviarlas a Spring Boot. Asi solamente necesito publicar el puerto de Nginx.                                                                   |
| PostgreSQL              | Lo elegi para almacenar los productos y conservar la informacion de la aplicacion.                                                                                                       |
| Volumen                 | Lo utilice para guardar los datos fuera del ciclo de vida del contenedor. Asi puedo eliminar y crear otro contenedor sin perder la informacion.                                          |
| Variables de entorno    | Permiten configurar la conexion a la base de datos sin tener que modificar el codigo de la aplicacion.                                                                                   |
| Orden de inicio         | PostgreSQL debe estar preparado antes de que Spring Boot se conecte, y Nginx debe esperar hasta que la API responda.                                                                     |

Una aclaración importante: estamos utilizando una contraseña de demostración definida en la imagen para cumplir con el ejemplo de ejecución sencilla. En un entorno real no se deben publicar contraseñas dentro de una imagen pública. Se deben proporcionar mediante variables de entorno o mecanismos seguros. La propia documentación de PostgreSQL contempla estas opciones.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://hub.docker.com&sz=32)

Docker Hub+1

# **5. Evidencias que debes guardar durante el examen**

El enunciado exige capturas con fecha y hora del sistema.

Antes de cada captura ejecuta:

```
Get-Date -Format "yyyy-MM-dd HH:mm:ss"
```

Te recomiendo guardar estas evidencias en este orden:

| Captura | Qué debe demostrar                                  |
| ------- | --------------------------------------------------- |
| 1       | Archivos del proyecto y Dockerfile.                 |
| 2       | Construcción exitosa con `docker build`.            |
| 3       | Imagen disponible mediante `docker images`.         |
| 4       | Imagen publicada en Docker Hub.                     |
| 5       | Descarga mediante `docker pull`.                    |
| 6       | Contenedor funcionando mediante `docker ps`.        |
| 7       | Respuesta correcta de `/health`.                    |
| 8       | Creación y consulta de productos.                   |
| 9       | Actualización y eliminación de productos.           |
| 10      | Detención y reinicio del contenedor.                |
| 11      | Datos conservados después de recrear el contenedor. |

También puedes guardar un registro de los comandos ejecutados:

```
Start-Transcript -Path .\evidencia-terminal.txt
```

Al finalizar:

```
Stop-Transcript
```

# **6. Lo que debes dominar para cuando el profesor cambie la práctica**

No memorices únicamente esta solución. Aprende a reconocer qué debes cambiar según el enunciado.

**Conceptos fundamentales del examen**

**Dockerfile**

Prioridad alta

`FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `CMD` y `ENTRYPOINT`.

**Comandos Docker**

Prioridad alta

`build`, `run`, `ps`, `images`, `stop`, `start`, `rm`, `rmi`, `logs`, `exec`, `tag`, `push` y `pull`.

**Persistencia**

Prioridad alta

Volúmenes, diferencia entre detener y eliminar contenedores y conservación de datos.

**Construcción**

Prioridad alta

Caché, capas, orden de instrucciones y construcción por etapas.

**Comunicación y procesos**

Prioridad media

Nginx, puertos, Supervisor, variables de entorno y comprobación de disponibilidad.

Estas prioridades coinciden con los contenidos del material que compartiste:

- Página 15: instrucciones del Dockerfile.
- Páginas 16 y 17: construcción y publicación de imágenes.
- Página 20: aprovechamiento de la caché.
- Página 22: construcción por etapas.
- Página 23: PostgreSQL y volúmenes.
- Página 24: Docker Compose y dependencias.&#x20;

  Cap03_dockers_v3(1).pdf

  Cap03_dockers_v3(1).pdf

  Cap03_dockers_v3(1).pdf

  Cap03_dockers_v3(1).pdf

# **7. Cómo te recomiendo estudiar para este examen**

No empezaría memorizando todo el Dockerfile. Primero comprendería qué problema resuelve cada instrucción y después practicaría la construcción.

El orden de preparación sería:

1. **Análisis de comandos:** te presento secuencias de comandos y tú explicas qué sucede, qué falla y por qué.
2. **Construcción desde cero:** realizamos la práctica desde PowerShell y Bloc de notas, sin utilizar un IDE.
3. **Cambios inesperados:** modificamos puertos, versiones de Java, nombres de imágenes, servicios y bases de datos.
4. **Justificación:** practicas explicar por qué elegiste cada configuración como si estuvieras frente al profesor.

**Hay algo pendiente para dejar esta práctica completamente ajustada:** necesito el archivo `app.zip` descargado del aula virtual. Con el código real podremos sustituir las plantillas del CRUD, verificar la versión de Java y comprobar que el Dockerfile funcione con esa aplicación, sin inventar campos ni rutas.

Mi recomendación es comenzar practicando la construcción desde cero y luego realizar simulacros donde cambien las condiciones del enunciado.
