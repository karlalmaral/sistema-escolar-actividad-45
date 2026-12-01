# Resumen ejecutivo — Sistema Escolar POO

> Proyecto desarrollado como parte del curso de **Programación Orientada a Objetos**.
> Autor: Karla Almaral — karlaracely.almaral@icloud.com

---

## 1. ¿Qué es este proyecto?

El **Sistema Escolar POO** es una aplicación web completa de gestión escolar que combina un **backend en C++17** (servidor HTTP con sockets TCP y base de datos SQLite) con un **frontend en HTML/CSS/JavaScript vanilla**. Permite administrar usuarios con roles diferenciados, autenticarse mediante sesiones seguras, gestionar un panel administrativo y subir/descargar archivos.

## 2. Objetivo

Demostrar la aplicación práctica de los conceptos de **Programación Orientada a Objetos** y desarrollo de software, desde un servidor monolítico hasta una arquitectura en capas con autenticación, autorización, persistencia y control de versiones.

## 3. Alcance y funcionalidades

| Módulo | Funcionalidades |
|--------|-----------------|
| **Autenticación** | Login con usuario y contraseña (`POST /api/login`), sesiones con cookies `HttpOnly` y `SameSite=Lax`, logout (`POST /api/logout`). |
| **Autorización (RBAC)** | Tres roles: alumno, maestro, administrador. Matriz de permisos centralizada; rutas no registradas se deniegan por defecto (401 sin sesión, 403 sin permiso). |
| **Panel administrativo** | CRUD completo de usuarios: listar, registrar, editar, eliminar y cambiar roles (`admin.html`). |
| **Gestión de archivos** | Subida mediante `multipart/form-data`, listado y descarga de archivos (`archivos.html`, `/api/subir`, `/archivo/{id}`). |
| **Persistencia** | Base de datos SQLite (`data/sistema.db`) para usuarios; índice de archivos en `data/uploads/index.txt`. |
| **Arquitectura** | Capas separadas: red, HTTP, enrutamiento, aplicación, dominio, persistencia. |
| **Calidad y docs** | `README.md` completo, `CHANGELOG.md`, comentarios estilo Doxygen, `Makefile`, `.gitignore`. |
| **Control de versiones** | Ramas `main`, `develop`, `feature/*`, Pull Requests y tag `v1.0.0`. |

## 4. Stack tecnológico

| Área | Tecnología |
|------|------------|
| Lenguaje backend | C++17 |
| Red | Sockets POSIX / Winsock |
| Base de datos | SQLite 3 |
| Frontend | HTML5, CSS3, JavaScript ES2020 |
| Construcción | GNU Make |
| Control de versiones | Git + GitHub |

## 5. Arquitectura del sistema

```
Cliente (Navegador)
      │ HTTP
      ▼
┌─────────────┐
│ Servidor C++│──► Router (permisos por rol)
└─────────────┘      │
      │              ▼
      │         Handlers (login, perfil, usuarios, archivos)
      │              │
      │              ▼
      │     ┌──────────────┐  ┌────────────────┐
      │     │ GestorSesión │  │ BaseDatosSQL   │
      │     │ (memoria)    │  │ (SQLite disco) │
      │     └──────────────┘  └────────────────┘
      │
      ▼
Archivos estáticos (public/) y uploads (data/uploads/)
```

## 6. Clases principales

| Clase | Responsabilidad |
|-------|-----------------|
| `Servidor` | Orquesta sockets, parseo HTTP, verifica sesión/rol y delega al handler. |
| `Router` | Matriz de permisos: define qué rol puede acceder a cada ruta/método. |
| `HTTP` | Parseo de peticiones y serialización de respuestas HTTP. |
| `Usuario` | Modelo base de datos de usuario (nombre, usuario, contraseña, rol). |
| `BaseDatosSQL` | CRUD de usuarios en SQLite. |
| `GestorSesiones` | Sesiones en memoria identificadas por cookie `sessionId`. |
| `RepositorioArchivos` | Subida, listado y descarga de archivos en disco. |

## 7. Endpoints de la API

