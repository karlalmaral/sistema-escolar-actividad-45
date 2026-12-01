# Guion de exposición — Sistema Escolar POO

> Defensa del proyecto (aprox. 10–15 minutos + preguntas).
> Tener el servidor corriendo antes de iniciar: `make && ./servidor`

---

## Diapositiva 1 — Título (1 min)

**Contenido:** Sistema Escolar POO — Gestión escolar con backend en C++ y frontend web. Autora: Karla Almaral.

**Qué decir:**
"Buen día. Mi nombre es Karla Almaral y voy a presentar el proyecto final del curso de Programación Orientada a Objetos: el Sistema Escolar POO. Es una aplicación web completa de gestión escolar con backend en C++17 y frontend en HTML, CSS y JavaScript."

**Qué mostrar:** Diapositiva de título. Nada más.

---

## Diapositiva 2 — Objetivo y alcance (1 min)

**Contenido:** Objetivo del proyecto, stack tecnológico y funcionalidades principales.

**Qué decir:**
"El objetivo fue aplicar los conceptos de POO y desarrollo de software en un proyecto real: servidores HTTP con sockets TCP, autenticación con sesiones, autorización por roles, persistencia en SQLite y control de versiones con Git y GitHub. El sistema permite administrar usuarios con tres roles —alumno, maestro y administrador—, gestionar un panel administrativo y subir o descargar archivos."

**Qué mostrar:** Lista de funcionalidades y tabla del stack tecnológico.

---

## Diapositiva 3 — Evolución del proyecto (1 min)

**Contenido:** Hitos: Hola Mundo → consola → servidor web → aplicación completa.

**Qué decir:**
"El proyecto se construyó de forma progresiva a lo largo de 9 actividades. Empezamos con un simple 'Hola Mundo' en consola, pasamos a un programa con clases básicas, luego integramos un servidor HTTP con HTML/CSS/JS, y finalmente llegamos a una aplicación completa con POO, API REST, usuarios, roles, persistencia y GitHub."

**Qué mostrar:** Diagrama de evolución con los 4 hitos.

---

## Diapositiva 4 — Arquitectura (1.5 min)

**Contenido:** Diagrama de capas y flujo de una petición.

**Qué decir:**
"La arquitectura está organizada en capas, aplicando el principio de responsabilidad única. El cliente se comunica por HTTP con el servidor C++. El servidor usa un Router que decide qué handler atender y verifica si el rol del usuario permite acceder a esa ruta. Los handlers delegan en el Gestor de Sesiones o en la Base de Datos SQLite. Los archivos estáticos se sirven desde public/ y los subidos se guardan en data/uploads/, fuera del alcance público."

**Qué mostrar:** Diagrama de capas (Mermaid) y flechas del flujo de petición.

---

## Diapositiva 5 — Clases principales (1.5 min)

**Contenido:** Tabla de clases y responsabilidades.

**Qué decir:**
"Las clases principales son: Servidor, que orquesta todo; Router, que maneja la matriz de permisos; HTTP, que parsea y serializa peticiones/respuestas; Usuario, modelo de datos; BaseDatosSQL, para persistencia en SQLite; GestorSesiones, para sesiones en memoria por cookie; y RepositorioArchivos, para subir y descargar archivos."

**Qué mostrar:** Tabla de clases. Señalar que Servidor solo orquesta y no conoce detalles de BD.

---

## Diapositiva 6 — Autenticación y sesiones (1.5 min)

**Contenido:** Flujo de login, cookie sessionId, HttpOnly, SameSite=Lax, 128 bits.

**Qué decir:**
"La autenticación se hace mediante POST /api/login. Al validar las credenciales, el servidor genera un ID de sesión aleatorio de 128 bits, lo guarda en memoria y lo envía al navegador en una cookie HttpOnly y SameSite=Lax. En cada petición posterior, el navegador envía la cookie automáticamente y el servidor valida la sesión. Cerrar sesión elimina la sesión del servidor y borra la cookie con Max-Age=0."

**Qué mostrar:** Flujo de login y ejemplo de curl con cookies.

---

## Diapositiva 7 — Autorización por roles (1.5 min)

**Contenido:** Tres roles, matriz de permisos, 401 vs 403, denegar por defecto.

