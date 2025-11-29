## Cumplimiento de Objetivos
Nuestro objetivo principal era crear una plataforma web que permitiera pedir préstamos online de forma rápida. Como grupo, no logramos completar completamente nuestros objetivos, pero si logramos un gran avance sobre el proyecto este semestre.

Al principio, queríamos conectar el sistema con servicios reales como Webpay y ClaveÚnica. Sin embargo, nos dimos cuenta de que acceder a estas herramientas es muy difícil para un proyecto de estudiantes, cosas como estar registrados como empresa legalmente, etc. Por eso, decidimos crear nuestras propias versiones "locales" de estos sistemas, unas versiones que simulan la cosa real. Esto nos permitió cumplir con objetivos del proyecto, cómo funcionaría el proceso completo, sin depender de servicios externos que no podemos obtener.

## ¿Fue un éxito el proyecto?

Sí, consideramos que el proyecto fue exitoso. Aunque no es un producto que un banco pueda usar mañana mismo (porque le faltan las conexiones reales), podemos decir que logramos un prototipo funcional.

La página hace todo lo que prometimos:

* Registra usuarios.
* Simula créditos calculando cuotas reales.
* Evalúa el riesgo del cliente automáticamente.
* Permite firmar y aprobar la solicitud.

Creemos que está bien encaminado porque la lógica detrás de los préstamos es correcta y el flujo se cumple de principio a fin. Es el esqueleto del proyecto.

## Principales factores que influyeron en el resultado

Hubo dos puntos clave que definieron cómo quedó el proyecto final:

El acceso a herramientas externas: No poder usar las APIs oficiales (Webpay/ClaveÚnica) fue el mayor obstáculo. Esto nos obligó a cambiar el plan y programar nosotros mismos esas funciones para no detener el avance.

Enfoque en la funcionalidad: Decidimos que era más importante que el sistema funcionara bien "por dentro" (que los cálculos y los estados de la solicitud fueran correctos) antes que gastar tiempo intentando conseguir permisos que no dependían de nosotros.

[matriz trabajo.xlsx](https://github.com/user-attachments/files/23830831/matriz.trabajo.xlsx)

| Funcionalidades del Sistema | HU1 | HU2 | HU3 | HU4 | HU5 | HU6 | HU7 | HU8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Motor de Evaluación de Riesgo** | **X** | | | | | | | |
| **Simulador de Crédito (Cálculo de cuotas)** | | **X** | | | | | | |
| **Solicitud de Préstamo y Documentos** | | | **X** | | | | | |
| **Firma Digital y Validación (OTP)** | | | **X** | | | | | |
| **Motor de Desembolso / Activación** | | | | **X** | | | | |
| **Sistema de Avisos de Cobranza** | | | | | **X** | | | |
| **Historial de Pagos y Deudas** | | | | | | **X** | | **X** |
| **Registro y Guardado de Simulaciones** | | | | | | | **X** | |
| **Notificación de Pago Exitoso** | | | | | | | | **X** |