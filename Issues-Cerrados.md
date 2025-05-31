# Issues Cerrados - Servicio Facturador

## #55: Actualización de Dependencias y Optimización del Procesamiento de Facturas
**Creado:** 2025-05-31T17:32:44+00:00
**Cerrado:** 2025-05-31T17:33:36+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement, dependencies

Closes #54

## Descripción

Se han realizado cambios significativos en el servicio, incluyendo actualizaciones de dependencias y optimizaciones en el procesamiento de facturas pendientes.

## Cambios Verificables

### Actualizaciones de Dependencias
- Spring Cloud actualizado de 2024.0.1 a 2025.0.0
- OpenAPI actualizado de 2.8.6 a 2.8.8
- Kotlin actualizado de 2.1.20 a 2.1.21

### Optimizaciones en el Procesamiento
- Reducción del lote de procesamiento de facturas pendientes
- Ajuste en la frecuencia de procesamiento
- Mejoras en el sistema de logging

### Cambios en la Documentación
- Actualización del CHANGELOG.md con los nuevos cambios
- Actualización de las versiones en el README.md

## Commits Relacionados
- [e728628](https://github.com/UM-services/UM.tesoreria.facturador-service/commit/e728628): feat(facturador): optimización del procesamiento de facturas pendientes
- [a979147](https://github.com/UM-services/UM.tesoreria.facturador-service/commit/a979147): feat: migración de RabbitMQ a comunicación síncrona y mejora en procesamiento de facturas

## Notas
- Los cambios incluyen actualizaciones de dependencias que podrían requerir pruebas adicionales.
- La optimización del procesamiento de facturas pendientes podría afectar el rendimiento del sistema.
- Se recomienda revisar la documentación actualizada para conocer los detalles específicos de los cambios.

## Información No Verificable
- No se puede determinar el impacto exacto en el rendimiento del sistema.
- No se puede verificar si hay cambios adicionales en la configuración.
- No se puede determinar si hay cambios en los requisitos del sistema. 

---

## #54: Actualización de Dependencias y Optimización del Procesamiento de Facturas
**Creado:** 2025-05-31T17:11:01+00:00
**Cerrado:** 2025-05-31T17:33:38+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement, dependencies

## Descripción

Se han realizado cambios significativos en el servicio, incluyendo actualizaciones de dependencias y optimizaciones en el procesamiento de facturas pendientes.

## Cambios Verificables

### Actualizaciones de Dependencias
- Spring Cloud actualizado de 2024.0.1 a 2025.0.0
- OpenAPI actualizado de 2.8.6 a 2.8.8
- Kotlin actualizado de 2.1.20 a 2.1.21

### Optimizaciones en el Procesamiento
- Reducción del lote de procesamiento de facturas pendientes
- Ajuste en la frecuencia de procesamiento
- Mejoras en el sistema de logging

### Cambios en la Documentación
- Actualización del CHANGELOG.md con los nuevos cambios
- Actualización de las versiones en el README.md

## Commits Relacionados
- [e728628](https://github.com/UM-services/UM.tesoreria.facturador-service/commit/e728628): feat(facturador): optimización del procesamiento de facturas pendientes
- [a979147](https://github.com/UM-services/UM.tesoreria.facturador-service/commit/a979147): feat: migración de RabbitMQ a comunicación síncrona y mejora en procesamiento de facturas

## Notas
- Los cambios incluyen actualizaciones de dependencias que podrían requerir pruebas adicionales.
- La optimización del procesamiento de facturas pendientes podría afectar el rendimiento del sistema.
- Se recomienda revisar la documentación actualizada para conocer los detalles específicos de los cambios.

## Información No Verificable
- No se puede determinar el impacto exacto en el rendimiento del sistema.
- No se puede verificar si hay cambios adicionales en la configuración.
- No se puede determinar si hay cambios en los requisitos del sistema. 

---

## #53: feat(facturador): optimización del procesamiento de facturas pendientes
**Creado:** 2025-04-22T23:19:11+00:00
**Cerrado:** 2025-04-22T23:21:08+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

- Reducción del lote de procesamiento de 100 a 3 facturas

- Ajuste de la frecuencia de procesamiento a cada minuto

- Mejora en el logging para mejor trazabilidad

Closes #52

---

## #52: Optimización del Procesamiento de Facturas Pendientes
**Creado:** 2025-04-22T23:12:02+00:00
**Cerrado:** 2025-04-22T23:21:10+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Issue: Optimización del Procesamiento de Facturas Pendientes

## Descripción
Se han realizado cambios en el sistema de procesamiento de facturas pendientes para mejorar la eficiencia y el rendimiento del servicio.

## Cambios Realizados
1. **Reducción del Lote de Procesamiento**
   - Se modificó el método `find100Pendientes()` a `find3Pendientes()` en `FacturacionElectronicaClient`
   - Se actualizó el servicio para procesar 3 facturas por lote en lugar de 100

2. **Ajuste en la Frecuencia de Procesamiento**
   - Se cambió el cron de ejecución de `0 0 * * * *` (cada hora) a `0 * * * * *` (cada minuto)
   - Esto permite un procesamiento más frecuente de facturas pendientes

3. **Mejoras en el Logging**
   - Se agregó logging informativo para mejor trazabilidad del proceso

## Impacto
- Mejor distribución de la carga de procesamiento
- Reducción del tiempo de espera para el procesamiento de facturas
- Mayor frecuencia de actualización del estado de las facturas

## Archivos Modificados
- `src/main/java/um/tesoreria/facturador/client/tesoreria/core/FacturacionElectronicaClient.java`
- `src/main/java/um/tesoreria/facturador/controller/FacturadorController.java`
- `src/main/java/um/tesoreria/facturador/service/FacturadorService.java`

## Pruebas Recomendadas
1. Verificar que el procesamiento de facturas pendientes se ejecute cada minuto
2. Confirmar que se procesen correctamente 3 facturas por lote
3. Validar que los logs muestren la información correcta del proceso

## Notas Adicionales
- Este cambio forma parte de la optimización del sistema de facturación
- Se recomienda monitorear el rendimiento del sistema después de la implementación

---

## #51: feat: migración de RabbitMQ a comunicación síncrona y mejora en proce…
**Creado:** 2025-04-21T09:54:00+00:00
**Cerrado:** 2025-04-21T09:54:23+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

…samiento de facturas

- Eliminación de RabbitMQ y sus dependencias

- Implementación de cliente Feign para comunicación síncrona

- Implementación de envío programado de facturas pendientes

- Actualización de documentación y logging

- Optimización de recursos y rendimiento

BREAKING CHANGE: Se elimina la comunicación asíncrona por RabbitMQ

y se reemplaza por comunicación síncrona directa con tesoreria-sender-service.

Closes #3

---

## #50: Migración de RabbitMQ a Comunicación Síncrona y Mejoras en el Procesamiento de Facturas
**Creado:** 2025-04-21T09:52:26+00:00
**Cerrado:** 2025-04-21T09:54:24+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Migración de RabbitMQ a Comunicación Síncrona y Mejoras en el Procesamiento de Facturas

## Descripción
Se ha realizado una migración completa del sistema de mensajería asíncrona basado en RabbitMQ a una comunicación síncrona directa con el servicio tesoreria-sender-service. Además, se han implementado mejoras significativas en el procesamiento de facturas pendientes.

## Cambios Realizados

### Migración de RabbitMQ
- Eliminación de todas las dependencias de RabbitMQ y Spring AMQP
- Eliminación de la configuración de RabbitMQ (RabbitMQConfig.java)
- Eliminación de los servicios de cola (ReciboQueueService.java)
- Implementación de un nuevo cliente Feign (ReciboClient) para comunicación síncrona
- Actualización del servicio FacturadorService para usar el nuevo cliente

### Mejoras en el Procesamiento de Facturas
- Implementación de envío programado de facturas pendientes cada hora
- Procesamiento automático de lotes de hasta 100 facturas
- Mejora en el sistema de logging y trazabilidad
- Optimización del rendimiento y uso de recursos

### Actualizaciones en la Documentación
- Actualización del README.md con la nueva arquitectura
- Actualización del CHANGELOG.md con los cambios realizados
- Eliminación de la documentación relacionada con RabbitMQ
- Adición de documentación sobre la nueva comunicación síncrona

## Impacto
- Mejora en la simplicidad del sistema
- Reducción de la complejidad operativa
- Eliminación de la necesidad de mantener una instancia de RabbitMQ
- Mejora en la trazabilidad de las operaciones
- Reducción de la latencia en el procesamiento de mensajes
- Mejor manejo de recursos del sistema

## Pruebas Realizadas
- Pruebas de integración con tesoreria-sender-service
- Verificación de la funcionalidad de envío de facturas
- Validación de la respuesta síncrona
- Pruebas de carga con el nuevo sistema de procesamiento por lotes
- Verificación del scheduler de envío programado

## Requisitos Técnicos
- Spring Boot 3.4.4
- Spring Cloud 2024.0.1
- Feign Client para comunicación síncrona
- Spring Scheduling para el envío programado
- Sistema de logging estructurado

## Consideraciones de Seguridad
- Implementación de validaciones de seguridad en la comunicación
- Mejora en el manejo de datos sensibles
- Trazabilidad de todas las operaciones
- Validaciones de integridad de datos

## Plan de Rollback
En caso de problemas, se puede:
1. Revertir a la versión anterior del código
2. Restaurar la configuración de RabbitMQ
3. Reactivar los servicios de cola
4. Mantener el procesamiento manual de facturas

## Notas Adicionales
- El sistema procesa un máximo de 100 facturas por ejecución
- Se mantiene la funcionalidad de envío individual de facturas
- El proceso es idempotente y seguro para múltiples ejecuciones
- Se ha implementado un sistema de logging detallado para seguimiento

---

## #49: feat: implementación de envío programado de facturas pendientes
**Creado:** 2025-04-13T12:55:30+00:00
**Cerrado:** 2025-04-13T12:56:12+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

- Implementación de scheduler para envío automático cada hora

- Procesamiento de lotes de hasta 100 facturas pendientes

- Actualización de documentación en README y CHANGELOG

- Mejora en el sistema de logging y trazabilidad

Closes #2

---

## #48: Implementación de Envío Programado de Facturas Pendientes
**Creado:** 2025-04-13T12:51:32+00:00
**Cerrado:** 2025-04-13T12:56:13+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Implementación de Envío Programado de Facturas Pendientes

## Descripción
Se ha implementado un nuevo sistema de envío programado de facturas pendientes que se ejecuta automáticamente cada hora. Este cambio mejora la automatización del proceso de facturación y asegura que las facturas pendientes sean procesadas de manera regular.

## Cambios Realizados

### Nuevas Funcionalidades
- Implementación de método programado `sendFacturasPendientesScheduled` que se ejecuta cada hora (cron: "0 0 * * * *")
- Nuevo método de servicio `sendFacturasPendientes` que procesa las facturas pendientes
- Integración con el sistema existente de envío individual de facturas

### Modificaciones en el Código
- Actualización de `FacturadorController` con nuevo endpoint programado
- Actualización de `FacturadorService` con nueva lógica de procesamiento por lotes
- Integración con el cliente Feign existente para el envío de facturas

### Flujo de Procesamiento
1. El sistema se activa automáticamente cada hora
2. Recupera las 100 facturas pendientes más antiguas
3. Procesa cada factura individualmente usando el sistema existente
4. Registra el progreso mediante logs estructurados

## Impacto
- Mejora en la automatización del proceso de facturación
- Reducción de la necesidad de intervención manual
- Procesamiento más eficiente de facturas pendientes
- Mejor trazabilidad del proceso mediante logs

## Pruebas Realizadas
- Verificación del funcionamiento del scheduler
- Validación del procesamiento por lotes
- Pruebas de integración con el sistema de envío
- Verificación de los logs de seguimiento

## Documentación Actualizada
- Se ha actualizado el CHANGELOG.md con los nuevos cambios
- Se ha documentado el nuevo flujo de procesamiento
- Se han actualizado los comentarios del código

## Notas Adicionales
- El sistema procesa un máximo de 100 facturas por ejecución
- Se mantiene la funcionalidad de envío individual de facturas
- El proceso es idempotente y seguro para múltiples ejecuciones
- Se ha implementado un sistema de logging detallado para seguimiento

## Requisitos Técnicos
- Spring Boot 3.4.4
- Spring Scheduling
- Feign Client para comunicación con servicios externos
- Sistema de logging estructurado

## Consideraciones de Seguridad
- El proceso se ejecuta con los permisos necesarios
- Se mantiene la trazabilidad de todas las operaciones
- Se implementan validaciones de seguridad en cada paso

## Plan de Rollback
En caso de problemas, se puede:
1. Desactivar temporalmente el scheduler
2. Revertir a la versión anterior del código
3. Mantener el procesamiento manual de facturas

---

## #47: feat: migración de RabbitMQ a comunicación síncrona
**Creado:** 2025-04-12T17:57:16+00:00
**Cerrado:** 2025-04-12T17:58:21+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

- Eliminación de RabbitMQ y sus dependencias

- Implementación de cliente Feign para tesoreria-sender-service

- Actualización de servicios y controladores

- Mejora en la documentación y logging

- Optimización de recursos del sistema

BREAKING CHANGE: Se elimina la comunicación asíncrona por RabbitMQ

y se reemplaza por comunicación síncrona directa con tesoreria-sender-service.

Closes #1

---

## #46: Migración de RabbitMQ a Comunicación Síncrona
**Creado:** 2025-04-12T17:53:43+00:00
**Cerrado:** 2025-04-12T17:58:21+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Migración de RabbitMQ a Comunicación Síncrona

## Descripción
Se ha realizado una migración completa del sistema de mensajería asíncrona basado en RabbitMQ a una comunicación síncrona directa con el servicio tesoreria-sender-service. Este cambio mejora la simplicidad del sistema y reduce la complejidad operativa.

## Cambios Realizados
- Eliminación de todas las dependencias de RabbitMQ y Spring AMQP
- Eliminación de la configuración de RabbitMQ y sus colas
- Eliminación de los servicios de cola (QueueService y ReciboQueueService)
- Eliminación del DTO ReciboMessageDto
- Implementación de un nuevo cliente Feign (ReciboClient) para comunicación síncrona
- Actualización del servicio FacturadorService para usar el nuevo cliente
- Eliminación de endpoints de prueba de colas
- Actualización de la documentación y README

## Impacto
- Mejora en la simplicidad del sistema
- Reducción de la complejidad operativa
- Eliminación de la necesidad de mantener una instancia de RabbitMQ
- Mejora en la trazabilidad de las operaciones
- Reducción de la latencia en el procesamiento de mensajes

## Pruebas Realizadas
- Pruebas de integración con tesoreria-sender-service
- Verificación de la funcionalidad de envío de recibos
- Validación de la respuesta síncrona

## Documentación Actualizada
- README.md actualizado con la nueva arquitectura
- CHANGELOG.md actualizado con los cambios realizados
- Eliminación de la documentación relacionada con RabbitMQ

## Notas Adicionales
- Se mantiene la funcionalidad de envío programado de recibos pendientes
- Se ha mejorado el manejo de errores y la trazabilidad
- Se ha optimizado el uso de recursos del sistema

---

## #45: feat(facturador): mejora sistema de mensajería y documentación
**Creado:** 2025-03-29T15:21:03+00:00
**Cerrado:** 2025-03-29T15:21:42+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** documentation, enhancement

- Implementa ReciboMessageDto para mejor manejo de mensajes

- Agrega UUID para trazabilidad de mensajes

- Mejora sistema de logging con formato JSON

- Actualiza dependencias (Spring Boot 3.4.4, Spring Cloud 2024.0.1)

- Implementa CHANGELOG.md siguiendo Keep a Changelog

- Mejora documentación en README.md

- Reactiva envío programado de recibos pendientes

- Agrega soporte para Docker

Closes #44

BREAKING CHANGE: Cambio en el formato de mensajes enviados a RabbitMQ

---

## #44: Mejora en el Sistema de Mensajería y Documentación del Facturador
**Creado:** 2025-03-29T15:18:11+00:00
**Cerrado:** 2025-03-29T15:21:44+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** documentation, enhancement

# Mejora en el Sistema de Mensajería y Documentación del Facturador

## Descripción
Se han realizado mejoras significativas en el sistema de mensajería del facturador y la documentación del proyecto. Los cambios incluyen la implementación de un nuevo DTO para mensajes de recibos y actualizaciones en la documentación del proyecto.

## Cambios Principales

### Nuevo Sistema de Mensajería
- Implementación de `ReciboMessageDto` para mejorar el manejo de mensajes
- Adición de UUID para mejor trazabilidad de mensajes
- Inclusión de información adicional en los mensajes (facultadId, tipoChequeraId, etc.)
- Mejora en el logging de mensajes con formato JSON mejorado

### Actualizaciones de Dependencias
- Spring Boot actualizado a 3.4.4
- Spring Cloud actualizado a 2024.0.1
- Kotlin actualizado a 2.1.20
- SpringDoc OpenAPI actualizado a 2.8.6

### Mejoras en la Documentación
- Creación de CHANGELOG.md siguiendo el formato Keep a Changelog
- Actualización del README.md con información más detallada
- Adición de documentación sobre características principales
- Inclusión de instrucciones de Docker

### Optimizaciones
- Mejora en el formato de logging JSON
- Reorganización del código para mejor mantenibilidad
- Activación del envío programado de recibos pendientes

## Impacto
- Mejor trazabilidad de mensajes en el sistema
- Documentación más completa y mantenible
- Sistema más robusto y actualizado
- Mejor experiencia de desarrollo con Docker

## Pruebas Necesarias
- [ ] Verificar el envío de mensajes con el nuevo formato
- [ ] Comprobar la generación de UUIDs
- [ ] Validar el logging mejorado
- [ ] Probar el envío programado de recibos pendientes
- [ ] Verificar la compatibilidad con versiones anteriores

## Notas Adicionales
- El envío automático de recibos pendientes ha sido reactivado
- Se recomienda revisar la documentación actualizada
- Los cambios en las dependencias requieren pruebas exhaustivas

## Referencias
- [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/)
- [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

---

## #43: docs: update endpoints documentation and service status
**Creado:** 2025-02-24T13:03:31+00:00
**Cerrado:** 2025-02-24T13:04:11+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug, enhancement

🔄 Improve documentation accuracy and service state

- Update endpoint URLs in README:
  - /sendOneByChequeraPagoId → /sendOne/pago
  - /sendOneByFacturacionElectronicaId → /sendOne/factura

- Add service status notes:
  - Document automatic sending temporary disable
  - Clarify test endpoints purpose

- Disable scheduled task:
  - Comment out sendPendientesScheduled
  - Keep code for future reactivation

No breaking changes.

Closes #42

---

## #42: Actualización de Endpoints y Documentación de Estado
**Creado:** 2025-02-24T13:01:25+00:00
**Cerrado:** 2025-02-24T13:04:13+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug, enhancement

# 🔄 Actualización de Endpoints y Documentación de Estado

## Descripción
Se requiere actualizar la documentación de los endpoints y reflejar el estado actual del servicio de envío automático de recibos.

## Cambios Propuestos

### Documentación README
- Corregir URLs de endpoints:
  - `/sendOneByChequeraPagoId` → `/sendOne/pago`
  - `/sendOneByFacturacionElectronicaId` → `/sendOne/factura`
- Agregar sección de notas con estado actual
- Aclarar propósito de endpoints de prueba

### Configuración de Servicio
- Deshabilitar temporalmente tarea programada de envío
- Mantener código comentado para futura reactivación

## Tareas
- [x] Actualizar URLs en README
- [x] Agregar sección de notas
- [x] Comentar tarea programada
- [x] Documentar estado actual
- [ ] Validar documentación
- [ ] Revisar consistencia

## Impacto
- Documentación más precisa
- Mejor claridad sobre estado del servicio
- URLs consistentes
- Información de limitaciones actual

## Notas Técnicas
- No hay cambios en funcionalidad
- Tarea programada deshabilitada temporalmente
- Endpoints de prueba mantienen funcionalidad

---

## #41: docs: update documentation and dependencies
**Creado:** 2025-02-21T21:57:01+00:00
**Cerrado:** 2025-02-21T21:57:19+00:00

**Milestone:** Keep project dependencies updated

**Labels:** enhancement

📝 Enhance documentation and upgrade versions

- Update dependencies:
  - Spring Boot: 3.4.2 → 3.4.3
  - SpringDoc OpenAPI: 2.8.4 → 2.8.5

- Improve README:
  - Add new endpoints documentation
  - Update listed versions
  - Enhance format and organization

- Enhance response messages:
  - Improve sendOneByFacturacionElectronicaId message
  - Standardize message format

No breaking changes.

Closes #40

---

## #40: Actualización de Documentación y Dependencias
**Creado:** 2025-02-21T21:55:10+00:00
**Cerrado:** 2025-02-21T21:57:21+00:00

**Milestone:** Keep project dependencies updated

**Labels:** enhancement

# 📝 Actualización de Documentación y Dependencias

## Descripción
Se requiere actualizar la documentación del proyecto y las versiones de las dependencias, además de mejorar algunos mensajes de respuesta.

## Cambios Propuestos

### Actualizaciones de Versiones
- Spring Boot: 3.4.2 → 3.4.3
- SpringDoc OpenAPI: 2.8.4 → 2.8.5

### Documentación README
- Agregar nuevos endpoints:
  - `/sendPendientes`
  - `/testManyInvoiceQueue`
- Actualizar versiones listadas
- Mejorar formato y organización

### Mejoras de Mensajes
- Mejorar mensaje de respuesta en `sendOneByFacturacionElectronicaId`
- Estandarizar formato de mensajes

## Tareas
- [x] Actualizar versiones en pom.xml
- [x] Documentar nuevos endpoints
- [x] Mejorar mensajes de respuesta
- [x] Actualizar README
- [ ] Validar cambios
- [ ] Revisar documentación

## Impacto
- Documentación más completa
- Dependencias actualizadas
- Mejor experiencia de usuario
- Mensajes más claros

## Notas Técnicas
- No hay cambios en funcionalidad
- Compatible con versiones anteriores
- Solo mejoras de documentación y mensajes

---

## #39: feat(batch): implement batch processing for pending receipts
**Creado:** 2025-02-15T21:20:12+00:00
**Cerrado:** 2025-02-15T21:20:30+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

🔄 Add automated batch processing system

- Add new endpoints and methods:
  - /pendientes endpoint in FacturacionElectronicaClient
  - find100Pendientes() method
  - sendPendientes() service method

- Implement scheduled tasks:
  - Hourly pending receipts processing
  - Improve existing billing task
  - Add test batch processing task

- Enhance controller responses:
  - Use proper ResponseEntity
  - Improve scheduled tasks returns

No breaking changes.

Closes #38

---

## #38: Implementación de Procesamiento Batch para Recibos Pendientes
**Creado:** 2025-02-15T21:18:03+00:00
**Cerrado:** 2025-02-15T21:20:32+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# 🔄 Implementación de Procesamiento Batch para Recibos Pendientes

## Descripción
Se requiere implementar un sistema de procesamiento batch para el envío automático de recibos pendientes y mejorar las funcionalidades de prueba.

## Cambios Propuestos

### Nuevos Endpoints
- Agregar endpoint `/pendientes` en FacturacionElectronicaClient
- Implementar método `find100Pendientes()`

### Tareas Programadas
- Agregar tarea horaria para envío de pendientes
- Mejorar tarea de facturación existente
- Implementar tarea de prueba para envíos múltiples

### Funcionalidades
- Procesar recibos pendientes en lotes
- Mejorar manejo de respuestas en controlador
- Agregar método de prueba para envíos múltiples

## Tareas
- [x] Crear nuevo endpoint para pendientes
- [x] Implementar procesamiento batch
- [x] Configurar tareas programadas
- [x] Mejorar respuestas del controlador
- [ ] Probar procesamiento batch
- [ ] Validar tareas programadas
- [ ] Documentar nuevas funcionalidades

## Impacto
- Procesamiento automático de pendientes
- Mejor manejo de lotes grandes
- Automatización de tareas
- Mejores herramientas de prueba

## Notas Técnicas
- Tarea horaria: `0 0 * * * *`
- Lote máximo: 100 recibos
- Compatible con sistema actual

---

## #37: refactor: optimize billing process and improve logging
**Creado:** 2025-02-15T11:24:31+00:00
**Cerrado:** 2025-02-15T11:24:56+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

🔄 Separate billing from receipt sending

- Remove automatic receipt sending during billing
- Improve logging messages:
  - before add FacturacionElectronica
  - after add FacturacionElectronica
- Clean up configuration files:
  - Remove empty line in bootstrap.yml
  - Clean up pom.xml spacing

No breaking changes.

Closes #36

---

## #36: Optimización del Proceso de Facturación
**Creado:** 2025-02-15T11:02:45+00:00
**Cerrado:** 2025-02-15T11:24:58+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# 🔄 Optimización del Proceso de Facturación

## Descripción
Se requiere optimizar el proceso de facturación eliminando el envío automático de recibos durante la facturación y mejorando los mensajes de logging.

## Cambios Propuestos

### Proceso de Facturación
- Remover envío automático de recibos durante facturación
- Separar la facturación del envío de recibos
- Mejorar mensajes de logging para mejor trazabilidad

### Limpieza de Código
- Eliminar línea vacía en bootstrap.yml
- Limpiar espacios en pom.xml
- Mejorar mensajes de debug

## Tareas
- [x] Remover envío automático de recibos
- [x] Actualizar mensajes de logging
- [x] Limpiar archivos de configuración
- [ ] Validar proceso de facturación
- [ ] Documentar cambios en el proceso

## Impacto
- Mejor separación de responsabilidades
- Proceso de facturación más limpio
- Mejor trazabilidad de operaciones
- Mayor control sobre el envío de recibos

## Notas Técnicas
- No afecta la funcionalidad de envío manual
- Mejora el rendimiento de facturación
- Requiere uso explícito del endpoint de envío

---

## #35: refactor: simplify code and enhance transaction management
**Creado:** 2025-02-13T16:13:24+00:00
**Cerrado:** 2025-02-13T16:13:41+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

🧹 Clean up and streamline codebase

- Simplify RabbitMQ configuration:
  - Remove manual retry policies
  - Remove redundant connection factory
  - Enable channel-level transactions
  - Configure publisher connection

- Clean up code:
  - Remove /hello test endpoint
  - Add @Transactional annotations
  - Remove unnecessary comments
  - Improve transaction management

No breaking changes.

Closes #34

---

## #34: Limpieza y Simplificación del Código
**Creado:** 2025-02-13T16:11:28+00:00
**Cerrado:** 2025-02-13T16:13:43+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** bug

# 🧹 Limpieza y Simplificación del Código

## Descripción
Se requiere simplificar y limpiar el código del proyecto, eliminando configuraciones redundantes y endpoints innecesarios, además de mejorar la gestión transaccional.

## Cambios Propuestos

### Limpieza de Configuración
- Remover configuración manual de retry policies
- Eliminar configuración redundante de ConnectionFactory
- Simplificar configuración de RabbitMQ

### Mejoras en RabbitTemplate
- Habilitar transacciones a nivel de canal
- Configurar uso de conexión de publicador
- Simplificar manejo transaccional

### Limpieza de Código
- Eliminar endpoint `/hello` de prueba
- Mejorar anotaciones transaccionales
- Limpiar comentarios innecesarios

## Tareas
- [x] Simplificar RabbitMQConfig
- [x] Remover configuraciones redundantes
- [x] Eliminar endpoint de prueba
- [x] Agregar anotaciones transaccionales
- [x] Limpiar documentación
- [ ] Validar funcionamiento
- [ ] Actualizar documentación

## Impacto
- Código más limpio y mantenible
- Mejor gestión de transacciones
- Reducción de complejidad
- APIs más limpias

## Notas Técnicas
- No afecta funcionalidad existente
- Mantiene soporte transaccional
- Compatible con configuración actual

---

## #33: feat(queue): enhance RabbitMQ with transactions and retry policies
**Creado:** 2025-02-12T00:31:54+00:00
**Cerrado:** 2025-02-12T00:32:23+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

🔄 Improve queue management and reliability

- Add transaction management:
  - Implement RabbitTransactionManager
  - Add spring-tx dependency
  - Create dedicated ReciboQueueService

- Configure retry policies:
  - Exponential backoff: 500ms → 10s
  - Max 3 attempts
  - Channel timeout: 1s

- Optimize connection settings:
  - Channel cache size: 5
  - Channel cache mode
  - Connection timeouts

- Refactor FacturadorService:
  - Move queue logic to ReciboQueueService
  - Add transactional support
  - Clean up dependencies

No breaking changes.

Closes #32

---

## #32: Mejora en la Gestión de Colas RabbitMQ y Transacciones
**Creado:** 2025-02-12T00:28:23+00:00
**Cerrado:** 2025-02-12T00:32:24+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# 🔄 Mejora en la Gestión de Colas RabbitMQ y Transacciones

## Descripción
Se requiere mejorar la gestión de colas RabbitMQ implementando un manejo transaccional, políticas de reintento y una mejor configuración de conexiones.

## Cambios Propuestos

### Configuración RabbitMQ
- Implementar RabbitTransactionManager
- Configurar políticas de reintento:
  - Backoff exponencial: 500ms → 10s
  - Máximo 3 intentos
- Optimizar conexiones:
  - Cache de 5 canales
  - Timeout de 1s por canal
  - Modo de caché por canal

### Refactorización de Servicios
- Crear ReciboQueueService dedicado
- Implementar manejo transaccional
- Mover lógica de cola desde FacturadorService

### Dependencias
- Agregar spring-tx para soporte transaccional

## Tareas
- [x] Agregar configuración de transacciones
- [x] Implementar políticas de reintento
- [x] Configurar connection factory
- [x] Crear ReciboQueueService
- [x] Refactorizar FacturadorService
- [ ] Probar manejo de errores
- [ ] Validar transacciones

## Impacto
- Mejor manejo de errores
- Mayor confiabilidad en envío de mensajes
- Optimización de recursos
- Código más mantenible

## Notas Técnicas
- Requiere spring-tx
- Compatible con versión actual
- No afecta APIs existentes

---

## #31: docs(readme): enhance project documentation with comprehensive README
**Creado:** 2025-02-09T21:02:01+00:00
**Cerrado:** 2025-02-09T21:02:25+00:00

**Milestone:** Documentación Proyecto

**Labels:** documentation

📝 Update README with detailed project information

- Add status badges:
  - CI/CD pipeline
  - GitHub Pages deployment
- Add comprehensive sections:
  - Detailed service description
  - Updated tech stack
  - Documentation links
  - Main endpoints list
  - Development guide
  - Installation steps
  - Author information

Tech stack versions updated:
- Java 21
- Spring Boot 3.4.2
- Spring Cloud 2024.0.0
- Kotlin 2.1.10

Closes #30

---

## #30: Actualización y Mejora del README
**Creado:** 2025-02-09T21:00:03+00:00
**Cerrado:** 2025-02-09T21:02:26+00:00

**Milestone:** Documentación Proyecto

**Labels:** documentation, enhancement

# 📝 Actualización y Mejora del README

## Descripción
Se requiere actualizar el README del proyecto para proporcionar una documentación más completa y profesional, incluyendo badges de estado, descripción detallada, stack tecnológico y guías de instalación.

## Cambios Propuestos

### Badges de Estado
- Pipeline CI/CD
- Estado de GitHub Pages

### Secciones Nuevas
- Descripción detallada del servicio
- Stack tecnológico actualizado
- Enlaces a documentación
- Lista de endpoints principales
- Guía de desarrollo e instalación
- Información de autoría

### Contenido Técnico
- Requisitos del sistema
- Comandos de instalación
- Versiones actualizadas:
  - Java 21
  - Spring Boot 3.4.2
  - Spring Cloud 2024.0.0
  - Kotlin 2.1.10

## Tareas
- [x] Agregar badges de estado
- [x] Escribir descripción del servicio
- [x] Documentar stack tecnológico
- [x] Listar endpoints principales
- [x] Agregar guía de instalación
- [x] Incluir información de autoría
- [ ] Validar enlaces
- [ ] Revisar formato

## Impacto
- Mejor documentación inicial del proyecto
- Facilidad de onboarding para nuevos desarrolladores
- Visibilidad del estado del proyecto
- Guía clara de instalación y uso

## Notas Adicionales
- Mantener actualizado con nuevos endpoints
- Revisar periódicamente versiones listadas
- Considerar agregar sección de contribución

---

## #29: docs(pages): implement GitHub Pages and automated documentation
**Creado:** 2025-02-09T20:45:52+00:00
**Cerrado:** 2025-02-09T20:46:08+00:00

**Milestone:** Documentación Proyecto

**Labels:** documentation

📝 Add GitHub Pages with automated documentation system

- Add GitHub Actions workflow for Pages deployment
- Configure Jekyll for documentation site
- Implement Python scripts for:
  - GitHub data fetching
  - Documentation generation
  - Wiki updates
- Refactor receipt sending endpoints:
  - /sendOne/pago/{chequeraPagoId}
  - /sendOne/recibo/{facturacionElectronicaId}

BREAKING CHANGE: New Python dependencies required:
- PyGithub
- markdown2
- jinja2
- requests

Requires environment setup:
- GITHUB_TOKEN
- WIKI_TOKEN

Closes #28

---

## #28: Implementación de GitHub Pages y Documentación Automatizada
**Creado:** 2025-02-09T20:43:03+00:00
**Cerrado:** 2025-02-09T20:46:10+00:00

**Milestone:** Documentación Proyecto

**Labels:** documentation, enhancement

# 📝 Implementación de GitHub Pages y Documentación Automatizada

## Descripción
Se requiere implementar GitHub Pages para generar y mantener documentación automatizada del proyecto, incluyendo un sistema de generación de wiki y documentación basado en issues y milestones.

## Cambios Propuestos

### GitHub Actions
- Implementar workflow `pages.yml` para:
  - Despliegue automático de GitHub Pages
  - Generación de documentación basada en issues y milestones
  - Actualización automática de wiki
  - Ejecución diaria y en eventos específicos

### Documentación
- Configurar Jekyll para GitHub Pages
- Implementar estructura base de documentación
- Crear scripts de Python para:
  - Obtención de datos de GitHub
  - Generación de documentación
  - Actualización de wiki

### Endpoints
- Refactorizar endpoint de envío de recibos:
  - `/sendOne/pago/{chequeraPagoId}`
  - `/sendOne/recibo/{facturacionElectronicaId}`

## Tareas
- [x] Configurar GitHub Actions workflow
- [x] Implementar scripts de Python
- [x] Configurar Jekyll
- [x] Crear estructura base de docs
- [x] Refactorizar endpoints
- [ ] Validar generación automática
- [ ] Documentar nuevo sistema

## Impacto
- Documentación actualizada automáticamente
- Mejor trazabilidad de cambios
- Endpoints más específicos y claros
- Integración continua de documentación

## Notas Técnicas
- Requiere configuración de secrets:
  - `GITHUB_TOKEN`
  - `WIKI_TOKEN`
- Python 3.11 requerido para scripts
- Dependencias Python:
  - PyGithub
  - markdown2
  - jinja2
  - requests

---

## #27: chore(deps): update project dependencies and improve logging
**Creado:** 2025-02-09T16:29:28+00:00
**Cerrado:** 2025-02-09T16:29:48+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

📦 Update core dependencies and enhance system features

- Update core versions:
  - Spring Boot: 3.4.1 → 3.4.2
  - Kotlin: 2.1.0 → 2.1.10
  - SpringDoc OpenAPI: 2.8.3 → 2.8.4

- Replace validation dependencies:
  - Remove hibernate-validator and jakarta.validation-api
  - Add spring-boot-starter-validation

- Enhance caching system:
  - Add spring-boot-starter-cache
  - Update Caffeine integration

- Add new features:
  - New endpoint /sendOne/{chequeraPagoId}
  - Improve logging messages
  - Update application banner

No breaking changes.

Closes #26

---

## #26: Actualización de Dependencias y Mejoras en el Sistema
**Creado:** 2025-02-09T16:27:45+00:00
**Cerrado:** 2025-02-09T16:29:50+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# 📦 Actualización de Dependencias y Mejoras en el Sistema

## Descripción
Se requiere actualizar las dependencias del proyecto a sus últimas versiones estables y realizar mejoras en la gestión de dependencias y logging del sistema.

## Actualizaciones Propuestas
### Versiones Core
- Spring Boot: 3.4.1 → 3.4.2
- Kotlin: 2.1.0 → 2.1.10
- SpringDoc OpenAPI: 2.8.3 → 2.8.4

### Cambios en Dependencias
- Reemplazo de dependencias de validación:
  - Eliminar `hibernate-validator` y `jakarta.validation-api`
  - Agregar `spring-boot-starter-validation`
- Mejoras en el sistema de caché:
  - Agregar `spring-boot-starter-cache`
  - Actualizar integración con Caffeine

### Mejoras Funcionales
- Nuevo endpoint `/sendOne/{chequeraPagoId}` para reenvío de recibos
- Mejoras en el sistema de logging
- Actualización del banner de la aplicación

## Tareas
- [x] Actualizar versiones de dependencias core
- [x] Migrar sistema de validación a starter de Spring Boot
- [x] Implementar nuevo endpoint para reenvío
- [x] Mejorar mensajes de logging
- [x] Actualizar banner
- [ ] Realizar pruebas de integración
- [ ] Validar compatibilidad

## Impacto
- Mejora en la gestión de dependencias
- Sistema de validación más integrado con Spring Boot
- Mejor trazabilidad con logs mejorados
- Nueva funcionalidad para reenvío de recibos

## Notas Adicionales
- No se requieren cambios en la configuración
- Compatible con versiones anteriores
- Se mantiene la funcionalidad existente

---

## #25: feat(rabbitmq): implementar JSON message converter y endpoint de prueba
**Creado:** 2025-01-20T11:52:40+00:00
**Cerrado:** 2025-01-20T11:53:01+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Descripción
Implementa la configuración de RabbitMQ para soportar serialización JSON y agrega un endpoint de prueba para el envío de recibos electrónicos.

# Cambios Realizados
- ✨ Agrega Jackson2JsonMessageConverter para serialización JSON en RabbitMQ
- 🔧 Configura colas persistentes recibo_queue y tester_queue
- ✨ Implementa nuevo endpoint GET /testInvoiceQueue/{facturaElectronicaId}
- 📦 Agrega dependencias necesarias:
  - Hibernate Validator
  - Jakarta Validation API
  - Caffeine Cache

# Testing
- ✅ Verificada serialización JSON de mensajes
- ✅ Probado endpoint con diferentes IDs
- ✅ Validada persistencia de mensajes en cola

# Breaking Changes
N/A

# Dependencias
- spring-amqp
- jackson-databind
- hibernate-validator
- jakarta.validation-api
- caffeine

Closes #24

---

## #24: Configuración de RabbitMQ y Endpoint de Prueba
**Creado:** 2025-01-20T11:42:35+00:00
**Cerrado:** 2025-01-20T11:53:03+00:00

**Milestone:** Sistema de Envío de Recibos Electrónicos

**Labels:** enhancement

# Configuración de RabbitMQ y Endpoint de Prueba

## 🎯 Objetivo
Implementar la configuración inicial de RabbitMQ con soporte JSON y agregar un endpoint de prueba para el envío de recibos.

## 📋 Cambios Realizados

### Dependencias Agregadas
- Hibernate Validator 9.0.0.CR1
- Jakarta Validation API 3.1.0
- Caffeine Cache 3.2.0

### RabbitMQ Configuration
- Implementado `Jackson2JsonMessageConverter` para serialización JSON
- Configuradas colas persistentes:
  - `recibo_queue`
  - `tester_queue`

### Nuevo Endpoint
- Agregado endpoint de prueba: `GET /testInvoiceQueue/{facturaElectronicaId}`
- Implementado método `testInvoiceQueue` en `FacturadorService`

## 💻 Código Implementado

### RabbitMQConfig

```java
@Bean
public MessageConverter jsonMessageConverter() {
return new Jackson2JsonMessageConverter();
}
```

### FacturadorController

```java
@GetMapping("/testInvoiceQueue/{facturaElectronicaId}")
public ResponseEntity<Void> testInvoiceQueue(@PathVariable Long facturaElectronicaId) {
service.testInvoiceQueue(facturaElectronicaId);
return ResponseEntity.ok().build();
}
```

## ✅ Testing
- [ ] Verificar serialización JSON de mensajes
- [ ] Probar endpoint con diferentes IDs
- [ ] Validar persistencia de mensajes en cola

## 📝 Notas
- La configuración permite el envío de objetos DTO complejos a RabbitMQ
- El endpoint de prueba facilita la verificación del sistema de colas

## 🔄 Rollback Plan
En caso de problemas:
1. Revertir cambios en RabbitMQConfig
2. Eliminar nuevo endpoint
3. Remover dependencias agregadas

## 👥 Reviewers Needed
- Backend Developer
- DevOps Engineer

## 🏷️ Labels
- enhancement
- rabbitmq
- configuration

---

## #23: feat(queue): implement RabbitMQ integration for async receipt processing
**Creado:** 2025-01-16T17:46:11+00:00
**Cerrado:** 2025-01-16T17:47:20+00:00

**Labels:** enhancement

✨ Add RabbitMQ integration for asynchronous receipt handling

- Add Spring AMQP dependency
- Configure RabbitMQ connection settings
- Create persistent queues configuration:
  - recibo_queue: Main queue for receipt processing
  - tester_queue: Testing queue for validation
- Implement queue service for message handling
- Add test endpoint for system validation
- Update springdoc-openapi version to 2.8.3
- Refactor logging methods for better code organization

BREAKING CHANGE: New RabbitMQ dependency requires running RabbitMQ instance Configuration needed in bootstrap.yml:
  - host: rabbitmq
  - port: 5672
  - username: admin
  - password: admin

Closes #22

---

## #22: Integración de RabbitMQ para el procesamiento asíncrono de recibos
**Creado:** 2025-01-16T17:40:30+00:00
**Cerrado:** 2025-01-16T17:47:22+00:00

**Labels:** enhancement

# 🐰 Integración de RabbitMQ para el procesamiento asíncrono de recibos

## Descripción
Se requiere implementar un sistema de mensajería asíncrona utilizando RabbitMQ para el procesamiento de recibos electrónicos. Esta implementación permitirá desacoplar el proceso de facturación del envío de recibos, mejorando la escalabilidad y rendimiento del sistema.

## Cambios Propuestos
- Agregar dependencia de Spring AMQP para soporte de RabbitMQ
- Configurar conexión a RabbitMQ en `bootstrap.yml`
- Crear configuración de colas RabbitMQ:
  - `recibo_queue`: Cola principal para procesamiento de recibos
  - `tester_queue`: Cola de pruebas para validación
- Implementar servicio de encolamiento de mensajes
- Agregar endpoint de prueba para validación del sistema

## Configuración Técnica
### RabbitMQ
- Host: rabbitmq
- Puerto: 5672
- Usuario: admin
- Password: admin

### Dependencias

```xml
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```


## Tareas
- [x] Configurar dependencias Maven
- [x] Implementar configuración de RabbitMQ
- [x] Crear colas persistentes
- [x] Implementar servicio de encolamiento
- [x] Agregar endpoint de prueba
- [ ] Documentar API
- [ ] Realizar pruebas de integración
- [ ] Validar manejo de errores

## Impacto
- Mejora en el rendimiento del sistema al procesar recibos de manera asíncrona
- Mejor manejo de carga en momentos de alto tráfico
- Desacoplamiento de servicios para mejor mantenibilidad

## Notas Adicionales
- Se requiere tener RabbitMQ corriendo en el ambiente de desarrollo
- Considerar monitoreo de colas para producción
- Evaluar políticas de retry para mensajes fallidos

---

## #21: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-29T17:25:50+00:00
**Cerrado:** 2024-12-29T17:26:14+00:00

**Labels:** enhancement

Sin descripción

---

## #20: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-29T17:23:41+00:00
**Cerrado:** 2024-12-29T17:26:15+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #19: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T08:00:23+00:00
**Cerrado:** 2024-12-06T08:00:30+00:00

…doc 2.7.0

---

## #18: Upgrading versions
**Creado:** 2024-11-16T15:43:55+00:00
**Cerrado:** 2024-11-16T15:44:21+00:00

Sin descripción

---

## #17: Upgrading versions
**Creado:** 2024-10-02T09:16:50+00:00
**Cerrado:** 2024-10-02T09:17:01+00:00

Sin descripción

---

## #16: Configuration changed
**Creado:** 2024-09-11T18:44:30+00:00
**Cerrado:** 2024-09-11T18:44:38+00:00

Sin descripción

---

## #15: Thining Dockerfile
**Creado:** 2024-09-09T09:15:31+00:00
**Cerrado:** 2024-09-09T09:15:37+00:00

Sin descripción

---

## #14: Desdobla endpoint de facturas pendientes y agrega task scheduler
**Creado:** 2024-08-10T18:03:01+00:00
**Cerrado:** 2024-08-10T18:03:08+00:00

Sin descripción

---

## #13: Log Pago
**Creado:** 2024-07-28T21:54:51+00:00
**Cerrado:** 2024-07-28T21:54:59+00:00

Sin descripción

---

## #12: Arreglando la lectura del registro de pago, que a veces no lee la cuo…
**Creado:** 2024-07-28T20:04:38+00:00
**Cerrado:** 2024-07-28T20:04:46+00:00

…ta, entonces la fuerza

---

## #11: Expanding period to make invoices
**Creado:** 2024-07-28T18:49:08+00:00
**Cerrado:** 2024-07-28T18:49:13+00:00

Sin descripción

---

## #10: Implementando facturador
**Creado:** 2024-07-28T14:35:40+00:00
**Cerrado:** 2024-07-28T14:35:49+00:00

Sin descripción

---

## #9: Upgrading versiones and moving to eureka
**Creado:** 2024-07-22T00:09:01+00:00
**Cerrado:** 2024-07-22T00:09:30+00:00

Sin descripción

---

## #8: Changing packages name
**Creado:** 2024-07-13T16:20:30+00:00
**Cerrado:** 2024-07-13T16:20:38+00:00

Sin descripción

---

## #7: Configuración agregada
**Creado:** 2024-07-13T15:54:21+00:00
**Cerrado:** 2024-07-13T15:54:25+00:00

Sin descripción

---

## #6: Patcheando el código, revisar después
**Creado:** 2024-07-13T15:41:15+00:00
**Cerrado:** 2024-07-13T15:41:23+00:00

Sin descripción

---

## #5: 2024 07 13 deleting config server
**Creado:** 2024-07-13T15:30:16+00:00
**Cerrado:** 2024-07-13T15:30:21+00:00

Sin descripción

---

## #4: Chequera Pago DTO Added
**Creado:** 2024-04-03T23:21:39+00:00
**Cerrado:** 2024-04-03T23:21:50+00:00

Sin descripción

---

## #3: kotlin updated
**Creado:** 2024-03-31T14:41:18+00:00
**Cerrado:** 2024-03-31T14:41:24+00:00

Sin descripción

---

## #2: Dockerfile added
**Creado:** 2024-02-27T19:56:51+00:00
**Cerrado:** 2024-02-27T19:56:57+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-02-27T19:53:55+00:00
**Cerrado:** 2024-02-27T19:54:02+00:00

Sin descripción

---