| Método | Ruta | Rol | Descripción |
|--------|------|-----|-------------|
| POST | `/api/login` | Público | Inicia sesión y crea cookie |
| POST | `/api/logout` | Cualquier sesión | Cierra sesión |
| GET | `/api/perfil` | Cualquier sesión | Datos del usuario autenticado |
| GET | `/api/usuarios` | admin | Lista usuarios |
| POST | `/api/usuarios` | admin | Crea usuario |
| PUT | `/api/usuarios/{u}` | admin | Actualiza usuario |
| DELETE | `/api/usuarios/{u}` | admin | Elimina usuario |
| PUT | `/api/usuarios/{u}/rol` | admin | Cambia rol de usuario |
| GET | `/api/archivos` | Cualquier sesión | Lista archivos subidos |
| POST | `/api/subir` | admin, maestro | Sube archivo (`multipart`) |
| GET | `/archivo/{id}` | Cualquier sesión | Descarga archivo por ID |

## 8. Evolución del proyecto (actividades 37–45)

- **Actividad 37:** Autenticación (login, `POST /api/login`, validación de credenciales).
- **Actividad 38:** Sesiones mediante cookies (`sessionId`, `HttpOnly`, logout).
- **Actividad 39:** Roles y autorización (RBAC, matriz de permisos, 401/403).
- **Actividad 40:** Panel administrativo (CRUD de usuarios, cambio de roles).
- **Actividad 41:** Gestión de archivos (subida, listado, descarga, `multipart/form-data`).
- **Actividad 42:** Refactorización general (código monolítico → capas `src/`/`include/`).
- **Actividad 43:** Documentación del proyecto (`README.md`, `CHANGELOG.md`, Doxygen).
- **Actividad 44:** Control de versiones con GitHub (ramas, PRs, tag `v1.0.0`).
- **Actividad 45:** Presentación final (este documento y materiales de defensa).

## 9. Decisiones de diseño

- **Sesiones en memoria:** Simples y suficientes para el ámbito académico; se pierden al reiniciar el servidor.
- **Contraseñas en texto plano:** Deuda técnica documentada; en producción usar bcrypt o argon2 con salt.
- **Autorización por ruta:** Matriz centralizada en `Router`; denegar por defecto es más seguro.
- **Archivos fuera de `public/`:** Se guardan en `data/uploads/` para evitar exposición directa y ejecución no intencionada.
- **Frontend vanilla:** Sin frameworks; se demuestra dominio de HTML/CSS/JS puro y `fetch`.

## 10. Mejoras futuras (documentadas)

- Hash de contraseñas (bcrypt / argon2) con salt.
- HTTPS con TLS o proxy inverso (nginx / Caddy).
- Rate limiting en login contra fuerza bruta.
- Sesiones persistidas en BD para sobrevivir reinicios.
- Paginación y ordenamiento en el panel administrativo.
- Multi-rol y permisos granulares (RBAC avanzado).
- Doble factor de autenticación (2FA).
- Tests automatizados (GoogleTest / Catch2).
- GitHub Actions para compilación en cada push.

## 11. Conclusión

El proyecto demuestra la capacidad de diseñar, implementar, documentar y versionar un sistema completo de software aplicando POO, arquitectura en capas, seguridad básica de autenticación y autorización, persistencia de datos y control de versiones colaborativo.

---

**Repositorios:**
- `https://github.com/karlalmaral/sistema-escolar-actividad-37` (Login)
- `https://github.com/karlalmaral/sistema-escolar-actividad-38` (Sesiones)
- `https://github.com/karlalmaral/sistema-escolar-actividad-39` (Roles/Autorización)
- `https://github.com/karlalmaral/sistema-escolar-actividad-40` (Panel admin)
- `https://github.com/karlalmaral/sistema-escolar-actividad-41` (Archivos)
- `https://github.com/karlalmaral/sistema-escolar-actividad-42` (Refactorización)
- `https://github.com/karlalmaral/sistema-escolar-actividad-43` (Documentación)
- `https://github.com/karlalmaral/sistema-escolar-actividad-44` (Git/GitHub)
- `https://github.com/karlalmaral/sistema-escolar-actividad-45` (Presentación final)
