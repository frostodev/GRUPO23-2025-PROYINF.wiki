# Objetivos
Implementaremos una plataforma digital integral de préstamos de consumo que agilice y facilite el proceso de prestación de créditos desde la solicitud hasta el cobro final.
## Objetivos Principales
- Digitalizar integralmente el proceso de préstamos de consumo, desde la solicitud hasta el pago final.
- Garantizar seguridad y confiabilidad en la identificación y validación de clientes.
- Optimizar la evaluación de riesgo crediticio mediante reglas automáticas y modelos de scoring.
- Asegurar la trazabilidad y legalidad del proceso, incorporando firma electrónica y registro digital de operaciones.
- Facilitar la gestión completa del ciclo de vida del préstamo (solicitud, desembolso, pagos y cobranza) a través de canales digitales.

## Objetivos Secundarios
- Investigar y evaluar al cliente mediante antecedentes externos y APIs de terceros (Transbank, OnePay, etc).
- Analizar e implementar frameworks y plataformas adecuadas para el sistema.
- Estudiar casos de referencia internacionales (ej. Bonita, EEUU).
- Incorporar tecnologías complementarias como **OCR** para documentos y **matemática financiera** para el cálculo de préstamos y riesgo.

## Criterios de Éxito
**Para el Cliente**:
- Comprobación de identidad.
- Funcionamiento de Cuenta.

**Evaluación**:
- Sistema calificador de riesgo funcionando.

**Historial Crediticio**:
- Tiene registro de préstamos (si fueron pagados o no), pago realizado por otros bancos y que se acumulen registros actuales.

**Solicitud**:
- El cliente puede ver una simulación sobre el posible crédito pre aprobado y enviar una solicitud que tendra que tener 3 estados (pendiente, aceptado, rechazado).

**Préstamo**:
- Se realizan correctamente desembolsos.

**Pago**:
- Se registran con éxito los pagos realizados, con monto y fecha, y en caso de corresponder se cobra atraso.
- Se genera historial crediticio.