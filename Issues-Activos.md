# Issues Activos - Servicio Facturador

## #32: Mejora en la Gestión de Colas RabbitMQ y Transacciones
**Creado:** 2025-02-12T00:28:23+00:00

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

