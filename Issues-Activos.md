# Issues Activos - Servicio Facturador

## #46: Migración de RabbitMQ a Comunicación Síncrona
**Creado:** 2025-04-12T17:53:43+00:00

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

