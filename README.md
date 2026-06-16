# Actividad AE-1 - PostgreSQL con Node.js

## Objetivo
Desarrollar una aplicación Node.js que se conecte a una base de datos PostgreSQL.

## Dependencias utilizadas
- express
- pg
- dotenv
- nodemon

## Base de datos
Se creó la base de datos `actividad_node` con una tabla llamada `productos`.

### Estructura de la tabla
- id
- nombre
- precio

### Registros ingresados
Se insertaron 5 productos en la tabla.

## Archivos principales
- `db.js`: conexión Pool a PostgreSQL.
- `index.js`: servidor Express, middlewares y endpoint.
- `.env`: variables de entorno para conexión.

## Cómo ejecutar
1. Instalar dependencias:
   npm install

2. Configurar archivo `.env`.

3. Ejecutar el servidor:
   npm run dev

4. Abrir en navegador:
   http://localhost:3000/datos

## Endpoint
### GET /datos
Obtiene todos los registros de la tabla `productos`.

## Respuestas

### a) ¿Por qué es mejor utilizar un pool de conexión, en vez de una simple?
Porque reutiliza conexiones ya abiertas, mejora el rendimiento y permite manejar varias solicitudes al mismo tiempo sin abrir una nueva conexión en cada consulta.

### b) Genera un error en la conexión de la base de datos y explica qué tipo de error es.
Se puede generar un error cambiando la contraseña en el archivo `.env`. Al ejecutar el proyecto, la conexión a PostgreSQL falla porque las credenciales no coinciden. Este corresponde a un error de autenticación o conexión.