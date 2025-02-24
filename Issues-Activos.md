# Issues Activos - Servicio Facturador

## #42: Actualización de Endpoints y Documentación de Estado
**Creado:** 2025-02-24T13:01:25+00:00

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

