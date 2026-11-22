# Riesgos de integración desde el módulo Almacén

> **Documento para compartir con el grupo.** Reúne el guion del video y los datos recopilados del proyecto Almacén, del archivo de reuniones del equipo y de los tres repositorios externos.

**Curso:** Fundamentos de Sistemas de Información (FSI 2026-B) — UNSA  
**Módulo:** Almacén  
**Video:** Riesgos de integración con otros módulos  
**Formato indicado por el equipo:** una grabación en Google Meet, subida a YouTube, con lista de asistentes y documento de conclusiones adjuntos  
**Fechas indicadas en el guion diario:** miércoles 18 al domingo 22 de noviembre de 2026  
**Entrega indicada:** domingo 22 de noviembre de 2026, 10:00 a. m. (reunión de módulo) y 12:00 m. (segundo entregable)  
**Versión HTML:** `guion_riesgos_integracion_modulos.html`

## 1. Resumen ejecutivo

El equipo está desarrollando el módulo **Almacén**. Según el guion consolidado del equipo, el camino interno del módulo permite administrar existencias y movimientos, actualizar el Kardex y preparar evidencia de PLE. Las integraciones automáticas con Ventas Físicas, Ventas Virtuales y Distribución todavía requieren contratos, credenciales, pruebas y coordinación entre equipos.

El objetivo del video es explicar esos riesgos desde Almacén, mostrar qué puede probarse sin depender de otros módulos y distinguir claramente:

- Lo que el equipo declara que ya funciona internamente.
- Lo que se observó en los repositorios compartidos.
- Lo que está documentado como propuesta de integración.
- Lo que solo puede demostrarse con datos simulados.

El caso de una orden de compra de **S/ 1,000** con dos facturas parciales de **S/ 500** viene de la solicitud del usuario. No se compartió un repositorio de Compras ni de Cuentas por Pagar; sus reglas deben validarse con esos responsables.

## 2. Equipo y reglas de participación

| Integrante | Rol | Estado del dato |
|---|---|---|
| Sebastián Riveros Valeriano | Product Owner | Confirmado en `guion completo (3).md`. |
| Jean Pierre Anco Aymara | Scrum Master | Nombre confirmado por el usuario. |
| Pari Charrez Dean Diego | Backend | Confirmado en `guion completo (3).md`. |
| Suemy Alexandra Figueroa Laruta | Frontend | Confirmado por el usuario y en el archivo fuente. |
| José María Ticona Saure | QA | Corregido por el usuario; sustituye el marcador vacío del archivo fuente. |
| Brayan Denilson Choquehuanca Bedoya | DevOps | El archivo fuente lo escribe como “Choquehuanca Bedoya, Brayan Denilson”. |

**Reglas del guion consolidado del equipo:**

- Cada participante dice su nombre y rol cada vez que interviene.
- El Product Owner abre y cierra cada reunión diaria.
- El orden diario es Product Owner → Scrum Master → Backend → Frontend → QA → DevOps.
- Las cinco reuniones cubren del miércoles 18 al domingo 22 de noviembre de 2026.
- El archivo fuente indica que las cinco partes deben quedar en una sola grabación, sin cortar entre días. Confirmar si el segmento de riesgos de integración se incorporará a esa misma grabación.
- Adjuntar lista de asistentes y conclusiones; antes de publicar en YouTube, confirmar el permiso de grabación y retirar datos reales o credenciales.

## 3. Alcance actual declarado para Almacén

La siguiente lista resume lo que el equipo afirma en `guion completo (3).md`. Debe acompañarse de evidencia visual o de pruebas antes de presentarlo como terminado.

### 3.1 Funcionalidad interna que el equipo planea demostrar

- Control de stock físico, reservado y disponible.
- Registro de entradas, salidas, transferencias y ajustes.
- Valorización por promedio ponderado y FIFO/PEPS.
- Kardex inmutable y cierres de periodo.
- Dashboard de inventario.
- Reservas manuales.
- Flujo de movimiento: borrador → confirmación → actualización de stock y Kardex.
- Una confirmación repetida no debería duplicar el movimiento.
- Para corregir un movimiento se usa un movimiento inverso; no se borra el Kardex original.
- El camino interno que se propone mostrar es: entrada, salida, saldo actualizado, Kardex y PLE.

El archivo fuente también menciona PLE 12.1 y 13.1. Hay una discrepancia interna que debe resolverse antes de grabar: en una parte afirma que la exportación PLE funciona de principio a fin; en otra, la generación de archivos y la pantalla de exportación aparecen como trabajo siguiente. Confirmar qué está implementado y qué evidencia se mostrará. La validación oficial del PLE debe diferenciarse de una exportación de prueba.

### 3.2 Brechas de integración declaradas

- Ventas del POS todavía no generan automáticamente el descargo de Almacén.
- El flujo del POS usa actualmente dos llamadas; el contrato objetivo del equipo es un endpoint único que reciba la venta y devuelva el número de Kardex.
- Se requieren credenciales para comunicación entre sistemas, sin depender de un usuario humano.
- Las reservas manuales existen, pero la reserva web con vencimiento todavía no está integrada.
- El equipo propone una reserva virtual con vencimiento de 15 minutos.
- Picking y guía de remisión no están integrados.
- La transferencia en tránsito es un contrato objetivo; la transferencia atómica actual no equivale a un despacho en tránsito.
- La autenticación de sistemas externos y los acuerdos de cada módulo deben confirmarse.

