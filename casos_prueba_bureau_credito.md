# Casos de Prueba - Consulta Bureau de Crédito

## Historia de Usuario
Como oficial de crédito, quiero consultar el historial crediticio del cliente en el Bureau de Crédito para evaluar su capacidad de pago antes de aprobar el préstamo.

## Sistema: Préstamos Bancarios
**Criticidad:** Alta (decisión crediticia)  
**Regulación:** Cumplimiento normativo financiero

---

| ID | Escenario | Pre-condiciones | Pasos | Validaciones | Resultado Esperado | Datos Prueba |
|---|---|---|---|---|---|---|
| **TC-BC-001** | Path feliz - Cliente con buen historial crediticio | - API Bureau disponible<br>- Cliente existe en BD<br>- Cliente tiene historial limpio | 1. Enviar POST /api/bureau/consultar<br>2. Incluir documento válido<br>3. Verificar respuesta | - Status Code = 200<br>- score_crediticio ≥ 700<br>- Tiempo respuesta < 3s<br>- Estructura JSON válida | - Status 200<br>- score_crediticio ≥ 700<br>- deudas_activas = []<br>- estado_bureau = "APROBADO"<br>- Tiempo respuesta < 3s | ```json<br>{"tipo_documento": "CC", "numero_documento": "1023456789", "nombres": "Juan Pérez", "apellidos": "García"}``` |
| **TC-BC-002** | Cliente con deudas activas pero manejables | - API Bureau disponible<br>- Cliente existe con deudas | 1. Consultar cliente con deudas<br>2. Verificar detalle de deudas<br>3. Validar estructura response | - Status Code = 200<br>- deudas_activas es array<br>- monto_total_deudas > 0<br>- score entre 500-699 | - Status 200<br>- score_crediticio 500-699<br>- deudas_activas presente con detalle<br>- monto_total_deudas > 0<br>- estado_bureau = "REVISION_MANUAL" | ```json<br>{"tipo_documento": "CC", "numero_documento": "1098765432", "nombres": "María López", "apellidos": "Rodríguez"}``` |
| **TC-BC-003** | Cliente en lista de riesgo CIFIN | - API Bureau disponible<br>- Cliente reportado en CIFIN | 1. Consultar cliente reportado<br>2. Verificar alertas<br>3. Validar motivo rechazo | - Status Code = 200<br>- lista_cifin = true<br>- score_crediticio < 500<br>- motivo_rechazo presente | - Status 200<br>- score_crediticio < 500<br>- lista_cifin = true<br>- estado_bureau = "RECHAZADO"<br>- motivo_rechazo presente | ```json<br>{"tipo_documento": "CC", "numero_documento": "1087654321", "nombres": "Carlos Morales", "apellidos": "Díaz"}``` |
| **TC-BC-004** | Validación documento de identidad - Formato inválido | - API Bureau disponible | 1. Enviar documento con caracteres especiales<br>2. Verificar validación<br>3. Validar mensaje error | - Status Code = 422<br>- Error de validación presente<br>- Mensaje descriptivo<br>- No llama a Bureau | - Status 422<br>- Error de validación<br>- Mensaje: "Formato de documento inválido"<br>- No procesa la solicitud | ```json<br>{"tipo_documento": "CC", "numero_documento": "ABC-123@#", "nombres": "Test", "apellidos": "User"}``` |
| **TC-BC-005** | Validación documento de identidad - Longitud incorrecta | - API Bureau disponible | 1. Enviar documento muy corto (<6 dígitos)<br>2. Verificar validación<br>3. Validar response | - Status Code = 422<br>- Error longitud presente<br>- Mensaje indica rango válido | - Status 422<br>- Error de validación<br>- Mensaje detallando longitud esperada (6-15 caracteres) | ```json<br>{"tipo_documento": "CC", "numero_documento": "123", "nombres": "Test", "apellidos": "User"}``` |
| **TC-BC-006** | Validación tipo de documento no válido | - API Bureau disponible | 1. Enviar tipo de documento no permitido<br>2. Verificar validación<br>3. Revisar lista tipos válidos | - Status Code = 422<br>- Error tipo_documento<br>- Lista valores permitidos | - Status 422<br>- Error: tipo_documento debe ser CC, CE, TI, PEP<br>- Lista de tipos válidos en mensaje | ```json<br>{"tipo_documento": "XX", "numero_documento": "1023456789", "nombres": "Test", "apellidos": "User"}``` |
| **TC-BC-007** | Servicio Bureau externo caído | - API Bureau NO disponible<br>- Simular error 503 | 1. Intentar consulta<br>2. Verificar manejo de error<br>3. Validar retry logic | - Status Code = 503<br>- Mensaje error claro<br>- Log de error generado<br>- Sugerencia reintento | - Status 503<br>- Mensaje: "Servicio Bureau temporalmente no disponible"<br>- Sugerencia de reintento<br>- Sistema permanece estable | ```json<br>{"tipo_documento": "CC", "numero_documento": "1023456789", "nombres": "Juan", "apellidos": "Pérez"}``` |
| **TC-BC-008** | Timeout en consulta Bureau (>5 seg) | - API Bureau con latencia alta<br>- Configurar timeout 5s | 1. Enviar consulta<br>2. Esperar timeout<br>3. Verificar respuesta<br>4. Revisar logs | - Status Code = 504<br>- Timeout respetado (5s max)<br>- Log de timeout<br>- No bloquea sistema | - Status 504<br>- Mensaje: "Timeout en consulta Bureau"<br>- Tiempo máximo 5s respetado<br>- Log de error generado | ```json<br>{"tipo_documento": "CC", "numero_documento": "1099999999", "nombres": "Timeout", "apellidos": "Test"}``` |
| **TC-BC-009** | Respuesta inválida del Bureau | - Bureau retorna JSON malformado<br>- Simular respuesta corrupta | 1. Consultar<br>2. Bureau retorna datos inválidos<br>3. Verificar parseo<br>4. Validar error handling | - Status Code = 502<br>- Sistema no crashea<br>- Error registrado<br>- Mensaje apropiado | - Status 502<br>- Mensaje: "Error procesando respuesta del Bureau"<br>- Sistema no crashea<br>- Error registrado en logs | ```json<br>{"tipo_documento": "CC", "numero_documento": "1088888888", "nombres": "Error", "apellidos": "Response"}``` |
| **TC-BC-010** | Documento duplicado - Cliente ya consultado recientemente | - Cliente consultado hace < 24 horas<br>- Datos en caché | 1. Consultar mismo cliente<br>2. Verificar si usa caché<br>3. Validar header origen datos | - Status Code = 200<br>- Header X-Cache presente<br>- Tiempo respuesta < 500ms<br>- Datos consistentes | - Status 200<br>- Respuesta instantánea (caché)<br>- Header indicando origen caché<br>- Datos idénticos a consulta original | ```json<br>{"tipo_documento": "CC", "numero_documento": "1023456789", "nombres": "Juan Pérez", "apellidos": "García"}``` |
| **TC-BC-011** | Cliente extranjero con documento CE | - Cliente extranjero válido<br>- API Bureau soporta CE | 1. Enviar documento CE<br>2. Verificar consulta internacional<br>3. Validar campos adicionales | - Status Code = 200<br>- cliente_extranjero = true<br>- Score crediticio presente<br>- Campos internacionales | - Status 200<br>- Consulta exitosa<br>- Score crediticio ajustado<br>- Indicador cliente_extranjero = true | ```json<br>{"tipo_documento": "CE", "numero_documento": "987654321", "nombres": "John", "apellidos": "Smith"}``` |
| **TC-BC-012** | Cliente sin historial crediticio (nuevo) | - Cliente nunca ha tenido créditos<br>- Sin registro en Bureau | 1. Consultar cliente nuevo<br>2. Verificar respuesta<br>3. Validar recomendaciones | - Status Code = 200<br>- sin_historial = true<br>- score_crediticio null o 0<br>- Recomendación presente | - Status 200<br>- score_crediticio = null o 0<br>- sin_historial = true<br>- estado_bureau = "ANALISIS_MANUAL"<br>- Recomendación evaluar otros factores | ```json<br>{"tipo_documento": "CC", "numero_documento": "1011111111", "nombres": "Nuevo", "apellidos": "Cliente"}``` |
| **TC-BC-013** | Campos obligatorios faltantes | - API Bureau disponible | 1. Enviar request sin número_documento<br>2. Probar sin tipo_documento<br>3. Probar sin nombres<br>4. Validar cada caso | - Status Code = 422<br>- Detalle campos faltantes<br>- No llama a Bureau<br>- Mensaje por cada campo | - Status 422<br>- Detalle de campos faltantes<br>- Validación antes de llamar Bureau<br>- Lista completa de errores | ```json<br>{"tipo_documento": "CC"}``` (sin número_documento) |
| **TC-BC-014** | Consulta histórica - GET última consulta | - Cliente previamente consultado<br>- Registro existe en BD | 1. Realizar GET /api/bureau/{cliente_id}<br>2. Verificar datos históricos<br>3. Validar timestamp | - Status Code = 200<br>- Datos completos<br>- Timestamp válido<br>- Datos consistentes | - Status 200<br>- Datos de última consulta<br>- Timestamp de consulta<br>- Datos coinciden con consulta original | cliente_id: "1023456789" |
| **TC-BC-015** | Concurrencia - Múltiples consultas simultáneas | - API Bureau disponible<br>- Sistema bajo carga | 1. Enviar 50 consultas simultáneas<br>2. Verificar todas las respuestas<br>3. Medir performance<br>4. Revisar logs | - Todas responden (200 o error válido)<br>- Sin pérdida de datos<br>- Tiempo promedio < 3s<br>- No hay race conditions<br>- Logs íntegros | - Todas responden exitosamente<br>- Sin pérdida de datos<br>- Tiempo promedio < 3s<br>- No hay race conditions<br>- Logs correctos y ordenados | Múltiples clientes diferentes en paralelo (50 requests) |

---

## Notas de Cumplimiento Normativo

- ✅ **Ley 1266/2008 (Habeas Data)** - Consentimiento para consulta
- ✅ **Superintendencia Financiera** - Auditoría de consultas
- ✅ **Retención de logs** - Por requisitos regulatorios (mínimo 5 años)
- ✅ **Tiempo máximo de respuesta** - Para experiencia de usuario

## Métricas Clave a Monitorear

| Métrica | Objetivo |
|---------|----------|
| Tasa de éxito de consultas Bureau | >99% |
| Tiempo promedio de respuesta | <3 segundos |
| Disponibilidad del servicio | >99.5% |
| Tasa de timeouts | <0.5% |

## Prioridades de Ejecución

1. **Crítica:** TC-BC-003, TC-BC-007, TC-BC-008
2. **Alta:** TC-BC-001, TC-BC-002, TC-BC-004, TC-BC-005, TC-BC-009, TC-BC-012, TC-BC-013, TC-BC-015
3. **Media:** TC-BC-006, TC-BC-010, TC-BC-011, TC-BC-014
