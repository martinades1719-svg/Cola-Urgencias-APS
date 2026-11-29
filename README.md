# Cola Urgencias APS

Sistema web seguro para la gestión de pacientes, triage y colas clínicas priorizadas en servicios de urgencia de Atención Primaria de Salud (APS).

Descripción

Cola Urgencias APS es una plataforma web desarrollada para optimizar la gestión de pacientes en centros SAPU y SAR, permitiendo administrar el flujo de atención desde la llegada del paciente hasta el cierre del episodio clínico.

La solución incorpora mecanismos de programación segura, control de acceso basado en roles, auditoría de acciones críticas y una cola de atención dinámica basada en prioridades clínicas.

# Características Principales

# Portal Público
-Registro de llegada de pacientes.
-Generación automática de ticket único.
-Consulta pública de estado de atención.
-Visualización de posición aproximada en la cola.
-Estimación de tiempo de espera.
-Información de box asignado cuando el paciente es llamado.

#Gestión Clínica
-Registro de triage inicial.
-Asignación de prioridad clínica (C1-C5).
-Reevaluación de pacientes.
-Reordenamiento automático de la cola.
-Llamado de pacientes.
-Inicio de atención.
-Finalización del episodio.
-Registro de retiros voluntarios o abandonos.

# Administración
-Gestión de usuarios.
-Gestión de roles.
-Auditoría detallada.
-Dashboard operativo.
-Alertas por espera prolongada.


# Arquitectura
Frontend (React + TypeScript)
           │
           ▼
Backend (FastAPI)
           │
           ▼
PostgreSQL (Neon)

# Componentes

# Frontend
-React 19
-TypeScript
-TanStack Router
-TanStack Query
-React Hook Form
-Zod
-Recharts

# Backend
-Python 3.14
-FastAPI
-SQLAlchemy
-Alembic
-PyJWT

# Base de Datos
-PostgreSQL 18
-Neon Database


# Seguridad
-JWT Authentication
-Argon2id Password Hashing
-RBAC (Role-Based Access Control)
-Auditoría Persistente
-Cabeceras HTTP de Seguridad
-Protección frente a OWASP Top 10

# Roles del Sistema
Rol	             Descripción
RECEPTION	       Registro de pacientes y gestión administrativa
TRIAGE	         Triage inicial y reevaluaciones
CLINICAL_MANAGER Supervisión clínica y auditoría
ADMIN	           Administración de usuarios y sistema


# Instalación Local

# Clonar repositorio
git clone https://github.com/martinades1719-svg/screenshot-exactly.git
cd screenshot-exactly

# Frontend
npm install
npm run dev
Disponible en: http://localhost:8080

# Backend

cd backend
 
python -m venv .venv
.\.venv\Scripts\activate
 
pip install -r requirements.txt
 
python -m uvicorn main:app --reload

Disponible en: http://localhost:8000
Swagger: http://localhost:8000/docs
