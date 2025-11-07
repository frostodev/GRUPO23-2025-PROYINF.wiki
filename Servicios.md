# Uso de APIs en el Prototipo
Autenticación y cookies
-----------------------
- La aplicación usa `express-session` y cookies para mantener sesión.  
- En el navegador el frontend ya incluye `credentials: 'include'` en los fetch.  
- Si pruebas con curl usa `-c cookies.txt` para guardar cookies en el login y `-b cookies.txt` para reusarlas en llamadas autenticadas.
---
### Registrar (solo si no tienes cuenta de prueba)
- Método: POST
- URL: /api/registrar
- Body (JSON): { "rut","nombre","correo","direccion","telefono","contrasena" }
- Ejemplo:
```bash
curl -v -X POST http://localhost:3000/api/registrar \
  -H 'Content-Type: application/json' \
  -d '{"rut":"1","nombre":"1","correo":"1@1.cl","direccion":"1","telefono":"1","contrasena":"1"}'
```
- Resultado esperado: 201 Created con datos del cliente.
---
### Login
- Método: POST
- URL: /api/login
- Body (JSON): { "rut", "contrasena" }
- Ejemplo (guardar cookies):
```bash
curl -v -c cookies.txt -X POST http://localhost:3000/api/login \
  -H 'Content-Type: application/json' \
  -d '{"rut":"1","contrasena":"1"}'
```
- Resultado esperado: { "ok": true }
---
### Verificar sesión (opcional)
- GET /api/me (usar `-b cookies.txt`)
```bash
curl -s -b cookies.txt http://localhost:3000/api/me
```
---
### Cotizar (simulador)
- POST /api/solicitudes/cotizar (requiere sesión)
- Body: { "monto": number, "renta": number, "cuotas": number }
- Ejemplo:
```bash
curl -b cookies.txt -X POST http://localhost:3000/api/solicitudes/cotizar \
  -H 'Content-Type: application/json' \
  -d '{"monto":5000000,"renta":1000000,"cuotas":24}'
```
- Respuesta: { ok:true, tasaAnual, cuota, total, intereses, carga }
---
### Guardar simulación
- POST /api/simulaciones/guardar (requiere sesión)
- Body: { monto, renta, cuotas, tasaAnual, cuota }
- Ejemplo:
```bash
curl -b cookies.txt -X POST http://localhost:3000/api/simulaciones/guardar \
  -H 'Content-Type: application/json' \
  -d '{"monto":5000000,"renta":1000000,"cuotas":24,"tasaAnual":18,"cuota":12345.67}'
```
- Resultado: { ok:true, idSimulacion }
- Nota: si obtienes un error que diga "clienteRut no puede ser nulo", significa que la sesión no contiene `user.rut` — verifica `POST /api/login` y que estés reusando cookies.
---
### Listar simulaciones guardadas
- GET /api/simulaciones/guardadas (requiere sesión)
- Ejemplo:
```bash
curl -b cookies.txt http://localhost:3000/api/simulaciones/guardadas
```
---
### Crear solicitud a partir de simulación
- POST /api/solicitudes/crear (requiere sesión)
- Body: { "idSimulacion": <id> }
- Ejemplo:
```bash
curl -b cookies.txt -X POST http://localhost:3000/api/solicitudes/crear \
  -H 'Content-Type: application/json' -d '{"idSimulacion":1}'
```