## 4. Repositorios revisados y qué se encontró

### 4.1 Proyecto Almacén (repositorio actual)

- `README.md` describe un ERP de almacén e inventarios con Django 5, Django REST Framework, PostgreSQL 16, React 18, TypeScript, Vite y Tailwind.
- `requerimientos_areas_principales_almacen.md` documenta contratos propuestos para POS, Ventas Virtuales y Distribución.
- `spec_modulo_almacen_ia.md` contiene una especificación de modelos, inventario, movimientos, Kardex y PLE.
- Los endpoints que aparecen en esos documentos son contratos propuestos; su presencia en documentación no prueba por sí sola que cada integración esté implementada en producción.

### 4.2 Ventas Físicas

Repositorio: [unsa-fsi-2026b-ventas-fisicas/ventas-fisicas](https://github.com/unsa-fsi-2026b-ventas-fisicas/ventas-fisicas)

Hallazgos del clon revisado:

- Hay un prototipo pequeño de backend y un `stock_mock.py`.
- El mock admite modos `normal`, `insuficiente` y `caido`.
- La consulta de stock de prueba responde con `StkCanDis`; el servicio caído se reporta como `503`, el stock insuficiente en una venta como `409` y un artículo desconocido como `404`.
- Existen las rutas de demostración `GET /api/stock/{codigo}/` y `GET/POST /api/ventas/`.
- La venta de prueba se almacena con sus detalles, pero no descuenta stock real de Almacén.
- El código no usa `transaction.atomic` para guardar cabecera y detalles; hay validaciones incompletas.
- El estado `CONFIRMADA` del prototipo no significa que el pago, comprobante o movimiento real de stock estén confirmados.
- El frontend está desconectado del backend y su botón prepara una vista previa.
- El README principal del repo describe una estructura inicial, mientras el README de backend y el código contienen un prototipo. Conviene aclarar esta diferencia al explicar el estado.
- El README de backend apunta a `docs/INTEGRACION_TRIBU_INGRESOS.md`; ese archivo no apareció en el clon revisado.

### 4.3 Ventas Virtuales

Repositorio: [unsa-fsi-2026b-ventas-virtuales/ventas-virtuales](https://github.com/unsa-fsi-2026b-ventas-virtuales/ventas-virtuales)

Hallazgos del clon revisado:

- El módulo administra pedidos virtuales, sus detalles y el estado del pedido; no debe duplicar inventario, pagos, comprobantes o distribución.
- Sus documentos listan dependencias con Almacén, Ventas Físicas, Clientes, Caja de Ingresos, Comprobantes, Distribución y la Tribu Financiera.
- El flujo propuesto consulta artículos/disponibilidad en Almacén, registra el pedido, recibe confirmación de pago de Caja, coordina con Comprobantes y envía pedido/dirección a Distribución.
- El documento de arquitectura propone estados como `REGISTRADO`, `PAGADO`, `EN_PREPARACION`, `EN_DESPACHO`, `ENTREGADO` y `ANULADO`; los estados son una propuesta, no un contrato confirmado.
- Los documentos dejan pendientes el dueño de los datos de clientes y artículos, el método de consulta de disponibilidad, quién confirma pagos, el formato, los identificadores comunes y el orden final de pago/comprobante/despacho.
- El backend del clon contiene solo un README; el flujo no se pudo verificar como integración ejecutable.
- El guion del equipo de Almacén dice que la reserva de 15 minutos y el descargo al confirmar el pago ya fueron decididos. Deben confirmarse con Ventas Virtuales, cuyos documentos aún dejan parte del contrato pendiente.

### 4.4 Distribución

Repositorio: [santiagopalma12/erp-modulo-distribucion](https://github.com/santiagopalma12/erp-modulo-distribucion)

Hallazgos del clon revisado:

- El clon contiene únicamente un README; no se encontró código fuente del módulo.
- El alcance descrito es planificar, programar, monitorear y liquidar entregas desde órdenes de venta confirmadas, además de controlar traslados entre almacenes.
- El flujo inicial propuesto es crear una orden de despacho y una guía preliminar, consultar programación y estados en ruta, y registrar entrega conforme o incidencia.
- Se propone una GRE conforme a SUNAT; tecnologías sugeridas en el README: FastAPI, PostgreSQL, Docker, React/TypeScript, pytest y HTTPX.
- La transferencia atómica de Almacén puede servir como demostración de un movimiento entre almacenes, pero no demuestra una transferencia en tránsito ni el picking o la GRE de Distribución.

### 4.5 Compras y Cuentas por Pagar

- No se proporcionaron repositorios de Compras ni de Cuentas por Pagar.
- Las reglas de factura parcial, saldo, rechazo de exceso y cierre de orden se tratan aquí como escenario de negocio propuesto por el usuario.
- No afirmar que existe ya una tabla, API o flujo real de Compras/Cuentas por Pagar en los repos revisados.

## 5. Contratos de Almacén documentados como propuesta

Los siguientes endpoints vienen de `requerimientos_areas_principales_almacen.md`. Son referencias para coordinar; se debe verificar su estado real y acordarlos con cada módulo.

| Módulo | Contrato propuesto en documentación | Punto a validar |
|---|---|---|
| Ventas Físicas / POS | `GET /api/v1/stock/consulta-pos/` para disponibilidad; `POST /api/v1/movimientos/descargo-venta/` para registrar salida. | El descargo debe tener una clave de idempotencia. El equipo señala que hoy usa dos llamadas y quiere un único endpoint; acordar respuesta y número de Kardex. |
| Ventas Virtuales | `POST /api/v1/stock/reservar/`, `POST /api/v1/stock/confirmar-reserva/` y `POST /api/v1/stock/liberar-reserva/`. | Confirmar TTL de 15 minutos, identificador del carrito, confirmación de pago, liberación por abandono/rechazo y momento exacto del descargo. |
| Distribución | `POST /api/v1/distribucion/solicitud-picking/`, `POST /api/v1/movimientos/generar-guia-remision/` y `POST /api/v1/movimientos/confirmar-transferencia/`. | Acordar datos de picking, ubicación/peso, quién emite la guía, transportista, estados de tránsito, entrega e incidencias. |

## 6. Riesgos preliminares

La probabilidad e impacto son una primera estimación para conversar; el equipo debe confirmarlos.

| Riesgo | Probabilidad / impacto | Consecuencia | Mitigación propuesta | Responsable inicial |
|---|---|---|---|---|
| Contratos, rutas o formatos distintos entre módulos | Alta / Alta | Datos rechazados o estados que no coinciden. | Matriz de integración, identificadores comunes, ejemplos JSON y versionado de contrato. | Backend + DevOps + representantes de los módulos |
| Doble descargo por reintento del POS | Media / Alta | Stock descontado dos veces y Kardex inconsistente. | Clave de idempotencia, comprobación de operación duplicada y prueba de reintento. | Backend + Ventas Físicas + QA |
| POS puede consultar stock simulado y parecer integrado | Alta / Alta | La venta se confirma sin salida real en Almacén. | Etiquetar el mock, separar confirmación de venta y descargo real, y no presentar el mock como integración. | Product Owner + Backend + QA |
| Reserva web no expira o no se libera | Media / Alta | Stock retenido o sobreventa. | Acordar TTL, liberación por rechazo/abandono, reserva confirmada y pruebas de expiración. | Product Owner + Backend + Ventas Virtuales |
| Pago y descargo ocurren en orden distinto | Media / Alta | Pedido pagado sin stock o stock descontado sin pago. | Acordar evento de pago, reglas de confirmación y respuesta ante falla/reintento. | Product Owner + Backend + Caja + Almacén |
| Faltan picking, GRE y estado de tránsito | Alta / Alta | El pedido no puede seguirse hasta la entrega. | Definir contrato con Distribución y marcar claramente la transferencia atómica como simulación. | Backend + DevOps + Distribución |
| Datos o permisos de escritura mal asignados | Media / Alta | Cambios directos o inconsistentes entre bases de datos. | Cada módulo conserva su dato; los cambios se solicitan por API/evento acordado, no por escritura directa en tablas ajenas. | DevOps + Backend |
| Facturas parciales exceden la orden o se duplican | Media / Alta | Pago/proveedor y estado de orden incorrectos. | Acumular facturas por referencia, validar el saldo, detectar duplicados y definir una excepción aprobada. | Product Owner + Compras + Cuentas por Pagar |
| Dashboard muestra un único “Pendiente” | Media / Media | No se sabe si falta recibir, facturar, pagar o despachar. | Estados específicos y definiciones de métricas; distinguirlos del tablero de tareas. | Product Owner + Frontend |
| Otro módulo no llega a tiempo para probar | Alta / Alta | QA queda bloqueado o se confunde mock con E2E. | Fixtures/mocks con contrato esperado, evidencia etiquetada como simulada y posterior prueba de contrato/E2E. | Scrum Master + DevOps + QA |
| Se presenta PLE como terminado sin evidencia consistente | Media / Media | El video promete algo no comprobado. | Revisar exportación, pantalla y validación; mostrar solo lo demostrado y explicar límites. | Product Owner + Backend + QA |
| No hay credenciales entre sistemas | Media / Alta | Las llamadas requieren usuario humano o no pueden autenticarse. | Definir credencial de servicio, permisos mínimos, rotación y configuración segura. | DevOps + Backend |

## 7. Caso de Compras/Cuentas por Pagar: orden de S/ 1,000

### 7.1 Regla propuesta para validar

1. Compras emite una orden por S/ 1,000.
2. Cuentas por Pagar puede registrar una factura parcial de S/ 500; el saldo por facturar sería S/ 500.
3. Una segunda factura de S/ 500 completa el monto facturado de S/ 1,000.
4. Una factura adicional que supere el total debe rechazarse o ir a una excepción aprobada.
5. La misma factura no debe contarse dos veces por reintento o duplicado.
6. La orden no se considera cerrada solo porque está facturada. Según el escenario propuesto, debe estar completamente recibida y totalmente pagada.
7. Registrar el cierre y su historial en el módulo dueño de la orden; no inferirlo a partir de un indicador aislado de otro módulo.
8. Validar si el monto incluye IGV, cómo se procesan ajustes/notas de crédito y cuál es el flujo de anulaciones.

### 7.2 Datos de simulación

Esta tabla es un ejemplo para QA, no un modelo o contrato aprobado.

| Caso | Total orden | Total facturado | Total pagado | Recepción | Resultado esperado |
|---|---:|---:|---:|---|---|
| OC-001 inicial | S/ 1,000 | S/ 0 | S/ 0 | Sin recibir | Orden abierta; saldo facturable S/ 1,000. |
| Factura 1 | S/ 1,000 | S/ 500 | S/ 0 | Sin recibir | Facturación parcial; saldo S/ 500. |
| Factura 2 | S/ 1,000 | S/ 1,000 | S/ 0 | Sin recibir | Facturación completa, pero orden todavía no cerrada. |
| Pago parcial | S/ 1,000 | S/ 1,000 | S/ 500 | Parcial o no recibida | Indicar saldo de pago y recepción por separado. |
| Recibida, no pagada | S/ 1,000 | S/ 1,000 | S/ 0 | Completa | No cerrar: falta el pago. |
| Pagada, no recibida | S/ 1,000 | S/ 1,000 | S/ 1,000 | Pendiente | No cerrar: falta la recepción. |
| Todo completo | S/ 1,000 | S/ 1,000 | S/ 1,000 | Completa | Cerrar orden, si Compras/CxP aprueban esta regla. |
| Factura adicional | S/ 1,000 | Más de S/ 1,000 | Cualquiera | Cualquiera | Bloquear o enviar a revisión según política aprobada. |
| Factura repetida | S/ 1,000 | La referencia no se suma otra vez | Cualquiera | Cualquiera | Detectar duplicado y no volver a aplicar su importe. |

### 7.3 Dashboard de Compras

Ejemplo proporcionado: **100 órdenes emitidas, 10 anuladas, 80 entregadas y 70 pagadas al proveedor**.

- Definir la fórmula, periodo, fuente y dueño de cada indicador.
- No sumar esas cifras como si fueran categorías excluyentes: una orden entregada también puede estar pagada.
- No usar solo “Pendiente”; indicar “pendiente de recepción”, “pendiente de factura”, “pendiente de pago” o “pendiente de despacho”.
- No confundir el estado del tablero de desarrollo (`Pendiente → En proceso → En revisión → Terminado`) con el estado de negocio de una orden.

## 8. Simulaciones de integración para la demostración

### 8.1 Ventas Físicas

Datos propuestos por el equipo: caja `CAJA-001`, comprobante `F001-00000001`, producto `ART001` con stock y clave `VENTA-POS-001`.

1. Ejecutar la consulta/venta con stock normal.
2. Repetir con stock insuficiente y mostrar el rechazo.
3. Simular que Almacén no está disponible.
4. Repetir la misma operación para revisar que no se duplique el descargo.
5. Mostrar las llamadas actuales y explicar que el endpoint único con número de Kardex es el contrato objetivo.

En el clon de Ventas Físicas, `X-Mock-Stock-Mode` permite `normal`, `insuficiente` y `caido`. El código del mock no modifica stock real. Aclarar esto en voz y en pantalla.

### 8.2 Ventas Virtuales

1. Crear una reserva manual de prueba con vencimiento de 15 minutos.
2. Simular pago aprobado y confirmar la reserva.
3. Simular pago rechazado o carrito abandonado y liberar la reserva.
4. Mostrar el vencimiento de la reserva.
5. Aclarar que el contrato y la integración real se deben confirmar con Ventas Virtuales.

### 8.3 Distribución

1. Simular la transferencia atómica entre dos almacenes como evidencia del flujo interno de Almacén.
2. Explicar que esto no demuestra picking, emisión de GRE ni tránsito de un despacho.
3. Mostrar esos elementos como brechas/contratos objetivo, no como funciones ya listas.

### 8.4 Compras/Cuentas por Pagar

Ejecutar los casos de la tabla `OC-001`: facturas de S/ 500 + S/ 500, exceso, duplicado, pago parcial, recepción parcial y cierre solo tras completar recepción y pago. Si no hay módulo real, usar datos simulados y marcar la evidencia como tal.

### 8.5 Regla de evidencia

Para cada riesgo se deja: **simulación → caso QA → resultado esperado/obtenido → evidencia en el video**. La evidencia de un mock no se presenta como prueba de extremo a extremo.

## 9. Matriz de integración para completar en la reunión

| Módulo origen | Módulo destino | Datos | Lectura/escritura acordada | Dueño del dato | Contrato / fallback |
|---|---|---|---|---|---|
| Ventas Físicas | Almacén | Caja, comprobante, SKU, cantidades, clave de idempotencia | Consulta de disponibilidad y solicitud de descargo | Almacén mantiene stock; Ventas Físicas mantiene su venta | Confirmar endpoint único, credenciales y respuesta de Kardex |
| Ventas Virtuales | Almacén | Carrito, artículo, cantidad, reserva y pago | Consultar/reservar/confirmar/liberar según contrato | Almacén mantiene stock; Ventas Virtuales mantiene el pedido | Mock de reserva con TTL; validar con ambos equipos |
| Almacén | Distribución | Solicitud de picking, productos, cantidades, ubicación/peso | Solicitar picking y consultar resultado | Almacén mantiene stock; Distribución mantiene despacho | Simular transferencia; acordar picking, GRE y estados |
| Compras | Cuentas por Pagar / Almacén | Orden, líneas, recepción | Por definir con sus responsables | No confirmado en repos revisados | Validar repos, IDs y estados |
| Cuentas por Pagar | Compras | Facturas, importes, pagos y referencias de orden | Por definir con sus responsables | No confirmado en repos revisados | Escenario S/ 1,000: validar facturas parciales y cierre |

**Principio recomendado:** cada módulo conserva su propio dato. La matriz registra qué otro módulo puede consultar y qué operación puede solicitar; evitar escritura directa sobre la base de datos de otro equipo.

## 10. Notas de DevOps y ambiente mencionadas por el equipo

Estos puntos aparecen en el guion diario; verificarlos en configuración/CI antes de presentarlos como entregados:

- Backend Django en puerto `8001`, frontend React/Vite en `5174` y PostgreSQL propuesto en `5434`.
- Dockerfiles y `docker-compose` de desarrollo; esperar a PostgreSQL, aplicar migraciones y cargar datos demo/SUNAT.
- Resolver CORS entre `5174` y `8001`.
- CI propuesto: `ruff`, `makemigrations --check`, pytest sobre PostgreSQL y compilación de imágenes Docker.
- Entorno de producción mencionado: Gunicorn para Django, Nginx para frontend/proxy y endpoint `/health/`.
- Confirmar que el prefijo `/api/v1/` coincida con Swagger.
- No mostrar ni subir `.env`, credenciales de servicio, contraseñas o datos reales.

## 11. Temas que deben cerrarse antes de grabar

| Tema | Pregunta / validación | Responsable sugerido |
|---|---|---|
| Participación del Scrum Master | Confirmar asistencia y usar el nombre Jean Pierre Anco Aymara en cada intervención. | Scrum Master / Product Owner |
| POS | ¿Qué almacén corresponde a cada caja? ¿Cuándo se descuenta? ¿Un endpoint o dos? ¿Quién crea la clave de idempotencia? | PO + Backend + Ventas Físicas |
| Autenticación | ¿Qué credenciales de sistema se usan y con qué permisos? | DevOps + Backend |
| Ventas Virtuales | Confirmar TTL 15 min, ID de carrito, pago aprobado, liberación y regla de almacén que despacha. | PO + Backend + Ventas Virtuales |
| Distribución | Confirmar picking, hoja, peso/dimensiones, GRE, transportista, vehículo, conductor e incidencias. | Backend + DevOps + Distribución |
| Transferencia | Confirmar estado en tránsito y distinguirlo de la transferencia atómica actual. | PO + Backend + Distribución |
| Compras/CxP | Confirmar facturas parciales, impuestos, excedentes, pagos parciales, anulaciones y cierre tras recepción/pago. | PO + Compras + Cuentas por Pagar |
| Dashboard | Definir conteos, fuentes, periodos y estados de negocio. | PO + Frontend |
| PLE | Aclarar qué exportación funciona y qué validación oficial falta. | Backend + QA + PO |
| Video/entrega | Confirmar si el segmento de riesgos va dentro de la toma única del 18–22 de noviembre y quién publica el enlace. | Scrum Master + PO |

## 12. Guion del segmento “Riesgos de integración”

**Duración sugerida del segmento:** 8–10 minutos.  
**Regla:** en cada intervención, la persona dice su nombre completo y rol.  
**Nota:** el nombre confirmado del Scrum Master es Jean Pierre Anco Aymara.

### Escena 1 — Inicio y objetivo

**Sebastián Riveros Valeriano — Product Owner**

> Soy Sebastián Riveros Valeriano, Product Owner del módulo Almacén. En este video revisaremos los riesgos de conectarnos con Ventas Físicas, Ventas Virtuales y Distribución, y un caso de Compras con Cuentas por Pagar. Queremos decir con claridad qué funciona hoy y qué falta acordar.

**Jean Pierre Anco Aymara — Scrum Master**

> Soy Jean Pierre Anco Aymara, Scrum Master de Almacén. Voy a ordenar la conversación y anotar acuerdos, responsables y bloqueos. Cada vez que hablemos diremos nuestro nombre y rol.

### Escena 2 — Qué hace Almacén por sí solo

**Sebastián Riveros Valeriano — Product Owner**

> Soy Sebastián Riveros Valeriano, Product Owner de Almacén. Según el avance del equipo, podemos demostrar entradas y salidas, stock físico, reservado y disponible, transferencias, ajustes y el Kardex. También tenemos reservas manuales, cierres y valorización por promedio ponderado y FIFO. Vamos a mostrar el flujo interno y a separar eso de las conexiones externas que aún son brechas.

**Pari Charrez Dean Diego — Backend**

> Soy Pari Charrez Dean Diego, Backend de Almacén. Un movimiento en borrador no cambia el stock. Al confirmarlo, validamos la cantidad y registramos el cambio en el Kardex. Si hay que corregir un movimiento, se registra el movimiento inverso; no se borra el historial original.

**Demostración sugerida:** registrar una entrada, confirmar una salida, revisar el saldo y el Kardex. Mostrar PLE solo con evidencia disponible y aclarar cualquier validación pendiente.

### Escena 3 — Riesgo con Ventas Físicas (POS)

**Pari Charrez Dean Diego — Backend**

> Soy Pari Charrez Dean Diego, Backend de Almacén. El POS debe indicar su caja, comprobante, productos, cantidades y una clave única para que un reintento no descuente el stock dos veces. El objetivo es recibir la venta en una sola operación y devolver su número de Kardex. Mientras tanto, mostraremos las llamadas actuales como una simulación y explicaremos la brecha.

**José María Ticona Saure — QA**

> Soy José María Ticona Saure, QA de Almacén. Probaré una venta con stock suficiente, otra con stock insuficiente, una llamada repetida y el caso en que Almacén no responde. La prueba debe mostrar un mensaje claro y no afirmar que el stock cambió si solo usamos datos simulados.

**Datos de demostración:** `CAJA-001`, comprobante `F001-00000001`, producto `ART001` y clave de prueba `VENTA-POS-001`.

### Escena 4 — Riesgo con Ventas Virtuales

**Sebastián Riveros Valeriano — Product Owner**

> Soy Sebastián Riveros Valeriano, Product Owner de Almacén. El equipo propone reservar el stock de una compra web por 15 minutos y descontarlo cuando Caja confirme el pago. Si el cliente abandona o el pago falla, hay que liberar la reserva. Confirmaremos estas reglas con Ventas Virtuales antes de tratarlas como una integración lista.

**Brayan Denilson Choquehuanca Bedoya — DevOps**

> Soy Brayan Denilson Choquehuanca Bedoya, DevOps de Almacén. El documento de Almacén describe endpoints de reservar, confirmar y liberar, pero Ventas Virtuales todavía deja pendientes el formato y los identificadores. Necesitamos acordar un contrato común y probar también el vencimiento de la reserva.

### Escena 5 — Riesgo con Distribución

**Pari Charrez Dean Diego — Backend**

> Soy Pari Charrez Dean Diego, Backend de Almacén. Para preparar un pedido necesitamos acordar qué datos lleva la solicitud de picking, cómo se identifican los productos y qué información de peso y ubicación debe recibir Distribución.

**Brayan Denilson Choquehuanca Bedoya — DevOps**

> Soy Brayan Denilson Choquehuanca Bedoya, DevOps de Almacén. Podemos mostrar una transferencia atómica entre almacenes como simulación, pero no la presentaremos como una entrega en tránsito. Picking, guía de remisión y estados de despacho siguen siendo acuerdos pendientes.

### Escena 6 — Orden, facturas parciales y dashboard

**Sebastián Riveros Valeriano — Product Owner**

> Soy Sebastián Riveros Valeriano, Product Owner de Almacén. El ejemplo para validar con Compras y Cuentas por Pagar es una orden de S/ 1,000: primero llega una factura de S/ 500 y después otra de S/ 500. Al alcanzar S/ 1,000, no debe aceptarse otra factura sin una excepción aprobada. Como regla propuesta, la orden termina cuando está completamente recibida y pagada.

**Suemy Alexandra Figueroa Laruta — Frontend**

> Soy Suemy Alexandra Figueroa Laruta, Frontend de Almacén. En el dashboard evitaría un solo estado “Pendiente”. Mostraría si falta recibir, facturar, pagar o despachar. Los números 100 emitidas, 10 anuladas, 80 entregadas y 70 pagadas necesitan reglas propias y pueden referirse a las mismas órdenes.

**José María Ticona Saure — QA**

> Soy José María Ticona Saure, QA de Almacén. Probaré las dos facturas de S/ 500, una factura duplicada, una factura que supera el total y los casos de orden pagada sin entrega y entregada sin pago. La orden solo se marca completa cuando se cumpla la regla acordada.

### Escena 7 — Pruebas simuladas y contingencia

**José María Ticona Saure — QA**

> Soy José María Ticona Saure, QA de Almacén. Si otro módulo se retrasa, usaré respuestas simuladas con datos de prueba. Cada simulación tendrá su caso, resultado esperado y evidencia en el video. Cuando el servicio real esté listo, repetiremos la prueba de integración.

**Jean Pierre Anco Aymara — Scrum Master**

> Soy Jean Pierre Anco Aymara, Scrum Master de Almacén. Si una dependencia bloquea el trabajo, registraré el módulo, la persona responsable y la fecha de seguimiento. La simulación nos permite avanzar, pero no la llamaremos conexión real.

### Escena 8 — Acuerdos y cierre

**Brayan Denilson Choquehuanca Bedoya — DevOps**

> Soy Brayan Denilson Choquehuanca Bedoya, DevOps de Almacén. Dejaré una matriz con quién envía, quién recibe, qué se puede consultar, qué cambios se solicitan y qué pasa si el servicio falla. No daremos escritura directa a la base de datos de otro módulo.

**Jean Pierre Anco Aymara — Scrum Master**

> Soy Jean Pierre Anco Aymara, Scrum Master de Almacén. Dejaré en el acta las decisiones, las preguntas pendientes y los responsables. Antes de subir el video a YouTube revisaremos que solo muestre datos de prueba y que cada persona haya dicho su nombre y rol.

**Sebastián Riveros Valeriano — Product Owner**

> Soy Sebastián Riveros Valeriano, Product Owner de Almacén. Mostraremos el flujo interno que sí podemos demostrar y explicaremos con honestidad qué integraciones están simuladas, propuestas o pendientes. Gracias a todos; con esto cerramos.

## 13. Anexo para el documento de conclusiones

1. Contexto del módulo Almacén, curso FSI 2026-B y fechas de reunión.
2. Camino interno demostrado: entrada, salida, transferencia, anulación con movimiento inverso, reserva manual, Kardex y evidencia PLE disponible.
3. Integración simulada con Ventas Físicas, Ventas Virtuales y Distribución, marcando qué no es integración real.
4. Matriz de riesgos por módulo con probabilidad, impacto, mitigación y responsable.
5. Decisiones del equipo: reserva de 15 minutos, descargo al confirmar pago, prevención de sobreventa, transferencia en tránsito y tratamiento de devolución.
6. Brechas como contrato objetivo: endpoint único de descargo, credenciales entre sistemas, picking, GRE, transferencia en tránsito y validación oficial del PLE.
7. Caso Compras/Cuentas por Pagar de S/ 1,000, marcado como pendiente de validar con esos módulos.
8. Acuerdos, responsables, bloqueos y evidencia de cada simulación.

## 14. Puntos que requieren reconciliación

- **PLE:** el documento fuente afirma tanto que la exportación funciona como que la generación/pantalla sigue pendiente. Confirmar qué se puede demostrar.
- **POS:** el guion del equipo indica que el flujo actual usa dos llamadas y que se busca un endpoint único. Las especificaciones documentan rutas de consulta y descargo; confirmar el contrato final.
- **Ventas Virtuales:** la reserva de 15 minutos aparece como decisión del equipo de Almacén, pero el repo de Ventas Virtuales aún marca el mecanismo y los datos como pendientes de acuerdo.
- **Distribución:** una transferencia atómica de inventario no equivale a picking, guía de remisión o despacho en tránsito.
- **Mock de Ventas Físicas:** la consulta de stock simulada no modifica el inventario real; el estado `CONFIRMADA` de su prototipo no prueba el pago o el descargo.
- **Compras/Cuentas por Pagar:** no se revisó su código ni su modelo; validar nombres de estados, reglas de importe, impuestos, referencias y cierre.
- **DevOps:** puertos `8001`, `5174`, `5434`, CI con Ruff/pytest, Docker de producción, Gunicorn/Nginx y `/health/` se mencionan en el guion diario. Verificar los archivos y evidencias reales antes de declararlos terminados.
- **Scrum Master:** nombre confirmado como Jean Pierre Anco Aymara.

## 15. Referencias y repositorios

### Archivos del proyecto Almacén

- `README.md`
- `requerimientos_areas_principales_almacen.md`
- `spec_modulo_almacen_ia.md`
- `guion completo (3).md`

### Repositorios externos revisados

- Ventas Físicas: <https://github.com/unsa-fsi-2026b-ventas-fisicas/ventas-fisicas>
  - `README.md`, `backend/README.md`, `backend/ventas/views.py`, `backend/ventas/stock_mock.py`, `backend/ventas/models.py`, `backend/ventas/tests.py`, `frontend/README.md`.
- Ventas Virtuales: <https://github.com/unsa-fsi-2026b-ventas-virtuales/ventas-virtuales>
  - `README.md`, `docs/alcance.md`, `docs/arquitectura.md`, `docs/integracion.md`, `docs/requisitos.md`, `docs/roles.md`.
- Distribución: <https://github.com/santiagopalma12/erp-modulo-distribucion>
  - `README.md`.

## 16. Detalle de los contratos y datos que cada integración necesita

Estos son los datos que aparecen en la documentación y en el guion del equipo. Sirven para conversar y preparar mocks; el contrato final debe ser aprobado por los módulos involucrados.

### 16.1 Ventas Físicas / POS → Almacén

**Datos que el POS debe identificar o enviar:**

- Empresa y almacén correspondiente a la caja.
- Identificador de caja, como `CAJA-001`.
- Comprobante y serie, por ejemplo `F001-00000001`.
- Datos/referencia del cliente, si aplica.
- Productos/SKU, cantidades y lote/serie cuando corresponda.
- Clave de idempotencia, por ejemplo `VENTA-POS-001`, para impedir un segundo descargo si el POS reintenta.
- Momento exacto en que se descuenta el stock y tratamiento de anulaciones o devoluciones.

**Propuesta del proyecto Almacén:** consultar disponibilidad con `GET /api/v1/stock/consulta-pos/`; registrar el descargo con `POST /api/v1/movimientos/descargo-venta/` y `Idempotency-Key`. El guion diario dice que hoy el flujo se hace con dos llamadas y que el objetivo es una sola operación que retorne el número de Kardex. Confirmar si la nueva ruta sustituye ambas llamadas y qué respuesta devolverá.

**Mock externo observado:** el prototipo de Ventas Físicas consulta `GET /api/stock/{codigo}/`; su catálogo de ejemplo contiene `ART001` (Teclado, 10 unidades) y `ART002` (Mouse, 5 unidades). El modo `insuficiente` reduce la disponibilidad de `ART001` a 1; `caido` simula indisponibilidad de Almacén. Este mock no registra movimientos reales en el módulo Almacén.

### 16.2 Ventas Virtuales ↔ Almacén

**Datos/decisiones a coordinar:**

- Identificador único del carrito/pedido.
- Almacén origen que atenderá la reserva y regla para elegirlo.
- Producto, cantidad, unidad y disponibilidad.
- Duración de la reserva: 15 minutos según el guion del equipo.
- Evento/confirmación de pago aprobado y momento del descargo.
- Liberación por abandono, vencimiento o pago rechazado.
- Identificador compartido para confirmar, liberar o consultar una reserva.
- Comportamiento ante una notificación repetida o tardía.

**Propuesta del proyecto Almacén:** `POST /api/v1/stock/reservar/`, `POST /api/v1/stock/confirmar-reserva/` y `POST /api/v1/stock/liberar-reserva/`. La documentación de Ventas Virtuales todavía deja algunos contratos pendientes; validar que los dos repositorios usen los mismos nombres, identificadores y reglas.

### 16.3 Almacén ↔ Distribución

**Datos que el equipo debe acordar:**

- Identificador de orden de despacho y de la orden de venta que la originó.
- Almacén de origen, destino, prioridad y fecha programada.
- Producto/SKU, cantidad, unidad, lote y ubicación (pasillo/rack/nivel).
- Peso y dimensiones por producto o bulto.
- Formato de la hoja de picking.
- Quién genera la GRE y quién envía datos del transportista, vehículo, conductor, punto de partida y destino.
- Estados de preparación, recojo, tránsito, entrega conforme e incidencia.
- Cómo se modela una transferencia en tránsito y qué acción confirma su recepción.

**Propuesta del proyecto Almacén:** `POST /api/v1/distribucion/solicitud-picking/`, `POST /api/v1/movimientos/generar-guia-remision/` y `POST /api/v1/movimientos/confirmar-transferencia/`. El README de Distribución plantea despachos y entregas, pero el código no está en el clon revisado. Una transferencia atómica entre almacenes es solo una demostración del flujo interno y no un despacho real.

### 16.4 Compras / Cuentas por Pagar ↔ Almacén

Los repositorios de estos módulos no fueron compartidos. Para el ejemplo de S/ 1,000, confirmar como mínimo:

- Identificador y versión de la orden de compra.
- Si el total de la orden incluye IGV, descuentos, flete u otros conceptos.
- Referencia única de cada factura y regla para factura parcial, nota de crédito, anulación y factura duplicada.
- Quién registra facturas y pagos y quién mantiene los acumulados/saldos.
- Qué evento indica recepción parcial o completa de mercadería.
- Cuándo la orden se puede cerrar: regla propuesta en este documento = recepción completa y pago completo.
- Cómo se avisa a Almacén para preparar/confirmar la recepción.

No asumir rutas, tablas o permisos para Compras/Cuentas por Pagar sin revisar sus contratos y repositorios.

## 17. Resumen del cronograma de trabajo del guion diario

Este resumen conserva el contexto de `guion completo (3).md`; no reemplaza ese guion de dailies.

| Día | Fecha | Tema declarado para la reunión |
|---|---|---|
| Día 1 | Miércoles 18/11/2026 | Presentar alcance interno de Almacén, preparar ambiente y confirmar criterios de prueba. |
| Día 2 | Jueves 19/11/2026 | Revisar movimientos borrador/confirmado, productos, consulta de stock, POS y credenciales. |
| Día 3 | Viernes 20/11/2026 | Identificar riesgos de POS, Ventas Virtuales y Distribución; definir casos de integración simulada. |
| Día 4 | Sábado 21/11/2026 | Ejecutar simulaciones, reunir evidencia y revisar matriz de riesgos. |
| Día 5 | Domingo 22/11/2026 | Ensayar video, cerrar conclusiones y preparar entrega. |

**Orden por reunión diaria:** Product Owner → Scrum Master → Backend → Frontend → QA → DevOps. El PO abre y cierra cada día. El video original pide que cada persona diga su nombre y rol cada vez que interviene y que la grabación de los cinco días no se corte.

**Demostraciones visuales previstas en el guion del equipo:**

- POS: usar el asistente de movimientos y los datos `CAJA-001`, `F001-00000001`, `ART001` y `VENTA-POS-001`; mostrar las llamadas actuales y explicar el endpoint único objetivo.
- Ventas Virtuales: mostrar la pantalla/reserva manual con expiración de 15 minutos; no presentarla como reserva web integrada.
- Distribución: mostrar la transferencia atómica entre almacenes y aclarar que el estado en tránsito, picking y GRE son contratos objetivo.
- Camino interno: entrada, salida, transferencia, anulación mediante movimiento inverso, reserva manual, Kardex y evidencia PLE disponible.

**Decisiones de negocio anotadas por el equipo, pendientes de evidencia/acuerdo con las contrapartes:**

- Reserva web por 15 minutos.
- Descargo después de confirmar el pago.
- Prevenir sobreventa y no duplicar una operación repetida.
- Representar transferencia en tránsito por separado de la transferencia atómica.
- En devoluciones, reingresar al stock disponible solo si el producto está apto para venta; los productos defectuosos necesitan el flujo de merma acordado.

## Recordatorio final

Para cada riesgo: **simulación → caso de QA → resultado esperado/obtenido → evidencia en el video**. Separar siempre una integración implementada, una integración propuesta y una prueba simulada. Usar el nombre confirmado del Scrum Master, Jean Pierre Anco Aymara, y validar con los responsables de cada módulo antes de grabar.
