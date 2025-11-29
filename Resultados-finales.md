Aspectos logrados:

En un inicio se planteó como proyecto la creación de una pagina web la cual permitiese solicitar y recibir préstamos bancarios de manera casi inmediata, todo de manera online

Para ello en un inicio se tuvo como idea utilizar appis externas tales como webpay o autenticador de clave única, estas ideas terminaron siendo descartadas debido a que no eran de fácil acceso.  Por esto se propuso utilizar una autenticación local a modo de mostrar la idea inicial de funcionamiento.
Ahora, si bien no podemos decir que el proyecto esta listo y es un total éxito, si creemos que esta bien encaminado, debido a que la página permite la creación de usuarios, simulación de créditos y solicitudes.
[matriz trabajo.xlsx](https://github.com/user-attachments/files/23830831/matriz.trabajo.xlsx)

| Funcionalidad Principal | HU Asociada | Estado | Archivos / Evidencia (Implementación) |
| :--- | :---: | :---: | :--- |
| **Autenticación y Registro** | **HU6** | ✅ Finalizado | `backend/controlador/autentificacion.js` <br> `backend/controlador/registrar.js` <br> `frontend/vista/registrar.html` |
| **Simulación de Crédito** | **HU2** | ✅ Finalizado | `backend/controlador/solicitudes.js` *(func: cotizar)* <br> `frontend/vista/simulador.html` |
| **Evaluación de Riesgo (Motor de Reglas)** | **HU1** | ✅ Finalizado | `backend/controlador/solicitudes.js` *(func: riesgoDesdeCarga)* <br> `backend/modelo/Evaluacion.js` |
| **Registro de Solicitud desde Simulación** | **HU7** | ✅ Finalizado | `backend/controlador/solicitudes.js` *(func: crearDesdeSimulacion)* <br> `backend/modelo/Solicitud.js` |
| **Firma Digital (OTP) y Desembolso** | **HU3, HU4** | 🔄 Parcial | `backend/controlador/firma.js` *(Generación y validación OTP)* <br> `frontend/vista/firma.html` |
| **Gestión de Pagos y Cobranza** | **HU5, HU8** | 🚧 En proceso | `backend/modelo/Pago.js` *(Modelo definido, lógica pendiente)* |