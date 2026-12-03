# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos |  |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Script ejecutado desde la búsqueda | A03 – Injection | Tampering | Alta |
| 2 | Cambio de contraseña de otro usuario | A07 – Authentication Failures | Spoofing | Crítica |
| 3 | Carpeta /ftp listada en robots.txt | A05 – Security Misconfiguration | Information Disclosure | Media |
| 4 | Login de administrador sin contraseña | A03 – Injection | Elevation of Privilege | Crítica |
| 5 | Catálogo completo en /api/products sin sesión | A01 – Broken Access Control | Information Disclosure | Media |
| 6 | Error del servidor muestra detalles internos | A05 – Security Misconfiguration | Information Disclosure | Baja |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: Script ejecutado desde la búsqueda

**Prueba realizada:** En el buscador de productos se escribió una etiqueta HTML con JavaScript en vez de un producto.

**Evidencia (lo que observamos):** Salió una ventana de alerta en el navegador, o sea que el código se ejecutó.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El texto de búsqueda se pinta en la página como HTML |
| **Criterio** | OWASP A03 (XSS), toda salida debe codificarse |
| **Causa** | No se sanitiza la entrada y no hay cabecera CSP |
| **Efecto** | Se podría robar la cookie de sesión o cambiar lo que ve la víctima |
| **Recomendación** | Codificar la salida, sanitizar la entrada y configurar Content-Security-Policy |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : Cambio de contraseña de otro usuario

**Prueba realizada:** Desde "Forgot Password" se puso el correo de Bender y se respondió su pregunta de seguridad buscando el dato.

**Evidencia (lo que observamos):** Se guardó una contraseña nueva para Bender sin conocer la anterior y se marcó el reto "Reset Bender's Password".

| Elemento | Descripción |
| --- | --- |
| **Condición** | La recuperación de cuenta solo pide una respuesta fácil de adivinar |
| **Criterio** | OWASP A07, la recuperación debe validar al dueño real de la cuenta |
| **Causa** | Se confía solo en preguntas de seguridad |
| **Efecto** | Cualquiera puede quedarse con cuentas de otros clientes |
| **Recomendación** | Mandar un enlace con token de un solo uso al correo y activar MFA |

### Hallazgo N° 3 : Carpeta /ftp listada en robots.txt

**Prueba realizada:** Se abrió localhost:3000/robots.txt y luego la ruta que aparecía ahí.

**Evidencia (lo que observamos):** robots.txt tiene "Disallow: /ftp" y al entrar a /ftp se ve un listado de archivos internos.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Una carpeta interna está indicada en robots.txt y se puede abrir |
| **Criterio** | OWASP A05, no dejar rutas internas expuestas |
| **Causa** | Se usa robots.txt para esconder en vez de proteger |
| **Efecto** | Descarga de documentos internos de la empresa |
| **Recomendación** | Sacar la ruta de robots.txt, proteger /ftp con autenticación y desactivar el listado |

### Hallazgo N° 4 : Login de administrador sin contraseña

**Prueba realizada:** En el formulario de login se escribió en el correo una condición SQL siempre verdadera y en la contraseña un texto cualquiera.

**Evidencia (lo que observamos):** La página nos dejó entrar directo con la cuenta admin@juice-sh.op y salió el reto "Login Admin" como completado.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El login permite ingresar como admin sin saber la clave |
| **Criterio** | OWASP A03, las consultas a la base de datos deben ir parametrizadas |
| **Causa** | El correo que escribe el usuario se pega tal cual dentro de la consulta SQL |
| **Efecto** | Un atacante toma la cuenta con más privilegios de la tienda |
| **Recomendación** | Usar consultas preparadas, validar el formato del correo y bloquear tras varios intentos |

### Hallazgo N° 5 : Catálogo completo en /api/products sin sesión

**Prueba realizada:** Sin iniciar sesión se abrió localhost:3000/api/products en el navegador.

**Evidencia (lo que observamos):** Respondió un JSON con todos los productos y campos internos como deluxePrice, createdAt y deletedAt.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La API entrega más datos de los que necesita el cliente |
| **Criterio** | OWASP A01, exponer solo lo necesario |
| **Causa** | Se devuelve el registro completo de la base de datos |
| **Efecto** | Ayuda a mapear la aplicación y ver datos internos o borrados |
| **Recomendación** | Filtrar los campos de la respuesta y pedir autenticación donde corresponda |

