# Objetivos
## Objetivos Principales/Esenciales
- **Digitalizar el flujo completo de préstamos de consumo**, incorporando:
  - Comprobación de identidad con API del Registro Civil.
  - Simulación y envío de solicitudes de crédito.
  - Evaluación de riesgo automática con reglas y scoring.
  - Firma electrónica de documentos.
  - Activación y desembolso en línea.
  - Gestión de cobranza y pagos en cuotas a través de canales digitales.

## Objetivos Secundarios
- Investigar y evaluar al cliente mediante antecedentes externos y APIs de terceros (Transbank, OnePay, etc).
- Analizar e implementar frameworks y plataformas adecuadas para el sistema.
- Estudiar casos de referencia internacionales (ej. Bonita, EEUU).
- Incorporar tecnologías complementarias como **OCR** para documentos y **matemática financiera** para el cálculo de préstamos y riesgo.

## Criterios de Éxito
**Cliente**:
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