**Qué decir:**
"Hay tres roles: alumno, maestro y administrador. Cada ruta de la API tiene asociados los roles permitidos en una matriz centralizada. Si no hay sesión válida, el servidor responde 401 Unauthorized. Si hay sesión pero el rol no tiene permiso, responde 403 Forbidden. Las rutas no registradas se deniegan por defecto, lo que es más seguro que autorizar implícitamente."

**Qué mostrar:** Tabla de permisos y ejemplos de respuesta 401/403.

---

## Diapositiva 8 — Panel administrativo (1.5 min)

**Contenido:** admin.html, CRUD de usuarios, cambio de roles, búsqueda.

**Qué decir:**
"El panel administrativo permite al usuario con rol admin listar, registrar, editar y eliminar usuarios, además de cambiar sus roles. Todo se consume desde la API con fetch y se renderiza de forma segura usando textContent para evitar XSS. El panel verifica la sesión y el rol al cargar; si no es admin, redirige."

**Qué mostrar:** Pantalla del panel administrativo (captura o demo en vivo).

---

## Diapositiva 9 — Gestión de archivos (1.5 min)

**Contenido:** multipart/form-data, subida, listado, descarga, data/uploads/, sanitización.

**Qué decir:**
"El sistema soporta subida de archivos mediante multipart/form-data. Los archivos se guardan en data/uploads/ con nombres únicos y sanitizados para evitar path traversal y sobrescritura. Se mantiene un índice con metadatos (nombre original, MIME, tamaño, fecha, usuario). Se pueden listar y descargar, forzando la descarga con Content-Disposition: attachment."

**Qué mostrar:** Pantalla de archivos y ejemplo de subida.

---

## Diapositiva 10 — Endpoints de la API (1 min)

**Contenido:** Tabla de endpoints con método, ruta, rol y descripción.

**Qué decir:**
"La API expone endpoints para login, logout, perfil, gestión de usuarios y archivos. Cada uno documenta el método, la ruta, el rol requerido y su propósito. Esto permite que cualquier consumidor sepa exactamente cómo interactuar con el sistema sin leer el código."

**Qué mostrar:** Tabla de endpoints.

---

## Diapositiva 11 — Problemas y soluciones (1 min)

**Contenido:** Tabla de problemas técnicos y cómo se resolvieron.

**Qué decir:**
"Durante el desarrollo enfrentamos problemas como la corrupción de archivos binarios al no usar modo binario, IDs de sesión predecibles al usar rand(), y la clase Servidor demasiado grande. Las soluciones fueron usar ios::binary, random_device con mt19937_64, y refactorizar en capas separadas."

**Qué mostrar:** Tabla de problemas y soluciones.

---

## Diapositiva 12 — Decisiones de diseño (1 min)

**Contenido:** Sesiones en memoria, contraseñas texto plano (deuda), archivos fuera de public/, Makefile.

**Qué decir:**
"Algunas decisiones de diseño fueron intencionales: sesiones en memoria por simplicidad académica; contraseñas en texto plano documentadas como deuda técnica para producción; archivos subidos fuera de public/ por seguridad; y un Makefile para compilar con un solo comando."

**Qué mostrar:** Lista de decisiones y justificación breve.

---

## Diapositiva 13 — Mejoras futuras (1 min)

**Contenido:** Hash de contraseñas, HTTPS, rate limiting, sesiones persistidas, paginación, 2FA, tests, CI.

**Qué decir:**
"Para una siguiente iteración planeamos: hashear contraseñas con bcrypt o argon2, implementar HTTPS, agregar rate limiting en login, persistir sesiones en BD para que sobrevivan reinicios, paginación en el panel, multi-rol, doble factor de autenticación, tests automatizados y GitHub Actions para integración continua."

**Qué mostrar:** Lista de mejoras futuras.

---

## Diapositiva 14 — Demostración en vivo (5 min)

**Contenido:** Pasos del demo (ver sección Demo Script más abajo).

**Qué decir:**
"Ahora vamos a ver el sistema en funcionamiento."

**Qué mostrar:** Navegador con el servidor corriendo en http://localhost:8080.

---

## Diapositiva 15 — Conclusión y preguntas (1 min)

**Contenido:** Resumen del aprendizaje y cierre.