### Hallazgo N° 6 : Error del servidor muestra detalles internos

**Prueba realizada:** Se llamó a una ruta de la API que no existe para forzar un error.

**Evidencia (lo que observamos):** La página de error mostró el mensaje técnico con la ruta de archivos y la tecnología del servidor (Express), y se marcó el reto "Error Handling".

| Elemento | Descripción |
| --- | --- |
| **Condición** | Los errores muestran información técnica al usuario |
| **Criterio** | OWASP A05, los mensajes de error deben ser genéricos |
| **Causa** | La app corre con el manejo de errores en modo desarrollo |
| **Efecto** | El atacante conoce la tecnología y rutas internas para planear ataques |
| **Recomendación** | Mostrar un mensaje genérico y guardar el detalle solo en los logs |

---

## 5. Lista de cotejo (antes de entregar)

- [ ] Cada hallazgo describe en texto la prueba y lo que se observó
- [ ] Cada hallazgo está clasificado en una categoría OWASP
- [ ] Cada hallazgo tiene una recomendación concreta (un control)
- [ ] Se completó la tabla resumen con la severidad de cada uno
- [ ] Se menciona al menos una implicancia legal
# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos |  |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Login de administrador sin contraseña | A03 – Injection | Elevation of Privilege | Crítica |
| 2 | Cambio de contraseña de otro usuario | A07 – Authentication Failures | Spoofing | Crítica |
| 3 | Panel /administration sin control de rol | A01 – Broken Access Control | Elevation of Privilege | Alta |
| 4 | Script ejecutado desde la búsqueda | A03 – Injection | Tampering | Alta |
| 5 | Pregunta de seguridad visible con solo el correo | A07 – Authentication Failures | Information Disclosure | Media |
| 6 | Carpeta /ftp listada en robots.txt | A05 – Security Misconfiguration | Information Disclosure | Media |
| 7 | Catálogo completo en /api/products sin sesión | A01 – Broken Access Control | Information Disclosure | Media |
| 8 | Error del servidor muestra detalles internos | A05 – Security Misconfiguration | Information Disclosure | Baja |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: Login de administrador sin contraseña

**Prueba realizada:** En el formulario de login se escribió en el correo una condición SQL siempre verdadera y en la contraseña un texto cualquiera.

**Evidencia (lo que observamos):** La página nos dejó entrar directo con la cuenta admin@juice-sh.op y salió el reto "Login Admin" como completado.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El login permite ingresar como admin sin saber la clave |
| **Criterio** | OWASP A03, las consultas a la base de datos deben ir parametrizadas |
| **Causa** | El correo que escribe el usuario se pega tal cual dentro de la consulta SQL |
| **Efecto** | Un atacante toma la cuenta con más privilegios de la tienda |
| **Recomendación** | Usar consultas preparadas, validar el formato del correo y bloquear tras varios intentos |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : Cambio de contraseña de otro usuario

**Prueba realizada:** Desde "Forgot Password" se puso el correo de Bender y se respondió su pregunta de seguridad buscando el dato.

**Evidencia (lo que observamos):** Se guardó una contraseña nueva para Bender sin conocer la anterior y se marcó el reto "Reset Bender's Password".

| Elemento | Descripción |
| --- | --- |
| **Condición** | La recuperación de cuenta solo pide una respuesta fácil de adivinar |
| **Criterio** | OWASP A07, la recuperación debe validar al dueño real de la cuenta |
| **Causa** | Se confía solo en preguntas de seguridad |
| **Efecto** | Cualquiera puede quedarse con cuentas de otros clientes |
| **Recomendación** | Mandar un enlace con token de un solo uso al correo y activar MFA |

### Hallazgo N° 3 : Panel /administration sin control de rol

**Prueba realizada:** Con la sesión de admin se escribió a mano la ruta /#/administration en la barra del navegador.

**Evidencia (lo que observamos):** Cargó el panel con la lista de usuarios registrados y las opiniones de los clientes, aunque el menú no muestra esa opción.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La ruta del panel solo está escondida en el menú |
| **Criterio** | OWASP A01, los permisos se revisan en el servidor |
| **Causa** | No hay validación de rol en el backend para esa página |
| **Efecto** | Se exponen correos de usuarios y se pueden borrar comentarios |
| **Recomendación** | Revisar el rol en cada petición del servidor y aplicar mínimo privilegio |

