# Casos de Prueba - Transferencias Bancarias

## Historia de Usuario
Como cliente con cuenta activa, quiero realizar transferencias bancarias de forma segura y confiable, respetando los límites establecidos y con validaciones de seguridad apropiadas.

## Sistema: Banca Online
**Criticidad:** Crítica (transacciones financieras)  
**Límites:** $50.000 diarios | $5.000.000 mensuales  
**Seguridad:** Token OTP obligatorio > $1.000.000  
**Horario:** 24/7 con mantenimiento 1AM-3AM  

---

| ID | Escenario | Pre-condiciones | Pasos | Validaciones | Resultado Esperado | Datos Prueba |
|---|---|---|---|---|---|---|
| **TC-TRF-001** | Path feliz - Transferencia exitosa dentro de límites | - Cliente autenticado<br>- Cuenta origen activa<br>- Saldo suficiente: $100.000<br>- Límite diario disponible<br>- Fuera de horario mantenimiento | 1. POST /api/transferencias/realizar<br>2. Enviar datos válidos<br>3. Verificar respuesta<br>4. Consultar saldo actualizado | - Status Code = 200<br>- Saldo debitado correctamente<br>- Transacción registrada<br>- Límite diario actualizado<br>- Tiempo respuesta < 5s | - Status 200<br>- Transferencia exitosa<br>- Saldo origen: $70.000<br>- Comprobante generado<br>- Notificación enviada<br>- estado = "COMPLETADA" | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 30000, "concepto": "Pago servicios"}``` |
| **TC-TRF-002** | Exceder límite diario ($50.000) | - Cliente autenticado<br>- Saldo: $100.000<br>- Ya transferido hoy: $40.000<br>- Intenta transferir: $15.000 | 1. Intentar transferencia $15.000<br>2. Sistema valida límite diario<br>3. Verificar rechazo | - Status Code = 400<br>- Límite diario validado<br>- Monto no debitado<br>- Mensaje descriptivo<br>- limite_disponible en response | - Status 400<br>- Error: "Límite diario excedido"<br>- Disponible hoy: $10.000<br>- Saldo sin cambios<br>- Sugerencia: dividir transferencia | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 15000}```<br>**Límite usado:** $40.000 |
| **TC-TRF-003** | Exceder límite mensual ($5.000.000) | - Cliente autenticado<br>- Saldo: $2.000.000<br>- Transferido este mes: $4.900.000<br>- Intenta: $200.000 | 1. Intentar transferencia $200.000<br>2. Sistema valida límite mensual<br>3. Verificar rechazo<br>4. Validar mensaje | - Status Code = 400<br>- Límite mensual validado<br>- limite_mensual_disponible mostrado<br>- Fecha renovación límite | - Status 400<br>- Error: "Límite mensual excedido"<br>- Disponible este mes: $100.000<br>- Renovación: 01/01/2026<br>- Saldo sin cambios | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 200000}```<br>**Usado mes:** $4.900.000 |
| **TC-TRF-004** | Saldo insuficiente | - Cliente autenticado<br>- Saldo actual: $5.000<br>- Intenta transferir: $10.000 | 1. Intentar transferencia $10.000<br>2. Sistema valida saldo<br>3. Verificar rechazo<br>4. Validar saldo disponible | - Status Code = 400<br>- Saldo validado pre-transacción<br>- No se crea transacción<br>- saldo_disponible en response | - Status 400<br>- Error: "Saldo insuficiente"<br>- Saldo disponible: $5.000<br>- Monto solicitado: $10.000<br>- Faltante: $5.000 | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 10000}```<br>**Saldo:** $5.000 |
| **TC-TRF-005** | Token OTP inválido para monto alto (>$1.000.000) | - Cliente autenticado<br>- Saldo: $3.000.000<br>- Monto: $1.500.000<br>- Token OTP requerido | 1. Enviar transferencia sin OTP<br>2. Verificar validación<br>3. Enviar con OTP inválido<br>4. Validar rechazo | - Status Code = 401<br>- OTP requerido para monto > $1M<br>- OTP validado antes de procesar<br>- Intentos registrados | - Status 401<br>- Error: "Token OTP requerido"<br>- O "Token OTP inválido"<br>- Máximo 3 intentos<br>- Transacción no procesada | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 1500000, "otp": "000000"}```<br>**OTP correcto:** "123456" |
| **TC-TRF-006** | Transferencia en horario de mantenimiento (1AM-3AM) | - Cliente autenticado<br>- Hora: 01:30 AM<br>- Sistema en mantenimiento | 1. Intentar transferencia<br>2. Verificar rechazo por mantenimiento<br>3. Validar mensaje y horario | - Status Code = 503<br>- Validación de horario<br>- Mensaje con horario disponible<br>- No procesa transacción | - Status 503<br>- Error: "Sistema en mantenimiento"<br>- Horario disponible: 3AM-1AM<br>- Sugerencia: programar transferencia | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 20000}```<br>**Hora:** 01:30 AM |
| **TC-TRF-007** | Cuenta destino inválida o inexistente | - Cliente autenticado<br>- Saldo suficiente<br>- Cuenta destino no existe | 1. Enviar transferencia<br>2. Sistema valida cuenta destino<br>3. Verificar rechazo<br>4. Validar que no se debita | - Status Code = 404<br>- Validación cuenta destino<br>- Saldo no debitado<br>- Transacción no registrada | - Status 404<br>- Error: "Cuenta destino no existe"<br>- Verificar número de cuenta<br>- Saldo sin cambios<br>- No genera comprobante | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "0000000000", "monto": 10000}``` |
| **TC-TRF-008** | Cuenta destino con formato inválido | - Cliente autenticado<br>- Cuenta destino formato incorrecto | 1. Enviar cuenta con letras<br>2. Validar formato<br>3. Verificar rechazo | - Status Code = 422<br>- Validación formato cuenta<br>- Mensaje descriptivo<br>- No procesa | - Status 422<br>- Error: "Formato de cuenta inválido"<br>- Formato esperado: 10 dígitos<br>- No procesa transferencia | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "ABC123", "monto": 10000}``` |
| **TC-TRF-009** | Edge case - Transferencia monto mínimo ($0.01) | - Cliente autenticado<br>- Saldo: $1.000 | 1. Transferir $0.01<br>2. Verificar procesamiento<br>3. Validar débito y crédito | - Status Code = 200<br>- Monto mínimo aceptado<br>- Saldo actualizado<br>- Comisión aplicada si aplica | - Status 200<br>- Transferencia exitosa<br>- Saldo debitado: $0.01<br>- Comprobante generado<br>- estado = "COMPLETADA" | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 0.01}``` |
| **TC-TRF-010** | Edge case - Monto negativo | - Cliente autenticado | 1. Intentar transferencia con monto negativo<br>2. Validar rechazo<br>3. Verificar mensaje | - Status Code = 422<br>- Validación monto positivo<br>- No procesa<br>- Mensaje descriptivo | - Status 422<br>- Error: "Monto debe ser mayor a 0"<br>- Validación pre-procesamiento<br>- No genera transacción | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": -5000}``` |
| **TC-TRF-011** | Edge case - Decimales excesivos | - Cliente autenticado<br>- Saldo suficiente | 1. Enviar monto con 5 decimales<br>2. Validar redondeo o rechazo<br>3. Verificar procesamiento | - Status Code = 200 o 422<br>- Redondeo a 2 decimales<br>- O rechazo por formato<br>- Comportamiento consistente | - Opción A: Redondea a $10.99<br>- Opción B: Rechaza con error formato<br>- Documentar comportamiento esperado<br>- Consistencia en toda la app | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 10.99999}``` |
| **TC-TRF-012** | Concurrencia - Dos transferencias simultáneas agotando saldo | - Cliente autenticado<br>- Saldo: $50.000<br>- 2 requests simultáneos de $40.000 c/u | 1. Enviar 2 transferencias paralelas<br>2. Cada una por $40.000<br>3. Verificar control concurrencia<br>4. Validar que solo 1 procesa | - Status Code: 1 con 200, 1 con 400<br>- Lock de cuenta<br>- Saldo consistente<br>- No sobregiro<br>- Atomicidad | - Request 1: Status 200 (exitosa)<br>- Request 2: Status 400 (saldo insuficiente)<br>- Saldo final: $10.000<br>- Sin race conditions<br>- Integridad datos | 2 requests paralelos:<br>```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 40000}``` |
| **TC-TRF-013** | Cuenta origen bloqueada | - Cuenta origen bloqueada por seguridad<br>- Estado: "BLOQUEADA"<br>- Cliente autenticado | 1. Intentar transferencia<br>2. Sistema valida estado cuenta<br>3. Verificar rechazo<br>4. Validar mensaje | - Status Code = 403<br>- Estado cuenta validado<br>- Motivo bloqueo informado<br>- No procesa | - Status 403<br>- Error: "Cuenta bloqueada"<br>- Motivo: "Seguridad"<br>- Contactar banco<br>- No genera transacción | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "9876543210", "monto": 10000}```<br>**Estado:** BLOQUEADA |
| **TC-TRF-014** | Cuenta origen = Cuenta destino | - Cliente autenticado<br>- Intenta transferir a misma cuenta | 1. Enviar transferencia misma cuenta<br>2. Validar cuentas diferentes<br>3. Verificar rechazo | - Status Code = 400<br>- Validación cuenta origen ≠ destino<br>- Mensaje claro<br>- No procesa | - Status 400<br>- Error: "No puede transferir a la misma cuenta"<br>- Verificar cuenta destino<br>- No genera transacción | ```json<br>{"cuenta_origen": "0123456789", "cuenta_destino": "0123456789", "monto": 10000}``` |
| **TC-TRF-015** | Transferencia con campos obligatorios faltantes | - Cliente autenticado | 1. Enviar sin cuenta_destino<br>2. Enviar sin monto<br>3. Enviar sin cuenta_origen<br>4. Validar cada caso | - Status Code = 422<br>- Validación campos obligatorios<br>- Detalle de campos faltantes<br>- No procesa | - Status 422<br>- Error: "Campos obligatorios faltantes"<br>- Lista de campos requeridos<br>- Detalle por cada campo<br>- No genera transacción | ```json<br>{"cuenta_origen": "0123456789", "monto": 10000}```<br>(sin cuenta_destino) |

