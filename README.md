# 🧠 TaskFlow - Backend + Frontend (API REST con Express)

## 📌 Descripción del proyecto

TaskFlow es una aplicación de gestión de tareas desarrollada en JavaScript que ha evolucionado desde una aplicación frontend con almacenamiento local (LocalStorage) hasta una arquitectura completa cliente-servidor utilizando Node.js y Express.

En esta fase, el proyecto implementa una **API RESTful**, separa responsabilidades mediante **arquitectura por capas** y conecta el frontend con el backend eliminando completamente LocalStorage.

---

## 🏗️ Arquitectura del proyecto

El proyecto está dividido en dos partes principales:

```text
taskflow/
├── server/          # Backend con Express
│   ├── src/
│   │   ├── config/       # Variables de entorno
│   │   ├── controllers/  # Controladores HTTP
│   │   ├── routes/       # Definición de rutas
│   │   ├── services/     # Lógica de negocio
│   │   └── index.js      # Punto de entrada
│   ├── .env
│   └── package.json
│
├── app.js           # Frontend (cliente)
├── index.html
├── styles.css
└── docs/
    └── backend-api.md
```

---

## ⚙️ Tecnologías utilizadas

* Node.js
* Express.js
* CORS
* dotenv
* JavaScript (ES6+)
* TailwindCSS (frontend)
* Fetch API

---

## 🚀 Backend - API RESTful

### 🔗 Base URL

```text
http://localhost:3000/api/v1/tasks
```

---

### 📥 Endpoints disponibles

#### 🔹 Obtener todas las tareas

```http
GET /api/v1/tasks
```

#### 🔹 Crear una tarea

```http
POST /api/v1/tasks
```

Body ejemplo:

```json
{
  "text": "Estudiar backend",
  "priority": "high"
}
```

Respuesta:

```json
201 Created
```

---

#### 🔹 Eliminar una tarea

```http
DELETE /api/v1/tasks/:id
```

Respuesta:

```http
204 No Content
```

---

## 🧠 Arquitectura por capas

El backend está estructurado en tres capas:

### 1. 🟦 Routes

* Definen endpoints HTTP
* No contienen lógica

```js
router.get("/", getTasks);
```

---

### 2. 🟨 Controllers

* Reciben datos de `req`
* Validan inputs
* Devuelven respuesta HTTP

```js
if (!text) {
  return res.status(400).json({ error: "Texto requerido" });
}
```

---

### 3. 🟥 Services

* Contienen lógica de negocio
* Manejan datos (simulación con array)

```js
let tasks = [];
```

---

## 🔒 Validación de datos

Se implementa validación defensiva en los controladores:

* Verificación de tipos
* Validación de campos obligatorios
* Prevención de datos inválidos

Ejemplo:

```js
if (!text || typeof text !== "string") {
  return res.status(400).json({ error: "Texto inválido" });
}
```

---

## ⚠️ Manejo de errores

Middleware global:

```js
app.use((err, req, res, next) => {
  if (err.message === "NOT_FOUND") {
    return res.status(404).json({ error: "Recurso no encontrado" });
  }

  console.error(err);
  res.status(500).json({ error: "Error interno del servidor" });
});
```

---

## 🌍 Variables de entorno

Archivo `.env`:

```env
PORT=3000
```

Carga mediante:

```js
require("dotenv").config();
```

Validación:

```js
if (!process.env.PORT) {
  throw new Error("El puerto no está definido");
}
```

---

## 🔗 Conexión frontend-backend

Se ha eliminado completamente LocalStorage.

El frontend ahora usa `fetch`:

```js
await fetch("http://localhost:3000/api/v1/tasks");
```

---

## 🔄 Estados de la UI

Se gestionan tres estados:

* ⏳ Cargando
* ✅ Éxito
* ❌ Error

---

## 🧪 Pruebas de API

Se han realizado pruebas con:

* Postman / Thunder Client

Casos testeados:

* POST sin datos → 400
* DELETE inexistente → 404
* Peticiones correctas → 200 / 201 / 204

---

## 📚 Documentación adicional

Archivo:

```text
docs/backend-api.md
```

Incluye información sobre:

* Axios
* Postman
* Sentry
* Swagger

---

## ☁️ Despliegue

El proyecto está preparado para despliegue en:

* Vercel (frontend)
* Vercel / Render (backend)

---

## 🧠 Conclusiones

Este proyecto demuestra:

* Separación de responsabilidades
* Diseño de APIs RESTful
* Validación de datos en backend
* Manejo de errores robusto
* Comunicación cliente-servidor

El paso de LocalStorage a una API real representa un cambio fundamental hacia aplicaciones escalables y profesionales.

---

## 👨‍💻 Autor

Proyecto desarrollado como práctica de backend con Node.js y Express.
