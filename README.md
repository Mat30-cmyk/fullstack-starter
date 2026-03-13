# fullstack-starter
Repositorio salvavidas para iniciar rápidamente proyectos Full Stack.
Este repositorio contiene estructuras, ejemplos y configuraciones básicas que pueden reutilizarse en futuros proyectos para ahorrar tiempo de configuración.

La idea es usarlo como plantilla base o biblioteca personal de código cuando se comience un nuevo desarrollo.

### Objetivo del Repositorio

Este repositorio sirve para:

- Tener una estructura base de proyectos Full Stack
- Guardar configuraciones reutilizables
- Mantener ejemplos de frontend, backend y base de datos
- Evitar crear todo desde cero en cada proyecto
- Servir como referencia rápida para nuevas implementaciones

## Guia de Jerarquia de Ramas

main
│
├── develop
│   │
│   ├── feature/frontend-
│   │
│   ├── feature/frontend-
│   │
│   ├── feature/backend-
│   │
│   ├── feature/backend-
│   │
│   ├── feature/backend-
│   │
│   ├── feature/db/conexion/
│   │
│   └── bugfix
│
├── hotfix

## Descripción de las Ramas
### main

Contiene la versión estable del proyecto.
Solo recibe cambios cuando el código ha sido probado y está listo para producción.

### develop

Rama principal de desarrollo.
Aquí se integran todas las funcionalidades antes de pasar a main.

### feature/*

Ramas usadas para desarrollar nuevas funcionalidades.

#### Ejemplos:

feature/frontend-login
feature/frontend-dashboard
feature/backend-auth
feature/backend-users
feature/backend-products

Estas ramas siempre se crean desde develop.

### feature/db/*

Ramas enfocadas en configuración de base de datos.

#### Ejemplo:

feature/db/conexion
feature/db/migrations
feature/db/schema

### bugfix

Ramas utilizadas para corregir errores detectados durante el desarrollo.

#### Ejemplo:

bugfix/login-error
bugfix/api-validation

### hotfix

Ramas utilizadas para corregir errores críticos en producción.

Se crean desde main.

#### Ejemplo:

hotfix/security-fix
hotfix/database-connection

## Flujo de Trabajo

### 1. Crear una rama desde develop

git checkout develop
git checkout -b feature/backend-users

### 2. Trabajar normalmente con commits

git add .
git commit -m "Create users endpoint"

### 3. Integrar la funcionalidad en develop

git checkout develop
git merge feature/backend-users

### 4. Cuando el proyecto esté listo

develop → main