### Hallazgo N° 4 : Script ejecutado desde la búsqueda

**Prueba realizada:** En el buscador de productos se escribió una etiqueta HTML con JavaScript en vez de un producto.

**Evidencia (lo que observamos):** Salió una ventana de alerta en el navegador, o sea que el código se ejecutó.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El texto de búsqueda se pinta en la página como HTML |
| **Criterio** | OWASP A03 (XSS), toda salida debe codificarse |
| **Causa** | No se sanitiza la entrada y no hay cabecera CSP |
| **Efecto** | Se podría robar la cookie de sesión o cambiar lo que ve la víctima |
| **Recomendación** | Codificar la salida, sanitizar la entrada y configurar Content-Security-Policy |

### Hallazgo N° 5 : Pregunta de seguridad visible con solo el correo

**Prueba realizada:** En "Forgot Password" se probaron correos de varios usuarios (admin, jim y otros).

**Evidencia (lo que observamos):** Para cada correo la página muestra su pregunta de seguridad, y para correos que no existen no muestra nada.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se puede saber qué correos existen y qué pregunta tiene cada uno |
| **Criterio** | OWASP A07, no se debe revelar si una cuenta existe |
| **Causa** | El formulario responde distinto según el correo |
| **Efecto** | El atacante sabe a quién atacar y qué dato investigar |
| **Recomendación** | Dar el mismo mensaje para cualquier correo y no mostrar la pregunta |

### Hallazgo N° 6 : Carpeta /ftp listada en robots.txt

**Prueba realizada:** Se abrió localhost:3000/robots.txt y luego la ruta que aparecía ahí.

**Evidencia (lo que observamos):** robots.txt tiene "Disallow: /ftp" y al entrar a /ftp se ve un listado de archivos internos.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Una carpeta interna está indicada en robots.txt y se puede abrir |
| **Criterio** | OWASP A05, no dejar rutas internas expuestas |
| **Causa** | Se usa robots.txt para esconder en vez de proteger |
| **Efecto** | Descarga de documentos internos de la empresa |
| **Recomendación** | Sacar la ruta de robots.txt, proteger /ftp con autenticación y desactivar el listado |

### Hallazgo N° 7 : Catálogo completo en /api/products sin sesión

**Prueba realizada:** Sin iniciar sesión se abrió localhost:3000/api/products en el navegador.

**Evidencia (lo que observamos):** Respondió un JSON con todos los productos y campos internos como deluxePrice, createdAt y deletedAt.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La API entrega más datos de los que necesita el cliente |
| **Criterio** | OWASP A01, exponer solo lo necesario |
| **Causa** | Se devuelve el registro completo de la base de datos |
| **Efecto** | Ayuda a mapear la aplicación y ver datos internos o borrados |
| **Recomendación** | Filtrar los campos de la respuesta y pedir autenticación donde corresponda |

### Hallazgo N° 8 : Error del servidor muestra detalles internos

**Prueba realizada:** Se llamó a una ruta de la API que no existe para forzar un error.

**Evidencia (lo que observamos):** La página de error mostró el mensaje técnico con la ruta de archivos y la tecnología del servidor (Express), y se marcó el reto "Error Handling".

| Elemento | Descripción |
| --- | --- |
| **Condición** | Los errores muestran información técnica al usuario |
| **Criterio** | OWASP A05, los mensajes de error deben ser genéricos |
| **Causa** | La app corre con el manejo de errores en modo desarrollo |
| **Efecto** | El atacante conoce la tecnología y rutas internas para planear ataques |
| **Recomendación** | Mostrar un mensaje genérico y guardar el detalle solo en los logs |

---

## 5. Lista de cotejo (antes de entregar)

- [ ] Cada hallazgo describe en texto la prueba y lo que se observó
- [ ] Cada hallazgo está clasificado en una categoría OWASP
- [ ] Cada hallazgo tiene una recomendación concreta (un control)
- [ ] Se completó la tabla resumen con la severidad de cada uno
- [ ] Se menciona al menos una implicancia legal
