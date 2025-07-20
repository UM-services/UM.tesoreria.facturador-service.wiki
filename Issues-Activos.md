# Issues Activos - Servicio Facturador

## #56: Refactorización del Sistema de Logging y Mejora en el Manejo de Errores
**Creado:** 2025-07-20T18:42:18+00:00

**Labels:** documentation, enhancement

## Resumen de Cambios
Se han realizado varias mejoras significativas en el sistema de logging y la gestión de errores del servicio, junto con actualizaciones importantes de dependencias.

### Mejoras en el Código
1. Nuevo método `jsonify()` agregado a los DTOs:
   - `FacturacionDto`
   - `ChequeraFacturacionElectronicaDto`
   - `ChequeraPagoDto`
   - `ComprobanteDto`
   - `FacturacionElectronicaDto`

2. Refactorización del `FacturadorService`:
   - Eliminación de métodos de logging redundantes
   - Utilización del nuevo método `jsonify()` para logging estructurado
   - Mejor manejo de errores con `FeignException.BadRequest`

### Impacto y Beneficios
- **Logging Mejorado**: Formato consistente y estructurado para todos los DTOs
- **Manejo de Errores**: Mayor robustez en la comunicación con servicios externos
- **Mantenibilidad**: Eliminación de código duplicado en funciones de logging

### Referencias
- Commit principal: `2b052f9` - Merge pull request #55 (Actualización de dependencias)
- Commit de implementación: `acc1743` - Actualización de dependencias y documentación

### Archivos Afectados
- `src/main/java/um/tesoreria/facturador/kotlin/tesoreria/afip/dto/FacturacionDto.kt`
- `src/main/java/um/tesoreria/facturador/kotlin/tesoreria/core/dto/*Dto.kt`
- `src/main/java/um/tesoreria/facturador/service/FacturadorService.java`

### Notas Adicionales
Se recomienda realizar pruebas exhaustivas del nuevo sistema de logging para asegurar que todos los patrones de logging anteriores se mantienen con el nuevo formato.


---

