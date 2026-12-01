# 🏥 Cola Urgencias APS

Sistema web para la gestión de atención de pacientes en servicios de urgencia de Atención Primaria de Salud (APS), desarrollado con enfoque en seguridad informática y buenas prácticas de desarrollo seguro.

---

## 📋 Descripción

Cola Urgencias APS permite gestionar el flujo de pacientes desde su llegada al centro asistencial hasta el cierre de la atención clínica.

El sistema incorpora:

- Registro de llegada de pacientes.
- Clasificación mediante triage.
- Gestión de cola clínica.
- Llamado a atención.
- Administración de usuarios.
- Auditoría de acciones.
- Consulta pública de estado de atención.

---

## 🎯 Objetivo

Mejorar la organización y trazabilidad de la atención de urgencias APS mediante una plataforma web segura que permita administrar pacientes, funcionarios y procesos clínicos.

---

## 🏗 Arquitectura

```text
Usuario
   │
   ▼
Frontend React + TypeScript
   │
   ▼
API FastAPI
   │
   ▼
PostgreSQL
```

---

## 🛠 Tecnologías Utilizadas

### Frontend

- React
- TypeScript
- Vite
- React Query
- React Hook Form
- TanStack Router
- Zod

### Backend

- Python
- FastAPI
- SQLAlchemy
- Pydantic
- JWT Authentication

### Base de Datos

- PostgreSQL

### Herramientas de Seguridad

- OWASP Threat Dragon
- OWASP ZAP
- Argon2id
- CORS
- CSP
- Security Headers

---

## 🔐 Controles de Seguridad Implementados

### Autenticación

- JWT Bearer Token.
- Control de sesiones.
- Expiración de tokens.

### Protección de Contraseñas

- Hash seguro mediante Argon2id.
- No almacenamiento de contraseñas en texto plano.

### Control de Acceso

- RBAC (Role Based Access Control).
- Restricción por roles:
  - Recepción
  - Triage
  - Jefatura Clínica
  - Administración

### Seguridad Web

- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy
- Cache-Control

### Protección de API

- Validación de entrada.
- CORS restringido.
- Consultas parametrizadas mediante SQLAlchemy.

---

## 🗄 Modelo de Datos

Entidades principales:

- Users
- Roles
- Episodes
- Assessments
- Queue
- Alerts
- Audit Logs

---

## ⚠ Análisis de Amenazas

Se realizó modelado de amenazas mediante **OWASP Threat Dragon** utilizando metodología STRIDE:

- Spoofing
- Tampering
- Repudiation
- Information Disclosure
- Denial of Service
- Elevation of Privilege

---

## 💻 Instalación y ejecución en Visual Studio Code

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
```

### 2. Abrir el proyecto en VS Code

```bash
cd TU-REPOSITORIO
code .
```

O bien:

1. Abrir Visual Studio Code.
2. Seleccionar **File > Open Folder**.
3. Elegir la carpeta del proyecto.

---

### 3. Configurar el Frontend

Ingresar al directorio del frontend:

```bash
cd frontend
```

Instalar dependencias:

```bash
npm install
```

Ejecutar en modo desarrollo:

```bash
npm run dev
```

La aplicación quedará disponible en:

```text
http://localhost:8080
```

---

### 4. Configurar el Backend

Abrir una nueva terminal y entrar al directorio backend:

```bash
cd backend
```

Crear entorno virtual:

```bash
python -m venv .venv
```

Activar entorno virtual:

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux / macOS

```bash
source .venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

---

### 5. Configurar variables de entorno

Crear un archivo `.env` en la carpeta backend con la configuración de PostgreSQL:

```env
DATABASE_URL=postgresql://usuario:contraseña@localhost:5432/cola_urgencias
JWT_SECRET_KEY=TuClaveSecreta
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

---

### 6. Ejecutar el Backend

```bash
uvicorn main:app --reload
```

La API estará disponible en:

```text
http://localhost:8000
```

Documentación automática:

```text
http://localhost:8000/docs
```

---

### 7. Ejecutar pruebas

#### Frontend (Vitest)

```bash
npm run test
```

Cobertura:

```bash
npm run coverage
```

#### Backend (Pytest)

```bash
pytest
```

Cobertura:

```bash
coverage run -m pytest
coverage report
```

---

### 8. Construir versión de producción

Frontend:

```bash
npm run build
```

Backend:

```bash
uvicorn main:app
```

---

### 9. Despliegue

- Frontend desplegado en Vercel.
- Backend desarrollado con FastAPI.
- Base de datos PostgreSQL.
- Seguridad validada mediante OWASP ZAP y Threat Dragon.

### Frontend

Vercel

### Backend

FastAPI

### Base de Datos

PostgreSQL

---

## 📂 Estructura del Proyecto

```text
frontend/
├── src/
├── components/
├── features/
├── routes/
└── api/

backend/
├── api/
├── middleware/
├── models/
├── schemas/
└── database/
```

---

## 👨‍💻 Autor

Martin Cristobal Morales Garcia

Ingeniería en Ciberseguridad

AIEP

---

## 📜 Licencia

Proyecto desarrollado con fines académicos.