---

## Reglas de Negocio Adicionales

### Límites y Restricciones
- **Límite diario:** $50.000 (reinicia 00:00 hrs)
- **Límite mensual:** $5.000.000 (reinicia día 1 del mes)
- **Monto mínimo:** $0.01
- **Monto máximo por transacción:** $5.000.000
- **Token OTP:** Obligatorio para montos > $1.000.000

### Seguridad
- **OTP válido por:** 5 minutos
- **Máximo intentos OTP:** 3 (luego bloqueo temporal)
- **Bloqueo temporal:** 30 minutos
- **Audit trail:** Todas las transacciones registradas

### Horarios
- **Operativo:** 24/7
- **Mantenimiento:** 1:00 AM - 3:00 AM (lunes a viernes)
- **Mantenimiento extendido:** Notificado con 48 horas de anticipación

---

## Validaciones de Seguridad

| Validación | Descripción | Nivel |
|------------|-------------|-------|
| Autenticación | Token JWT válido | Crítico |
| Autorización | Cuenta pertenece al usuario | Crítico |
| OTP | Para montos > $1.000.000 | Alto |
| Anti-fraude | Patrones sospechosos | Alto |
| Rate limiting | Max 10 transferencias/minuto | Medio |

---

## Métricas de Performance

| Métrica | Objetivo | Crítico |
|---------|----------|---------|
| Tiempo de respuesta | < 5 segundos | < 10 segundos |
| Disponibilidad | > 99.9% | > 99.5% |
| Tasa de éxito | > 99% | > 95% |
| Concurrencia | 1000 usuarios simultáneos | Sin degradación |

---

## Prioridades de Ejecución

1. **Crítica:** TC-TRF-001, TC-TRF-004, TC-TRF-005, TC-TRF-012, TC-TRF-013
2. **Alta:** TC-TRF-002, TC-TRF-003, TC-TRF-007, TC-TRF-008, TC-TRF-014
3. **Media:** TC-TRF-006, TC-TRF-009, TC-TRF-010, TC-TRF-011, TC-TRF-015

---

## Casos de Prueba de Integración Adicionales

- Rollback de transacción en caso de error después del débito
- Notificaciones push/email/SMS post-transferencia
- Actualización de límites en tiempo real
- Sincronización entre canales (web, móvil, cajeros)
- Reversión de transferencias (con autorización)
