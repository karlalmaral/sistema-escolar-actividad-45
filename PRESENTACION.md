# Presentación final — Sistema Escolar POO

> Defensa del proyecto. Vale el 50% del saber. No cuenta como actividad del hacer.

---

## 1. Título

# Sistema Escolar POO

Sistema de gestión escolar con backend en C++ y frontend web.

**Autor:** Karla Almaral  
**Curso:** Programación Orientada a Objetos  
**Fecha:** Noviembre 2026

---

## 2. Evolución del sistema

### Inicio del proyecto

```text
main.cpp

Hola Mundo
```

### Primer sistema

```text
Programa de consola

Clases básicas
```

### Sistema web

```text
Servidor HTTP

HTML

CSS

JavaScript
```

### Aplicación completa

```text
POO

API REST

Usuarios

Roles

Persistencia

GitHub
```

---

## 3. Arquitectura del sistema

```mermaid
graph TD
    A[Cliente / Navegador] -->|HTTP| B[Servidor C++]
    B --> C[Router]
    C --> D[Handlers]
    D --> E[Gestor Sesiones]
    D --> F[BaseDatosSQL]
    E --> G[(Sesiones en memoria)]
    F --> H[(SQLite sistema.db)]
    B --> I[public/ archivos estáticos]
    B --> J[data/uploads/ archivos subidos]
```

**Capas:**
1. Presentación: HTML/CSS/JS en el navegador.
2. API: Servidor HTTP con sockets TCP.
3. Enrutamiento: Router (matriz de permisos por rol).
4. Aplicación: Handlers de cada endpoint.
5. Dominio: Clase `Usuario` y derivadas.
6. Persistencia: SQLite y archivos en disco.

---

## 4. Clases principales

| Clase | Responsabilidad |
|-------|-----------------|
| `Servidor` | Orquesta sockets, parseo HTTP y enrutamiento. |
| `Router` | Matriz de permisos: ¿qué rol puede acceder a cada ruta? |
| `HTTP` | Parseo de peticiones y serialización de respuestas. |
| `Usuario` | Modelo base de datos de usuario (nombre, rol, contraseña). |
| `BaseDatosSQL` | CRUD de usuarios en SQLite. |
| `GestorSesiones` | Sesiones en memoria identificadas por cookie. |
| `RepositorioArchivos` | Subida, listado y descarga de archivos. |

---

## 5. Funcionalidades implementadas

- Login con usuario y contraseña (`POST /api/login`).
- Sesiones con cookies `HttpOnly`, `SameSite=Lax`, ID de 128 bits.
- Tres roles: alumno, maestro, administrador.
- Autorización por ruta con matriz de permisos (401 / 403).
- Panel administrativo: CRUD de usuarios y cambio de roles.
- Subida y descarga de archivos (`multipart/form-data`).
- Persistencia en SQLite (`data/sistema.db`).
- Refactorización en capas: `src/`, `include/`, `public/`, `data/`.
- Documentación completa: README, comentarios Doxygen, CHANGELOG.
- Control de versiones: ramas `main`, `develop`, `feature/*`, Pull Requests.

---

## 6. Endpoints de la API

| Método | Ruta | Rol | Descripción |
|--------|------|-----|-------------|
| POST | `/api/login` | Público | Inicia sesión |
| POST | `/api/logout` | Cualquier sesión | Cierra sesión |
| GET | `/api/perfil` | Cualquier sesión | Datos del usuario |
| GET | `/api/usuarios` | admin | Lista usuarios |
| POST | `/api/usuarios` | admin | Crea usuario |
| PUT | `/api/usuarios/{u}` | admin | Actualiza usuario |
| DELETE | `/api/usuarios/{u}` | admin | Elimina usuario |
| PUT | `/api/usuarios/{u}/rol` | admin | Cambia rol |
| GET | `/api/archivos` | Cualquier sesión | Lista archivos |
| POST | `/api/subir` | admin, maestro | Sube archivo |
| GET | `/archivo/{id}` | Cualquier sesión | Descarga archivo |

---

## 7. Problemas encontrados y soluciones

| Problema | Solución |
|----------|----------|
| Parseo de cookies con espacios | Trimming robusto de la cabecera `Cookie`. |
| Corrupción de archivos binarios | Lectura/escritura en modo `ios::binary`. |
| IDs de sesión predecibles | `random_device` + `mt19937_64` (128 bits). |
| Duplicación de código en handlers | Extraer a funciones y clases por capa. |
| Clase `Servidor` demasiado grande | Dividir en `Router`, `HTTP`, `BaseDatosSQL`, `Sesiones`. |
| Conflictos de ramas en Git | Ramas cortas + `pull` frecuente + Pull Requests. |

---

## 8. Decisiones de diseño

- **Sesiones en memoria:** Simples para el ámbito académico; se pierden al reiniciar.
- **Contraseñas en texto plano:** Deuda técnica documentada; en producción usar bcrypt/argon2.
- **Autorización por ruta:** Matriz centralizada en `Router`; denegar por defecto.
- **Archivos fuera de `public/`:** Se guardan en `data/uploads/` para evitar exposición directa.
- **Makefile:** Compilación automatizada con un solo comando.

---

## 9. Mejoras futuras

- Hash de contraseñas (bcrypt / argon2) con salt.
- HTTPS con TLS (o proxy inverso como nginx/Caddy).
- Rate limiting en login para prevenir fuerza bruta.
- Sesiones persistidas en BD para sobrevivir reinicios.
- Paginación y ordenamiento en el panel administrativo.
- Multi-rol y permisos granulares (RBAC avanzado).
- Doble factor de autenticación (2FA).
- Tests automatizados (GoogleTest / Catch2).
- GitHub Actions para CI (compilación en cada push).

---

## 10. Demostración en vivo

1. Arrancar el servidor: `./servidor`.
2. Abrir `http://localhost:8080/login.html`.
3. Iniciar sesión como administrador.
4. Acceder al panel administrativo (`/admin.html`).
5. Registrar, editar y eliminar usuarios.
6. Cambiar roles de usuarios.
7. Subir y descargar un archivo.
8. Cerrar sesión y verificar que las rutas protegidas devuelven 401.

---

## 11. Conclusión

El sistema demuestra la aplicación práctica de POO, arquitectura en capas,
autenticación y autorización, persistencia y control de versiones en un
proyecto completo de gestión escolar.

**Gracias por su atención.**
