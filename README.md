# 🎬 Ejercicio 11: API para gestión de películas

**Aprendiz:** Frank Smith Hurtado Hurtado  
**Tecnologías:** Python · FastAPI · SQLAlchemy · Pydantic · PostgreSQL (Neon) · Render

## 🌐 Enlace en producción (Swagger UI)
👉 **[Probar la API en vivo aquí](https://onrender.com)**

*(Nota: Al estar alojada en el plan gratuito de Render, si la API lleva más de 15 minutos sin actividad, la primera petición puede tardar unos 40–50 segundos mientras el servidor se reactiva).*

---

## 🏗️ Arquitectura por capas implementada

El proyecto implementa una **arquitectura modular en capas** que separa las responsabilidades de presentación, control de rutas, validación de datos, persistencia ORM y base de datos en la nube:

```text
+-------------------------------------------------------------------+

|                      1. CAPA DE PRESENTACIÓN                      |
|         Cliente HTTP / Swagger UI (/docs) / Frontend App          |
+---------------------------------+---------------------------------+
                                  | Peticiones y Respuestas JSON (HTTP)
                                  v
+-------------------------------------------------------------------+

|                   2. CAPA DE RUTAS / CONTROLADOR                  |
|                    FastAPI Endpoints (main.py)                    |
+---------------------------------+---------------------------------+
                                  | Validación de entrada/salida
                                  v
+-------------------------------------------------------------------+

|                  3. CAPA DE VALIDACIÓN Y ESQUEMAS                 |
|                  Modelos Pydantic (schemas.py)                    |
+---------------------------------+---------------------------------+
                                  | Consultas y transacciones ORM
                                  v
+-------------------------------------------------------------------+

|                 4. CAPA DE PERSISTENCIA / ORM                     |
|         SQLAlchemy Models & Session (models.py, database.py)      |
+---------------------------------+---------------------------------+
                                  | Conexión SQL cifrada (SSL)
                                  v
+-------------------------------------------------------------------+

|                     5. CAPA DE BASE DE DATOS                      |
|                PostgreSQL Serverless en Neon Cloud                |
+-------------------------------------------------------------------+
```

### Responsabilidad de cada capa y módulo
* **1. Capa de Presentación (`Swagger UI / Clientes HTTP`):** Permite interactuar con la API mediante peticiones HTTP y visualizar las respuestas en formato JSON desde `/docs`.
* **2. Capa de Rutas / Controlador (`main.py`):** Gestiona los *endpoints* (`POST`, `GET`, `PUT`, `DELETE`), procesa parámetros de ruta (`movie_id`) y de consulta (`genero`), y retorna los códigos de estado HTTP (`200`, `201`, `404`).
* **3. Capa de Validación y Esquemas (`schemas.py`):** Define los esquemas `MovieCreate` y `MovieResponse` con **Pydantic** para validar tipos de datos, longitudes y reglas de negocio antes de procesar la información.
* **4. Capa de Persistencia / ORM (`models.py` y `database.py`):** Mapea la clase `Movie` a la tabla `movies` mediante **SQLAlchemy** y administra de forma segura el ciclo de vida de las sesiones hacia PostgreSQL (`get_db()`).
* **5. Capa de Base de Datos (`Neon PostgreSQL`):** Almacena de forma permanente los registros en la nube con conexión cifrada (`sslmode=require`).

### Estructura del proyecto
```text
API_peliculas_3504434/
├── main.py             # Rutas y lógica de control de la API
├── database.py         # Configuración de conexión y sesiones con Neon
├── models.py           # Modelo ORM de la tabla 'movies'
├── schemas.py          # Esquemas de validación Pydantic
├── requirements.txt    # Dependencias del proyecto
└── .gitignore          # Exclusión de archivos sensibles (.env, venv/)

```


```mermaid
erDiagram
    MOVIES {
        INTEGER id PK "NOT NULL, INDEX, Auto-incrementable"
        VARCHAR(150) titulo "NOT NULL - Título de la película"
        VARCHAR(100) director "NOT NULL - Nombre del director"
        VARCHAR(50) genero "NOT NULL - Género cinematográfico"
        INTEGER duracion "NOT NULL - Duración en minutos"
        INTEGER anio_estreno "NOT NULL - Año de lanzamiento"
        VARCHAR(20) clasificacion "NOT NULL - Clasificación por edad"
    }
```
+-------------------------------------------------------------------+

|                          TABLA: movies                            |
+------+---------------+--------------+-----------------------------+

| Key  | Campo         | Tipo de Dato | Restricciones               |
+------+---------------+--------------+-----------------------------+

| PK   | id            | INTEGER      | NOT NULL, INDEX, AUTOINCREMENT |
|      | titulo        | VARCHAR(150) | NOT NULL                    |
|      | director      | VARCHAR(100) | NOT NULL                    |
|      | genero        | VARCHAR(50)  | NOT NULL                    |
|      | duracion      | INTEGER      | NOT NULL                    |
|      | anio_estreno  | INTEGER      | NOT NULL                    |
|      | clasificacion | VARCHAR(20)  | NOT NULL                    |
+------+---------------+--------------+-----------------------------+


---

## 📌 Endpoints implementados

| Método | Endpoint | Actividad |
| :--- | :--- | :--- |
| `POST` | `/movies` | 1. Registrar una película |
| `GET` | `/movies` | 2. Consultar todas las películas |
| `GET` | `/movies/{movie_id}` | 3. Consultar una película por ID |
| `PUT` | `/movies/{movie_id}` | 4. Actualizar la información de una película |
| `GET` | `/movies?genero=...` | 5. Filtrar películas según su género |
| `DELETE` | `/movies/{movie_id}` | 6. Eliminar una película |
