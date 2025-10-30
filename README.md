# Informe Técnico: Aprendizaje de Docker  
**Autor:** Fabian David Torres Fandiño  
---

## 1. Resumen de los conceptos aprendidos

### Video 1  
🔗 [https://www.youtube.com/watch?v=4Dko5W96WHg](https://www.youtube.com/watch?v=4Dko5W96WHg)

En este primer video comprendí los fundamentos de Docker y el motivo por el cual los contenedores se convirtieron en una alternativa moderna frente a las máquinas virtuales.  
Se explica que mientras las máquinas virtuales necesitan un sistema operativo completo para ejecutarse, los contenedores comparten el mismo kernel del sistema anfitrión, lo que los hace mucho más ligeros, rápidos y eficientes.  

También aprendí la arquitectura básica de Docker:  
- **Imágenes:** plantillas inmutables que contienen el software y sus dependencias.  
- **Contenedores:** instancias en ejecución de esas imágenes.  
- **Docker Daemon:** servicio que se ejecuta en segundo plano y gestiona los contenedores.  
- **Cliente Docker (CLI):** interfaz de línea de comandos que permite comunicarnos con el daemon.  

El video explica paso a paso cómo crear una imagen personalizada mediante un **Dockerfile**, donde se utilizan instrucciones como `FROM`, `RUN`, `COPY` y `CMD`. Además, muestra cómo iniciar un contenedor usando `docker run`, cómo exponer puertos y cómo manejar volúmenes para almacenar datos fuera del contenedor.  
Finalmente, introduce **Docker Compose**, una herramienta que permite levantar varios contenedores de forma coordinada mediante un único archivo `docker-compose.yml`.

---

### Video 2  
🔗 [https://www.youtube.com/watch?v=CV_Uf3Dq-EU](https://www.youtube.com/watch?v=CV_Uf3Dq-EU)

El segundo video profundiza mucho más en el uso práctico de Docker.  
Me pareció interesante cómo aborda el trabajo con **redes internas entre contenedores**, el uso de **volúmenes persistentes** para mantener la información aunque el contenedor se elimine, y los **multi-stage builds**, que ayudan a optimizar el tamaño final de las imágenes.  

Otro punto clave fue aprender a **publicar imágenes en Docker Hub**, algo muy útil cuando se desea compartir un proyecto o automatizar su despliegue en otro entorno.  
El video también explica buenas prácticas, como evitar ejecutar procesos como usuario root, reducir la cantidad de capas en la imagen y mantener las dependencias al mínimo necesario.  

Además, muestra cómo Docker puede integrarse con sistemas de **integración continua (CI/CD)** para ejecutar pruebas o desplegar aplicaciones automáticamente.  
Me gustó que presentara casos reales de uso, como la implementación de microservicios, la migración de aplicaciones monolíticas, y la creación de entornos de desarrollo portables para equipos de trabajo distribuidos.

---

## 2. Reflexiones personales sobre los puntos clave

### Ventajas
Después de ver ambos videos, me quedó claro que Docker tiene enormes ventajas.  
Lo que más destaco es su **portabilidad**, ya que una imagen creada en mi computador puede ejecutarse exactamente igual en otro sistema operativo o servidor. Esto elimina los típicos problemas de compatibilidad entre entornos de desarrollo y producción.  

También me pareció muy útil la **consistencia que ofrece Docker**, permitiendo que todos los desarrolladores trabajen con la misma configuración.  
Además, la posibilidad de **levantar varios servicios al mismo tiempo con Docker Compose** ahorra muchísimo tiempo en comparación con instalar dependencias una por una.

### Desafíos
Por otro lado, entiendo que Docker tiene su **curva de aprendizaje**.  
Hay que comprender bien conceptos como redes, volúmenes, capas de imágenes y el manejo de persistencia.  
Otro reto importante es la **seguridad**, ya que si no se siguen buenas prácticas, las imágenes pueden contener vulnerabilidades o procesos mal configurados.  
Finalmente, en entornos grandes con muchos contenedores, es necesario usar orquestadores como **Kubernetes**, lo que agrega una capa adicional de complejidad.

### Uso práctico
Personalmente, considero que Docker es una herramienta excelente tanto para **aprender como para trabajar en proyectos reales**.  
Permite crear un entorno de desarrollo limpio, reproducible y sin conflictos.  
Es ideal para probar aplicaciones, levantar entornos de pruebas en segundos o desplegar microservicios en la nube.  
También facilita compartir proyectos con otros compañeros, ya que todos pueden ejecutarlos de la misma forma simplemente usando `docker-compose up`.

---

## 3. Ejemplo práctico / Mini proyecto

### Descripción general
Como parte de mi aprendizaje, decidí construir un pequeño proyecto con Docker.  
Mi objetivo fue crear una **aplicación web simple con Node.js y una base de datos PostgreSQL**, usando contenedores separados para cada servicio.  
Este ejemplo me permitió aplicar los conceptos vistos en los videos y comprender mejor la comunicación entre contenedores.

---

### Arquitectura del proyecto

- **Contenedor A:** Backend en Node.js que expone una pequeña API REST.  
- **Contenedor B:** Base de datos PostgreSQL para almacenar información.  

La comunicación entre ambos se gestiona mediante Docker Compose, que crea automáticamente una red interna para que los servicios se reconozcan por nombre.

---

### Dockerfile del backend

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
