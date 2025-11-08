# Uso de APIs en el Prototipo

## Autenticación y Cookies

La aplicación usa `express-session` y cookies (HttpOnly) para mantener la sesión del usuario.

* **Navegador**: El frontend (React) ya está configurado para incluir `credentials: 'include'` en todas las peticiones `fetch`, por lo que el manejo de cookies es automático.
* **Pruebas (curl)**: Si pruebas con `curl`, usa `-c cookies.txt` en la petición de login para *guardar* la cookie de sesión, y `-b cookies.txt` en las siguientes peticiones para *enviarla* y ser reconocido como usuario autenticado.

---

## API: Cuentas

### Registrar un nuevo cliente

* **Método**: `POST`
* **URL**: `/api/registrar`
* **Body (JSON)**: `{ "rut", "nombre", "correo", "direccion", "telefono", "contrasena" }`
* **Requiere Sesión**: No.
* **Ejemplo**:
    ```bash
    curl -v -X POST http://localhost:3000/api/registrar \
      -H 'Content-Type: application/json' \
      -d '{"rut":"1.111.111-1","nombre":"Cliente Prueba","correo":"prueba@correo.cl","direccion":"Calle Falsa 123","telefono":"912345678","contrasena":"secreto"}'
    ```
* **Resultado esperado**: `201 Created` con los datos del cliente.

---

### Iniciar sesión (Login)

* **Método**: `POST`
* **URL**: `/api/login`
* **Body (JSON)**: `{ "rut", "contrasena" }`
* **Requiere Sesión**: No.
* **Ejemplo (guardando cookie)**:
    ```bash
    curl -v -c cookies.txt -X POST http://localhost:3000/api/login \
      -H 'Content-Type: application/json' \
      -d '{"rut":"1.111.111-1","contrasena":"secreto"}'
    ```
* **Resultado esperado**: `{ "ok": true }`.

---

### Verificar sesión actual

* **Método**: `GET`
* **URL**: `/api/me`
* **Requiere Sesión**: Sí.
* **Ejemplo (usando cookie)**:
    ```bash
    curl -s -b cookies.txt http://localhost:3000/api/me
    ```
* **Resultado esperado**: `{ "ok": true, "user": { "rut", "nombre", ... } }`.

---

## API: Simulador y Solicitudes

### 1. Cotizar (Simulador)

Calcula la oferta de tasa y cuota para una simulación.

* **Método**: `POST`
* **URL**: `/api/solicitudes/cotizar`
* **Requiere Sesión**: Sí.
* **Body (JSON)**: `{ "monto": number, "renta": number, "cuotas": number }`
* **Ejemplo**:
    ```bash
    curl -s -b cookies.txt -X POST http://localhost:3000/api/solicitudes/cotizar \
      -H 'Content-Type: application/json' \
      -d '{"monto":5000000,"renta":1000000,"cuotas":24}'
    ```
* **Respuesta**: `{ "ok": true, "tasaAnual": 18.5, "cuota": 250123, "total": 6002952, "intereses": 1002952, "carga": 25.0 }`.

---

### 2. Guardar simulación

Guarda el resultado de una cotización para revisarla más tarde.

* **Método**: `POST`
* **URL**: `/api/simulaciones/guardar`
* **Requiere Sesión**: Sí.
* **Body (JSON)**: `{ "monto", "renta", "cuotas", "tasaAnual", "cuota" }` (Valores obtenidos del paso 1).
* **Ejemplo**:
    ```bash
    curl -s -b cookies.txt -X POST http://localhost:3000/api/simulaciones/guardar \
      -H 'Content-Type: application/json' \
      -d '{"monto":5000000,"renta":1000000,"cuotas":24,"tasaAnual":18.5,"cuota":250123}'
    ```
* **Respuesta**: `{ "ok": true, "idSimulacion": 1 }`.
* **Nota**: Si obtienes un error que diga "clienteRut no puede ser nulo", significa que la sesión no se envió correctamente. Verifica que estés reusando las cookies del login.

---

### 3. Listar simulaciones guardadas

Obtiene todas las simulaciones en estado "activa" del usuario.

* **Método**: `GET`
* **URL**: `/api/simulaciones/guardadas`
* **Requiere Sesión**: Sí.
* **Ejemplo**:
    ```bash
    curl -s -b cookies.txt http://localhost:3000/api/simulaciones/guardadas
    ```
* **Respuesta**: `{ "ok": true, "simulaciones": [...] }`.

---

### 4. Crear solicitud formal

Confirma una simulación guardada y la convierte en una solicitud formal en estado "pendiente".

* **Método**: `POST`
* **URL**: `/api/solicitudes/crear`
* **Requiere Sesión**: Sí.
* **Body (JSON)**: `{ "idSimulacion": <id_obtenido_en_paso_2_o_3> }`
* **Ejemplo**:
    ```bash
    curl -s -b cookies.txt -X POST http://localhost:3000/api/solicitudes/crear \
      -H 'Content-Type: application/json' \
      -d '{"idSimulacion":1}'
    ```
* **Respuesta**: `{ "ok": true, "idSolicitud": 1, "estado": "pendiente" }`.