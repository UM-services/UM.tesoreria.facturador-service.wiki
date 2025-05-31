# Issues Activos - Servicio Facturador

## #54: Actualización de Dependencias y Optimización del Procesamiento de Facturas
**Creado:** 2025-05-31T17:11:01+00:00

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