**Qué decir:**
"En conclusión, este proyecto demuestra la capacidad de diseñar, implementar, documentar y versionar un sistema completo de software aplicando POO, arquitectura en capas, seguridad básica de autenticación y autorización, persistencia y control de versiones colaborativo. Gracias por su atención. Ahora estoy abierta a preguntas."

**Qué mostrar:** Diapositiva de conclusión con datos de contacto.

---

## Demo script — Demostración en vivo (paso a paso)

Tener listo en una terminal:

```bash
cd sistema-escolar-actividad-42  # o la versión más completa
make
./servidor
```

En el navegador, ir a `http://localhost:8080`.

### Paso 1: Login como administrador
1. Abrir `/login.html`.
2. Ingresar usuario `admin` y contraseña `admin123` (crear previamente en la BD si es necesario).
3. Ver que redirige a `/admin.html`.
4. Abrir DevTools → Network y observar la petición `POST /api/login` con respuesta 200 y la cookie `sessionId`.

### Paso 2: Panel administrativo — CRUD de usuarios
1. En el panel, observar la tabla de usuarios cargada.
2. Hacer clic en "Nuevo usuario", llenar nombre, usuario, contraseña y rol, guardar.
3. Ver que el usuario aparece en la tabla.
4. Editar un usuario (cambiar nombre o rol) y guardar.
5. Ver que los cambios se reflejan en la tabla.
6. Eliminar un usuario con confirmación y ver que desaparece.

### Paso 3: Cambio de rol
1. En la tabla, cambiar el rol de un usuario usando el `<select>` de la fila.
2. Confirmar el cambio.
3. Ver que se actualiza en la tabla y en la BD.

### Paso 4: Gestión de archivos
1. Ir a `/archivos.html`.
2. Subir un archivo (por ejemplo, un PDF o imagen pequeña).
3. Ver que aparece en el listado de archivos disponibles.
4. Hacer clic en descargar y verificar que el archivo se descarga correctamente.

### Paso 5: Autorización (401 / 403)
1. Cerrar sesión desde el panel.
2. Intentar acceder directamente a `http://localhost:8080/admin.html` o a `GET /api/usuarios` con curl sin cookie.
3. Ver que responde 401 Unauthorized.
4. Iniciar sesión como alumno e intentar acceder a `/api/usuarios` (solo admin).
5. Ver que responde 403 Forbidden.

### Paso 6: Persistencia
1. Detener el servidor con Ctrl+C.
2. Volver a iniciar: `./servidor`.
3. Ver que los usuarios y archivos siguen disponibles (persistencia en SQLite y disco).

---

## Preguntas probables y respuestas

**P: ¿Por qué usaron C++ en lugar de un lenguaje más común para web?**
R: Porque el objetivo del curso es POO en C++. Demuestra que se puede construir un servidor web desde cero con sockets, sin frameworks, aplicando arquitectura y buenas prácticas.

**P: ¿Las contraseñas van en texto plano?**
R: Sí, como deuda técnica documentada. En producción se usaría bcrypt o argon2 con salt. Está señalado en el README y el CHANGELOG.

**P: ¿Qué pasa si se reinicia el servidor?**
R: Las sesiones en memoria se pierden y los usuarios deben volver a loguearse, pero los datos en SQLite y los archivos en disco persisten.

**P: ¿Cómo evitan que alguien suba un archivo malicioso?**
R: Los archivos se guardan fuera de public/ (no se sirven directamente), se sanitizan los nombres, se genera un nombre único en disco, y se fuerza Content-Disposition: attachment para descarga.

**P: ¿Por qué deniegan por defecto las rutas no registradas?**
R: Es el principio de denegar por defecto: más seguro que autorizar implícitamente. Si una ruta no tiene una regla explícita, se rechaza.

**P: ¿Qué tan escalable es este sistema?**
R: Es un proyecto académico. Las sesiones están en memoria y no hay rate limiting ni paginación. Para producción se necesitarían sesiones en Redis/BBDD, HTTPS, rate limiting y pruebas automatizadas.

**P: ¿Cómo manejan el control de versiones en equipo?**
R: Usamos ramas main, develop y feature/*, con Pull Requests para integrar cambios y revisión de código antes de fusionar a develop o main.

---

**Contacto:** Karla Almaral — karlaracely.almaral@icloud.com  
**Repositorios:** github.com/karlalmaral/sistema-escolar-actividad-XX
