# Issues Activos - Servicio Facturador

## #38: Implementación de Procesamiento Batch para Recibos Pendientes
**Creado:** 2025-02-15T21:18:03+00:00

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

