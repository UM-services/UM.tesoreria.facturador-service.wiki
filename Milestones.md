# Milestones del Servicio Facturador

## Sistema de Envío de Recibos Electrónicos
**Estado:** open

**Descripción:** # Milestone: Sistema de Envío de Recibos Electrónicos

## 🎯 Objetivo
Implementar un sistema robusto para el envío y procesamiento de recibos electrónicos utilizando RabbitMQ.

## 📋 Issues

### 1. Configuración RabbitMQ
- [x] Implementar JSON Message Converter
- [ ] Configurar Dead Letter Queue (DLQ)
  - Crear cola DLQ para mensajes fallidos
  - Configurar exchange para DLQ
  - Implementar binding entre exchange y DLQ
- [ ] Implementar Retry Policies
  - Configurar número máximo de reintentos
  - Definir intervalos entre reintentos
  - Implementar lógica de manejo de errores

### 2. Mejoras al Productor
- [ ] Implementar Circuit Breaker
  - Agregar Resilience4j
  - Configurar thresholds
  - Definir fallbacks
- [ ] Mejorar Logging
  - Implementar logs estructurados
  - Agregar correlationId
  - Configurar niveles de log apropiados
- [ ] Manejo de Errores
  - Implementar excepciones personalizadas
  - Agregar validaciones de datos
  - Crear handlers de errores globales

### 3. Implementar Consumidor
- [ ] Crear Servicio Consumidor
  ```java
  @Service
  public class ReciboConsumerService {
      @RabbitListener(queues = "${queue.name}")
      public void processMessage(FacturacionElectronicaDto recibo) {
          // Implementar lógica
      }
  }
  ```
- [ ] Configurar Concurrencia
  - Definir número de consumidores
  - Configurar prefetch count
  - Implementar manejo de backpressure

### 4. Sistema de Tracking
- [ ] Crear Modelo de Tracking
  ```sql
  CREATE TABLE recibo_tracking (
      id BIGINT PRIMARY KEY,
      recibo_id BIGINT,
      estado VARCHAR(50),
      fecha_proceso TIMESTAMP,
      intentos INT,
      error_mensaje TEXT
  );
  ```
- [ ] Implementar Endpoints de Consulta
  - GET /api/recibos/{id}/status
  - GET /api/recibos/pending
  - GET /api/recibos/failed

### 5. Monitoreo
- [ ] Métricas RabbitMQ
  - Mensajes procesados/fallidos
  - Tiempo de procesamiento
  - Tamaño de cola
- [ ] Alertas
  - Cola llena
  - Errores frecuentes
  - Timeouts

### 6. Testing
- [ ] Tests Unitarios
  ```java
  @Test
  void whenSendRecibo_thenMessageIsQueued() {
      // Implementar test
  }
  ```
- [ ] Tests de Integración
- [ ] Tests de Carga
  - Simular alto volumen
  - Verificar performance

### 7. Documentación
- [ ] README.md actualizado
- [ ] Diagramas de arquitectura
- [ ] Manual de operaciones
- [ ] Guía de troubleshooting

## 📅 Timeline
- Semana 1-2: Issues 1-2
- Semana 3-4: Issues 3-4
- Semana 5-6: Issues 5-6
- Semana 7-8: Issue 7 y pruebas finales

## 🔍 Criterios de Aceptación
- Sistema procesa recibos de manera confiable
- Errores son manejados apropiadamente
- Métricas disponibles para monitoreo
- Documentación completa y actualizada
- Tests cubren funcionalidad crítica

## 📊 Métricas de Éxito
- 99.9% de uptime
- < 1% tasa de error
- Procesamiento < 5s por recibo
- 100% de trazabilidad

---

## Documentación Proyecto
**Estado:** open

**Descripción:** Sin descripción

---

## Keep project dependencies updated
**Estado:** open

**Descripción:** Sin descripción

---

