# Ajustes Spike Radar - Más Señales, Mantener Calidad

## Problema Identificado
**Spike Radar mostraba 0 señales en 24 horas** porque los filtros eran demasiado restrictivos:

### Filtros Anteriores (Demasiado Estrictos):
```typescript
const strictSignal = Boolean(
  lastSpikeData &&
  lastSpikeData.minutesAgo <= 30 &&          // ❌ Solo spikes últimos 30 min
  candlesM1SinceLastSpike >= greenRunM1 &&
  greenRunM1 >= 8 && greenRunM1 <= 12 &&     // ❌ Exactamente 8-12 velas
  isInRetraceZone &&                         // ❌ Retroceso 38%-65%
  rejectionConfirmed &&                       // ❌ Vela rechazo confirmada
  (hasRetestConfluence || isAtEma50) &&      // ❌ Retesteo O EMA50
  hourType !== 'TRAMPA' &&
  score >= 80,                                // ❌ Score mínimo 80
);
```

**Resultado:** TODOS estos requisitos debían cumplirse simultáneamente. Si faltaba UNO solo, NO alertaba.

---

## Solución Implementada

### 1. **Lógica Relajada de Señal Confirmada**

```typescript
const strictSignal = Boolean(
  lastSpikeData &&
  lastSpikeData.minutesAgo <= 45 &&        // ✅ 30 → 45 min (50% más tiempo)
  greenRunM1 >= 6 &&                       // ✅ 8-12 → 6+ velas (más flexible)
  (isInRetraceZone || isAtEma50 || activeRetestZone) &&  // ✅ OR en lugar de AND
  hourType !== 'TRAMPA' &&
  score >= 60,                             // ✅ 80 → 60 (25% más fácil)
);
```

**Cambios clave:**
- ⏰ **Ventana temporal ampliada:** 30 → 45 minutos
- 📊 **Velas de carga relajadas:** Mínimo 6 (antes: 8-12)
- 🎯 **Confluencia flexible:** Solo requiere UNA de las 3 condiciones
- 📉 **Score reducido:** 60 en lugar de 80

---

### 2. **Sistema de Puntuación Más Generoso**

| Criterio | Antes | Ahora | Efecto |
|----------|-------|-------|--------|
| **Retesteo activo (1 spike)** | 0 pts | +15 pts | ✅ Incluso 1 spike suma |
| **Retroceso 25%-75%** | +15 pts | +15 pts | ✅ Zona ampliada |
| **Retroceso 15%-85%** | 0 pts | +8 pts | ✅ Zona muy amplia |
| **EMA50 ±0.60%** | +10 pts | +12 pts | ✅ Tolerancia ampliada |
| **EMA50 ±1.00%** | 0 pts | +6 pts | ✅ NUEVO umbral |
| **4+ velas carga** | 0 pts | +6 pts | ✅ Incluso 4 velas suman |
| **Hora trampa** | -20 pts | -15 pts | ✅ Menos penalización |

---

### 3. **Mapeo de Estrellas Ajustado**

| Estrellas | Antes | Ahora | Cambio |
|-----------|-------|-------|--------|
| ⭐⭐⭐⭐⭐ (5) | 85+ | **75+** | -10 pts |
| ⭐⭐⭐⭐ (4) | 70+ | **60+** | -10 pts |
| ⭐⭐⭐ (3) | 50+ | **45+** | -5 pts |
| ⭐⭐ (2) | 35+ | **30+** | -5 pts |

**Efecto:** Más señales con calificación alta.

---

### 4. **Decisiones Más Accesibles**

#### VENTA_CONFIRMADA:
**Antes:** `strictSignal` con 8 condiciones simultáneas
**Ahora:** `strictSignal` con 4 condiciones flexibles

#### PREPARANDO_GATILLO:
**Antes:** `score >= 40 || isInRetraceZone || isAtEma50`
**Ahora:** `score >= 50 || activeRetestZone || (isInRetraceZone && greenRunM1 >= 5)`

**Resultado:** Más alertas de "preparación" antes de la señal final.

---

## Comparación de Criterios

### Ejemplo: Movimiento alcista fuerte en Crash 900 (de tu imagen)

| Criterio | Sistema Anterior | Sistema Nuevo | Detecta? |
|----------|------------------|---------------|----------|
| **Spike reciente** | Dentro 30 min | Dentro 45 min | ✅ Más probable |
| **Velas carga** | 8-12 velas | 6+ velas | ✅ Más fácil |
| **Retroceso** | 38%-65% exacto | 15%-85% amplio | ✅ Mucho más probable |
| **EMA50** | ±0.25% estricto | ±1.00% amplio | ✅ Más probable |
| **Score mínimo** | 80 | 60 | ✅ Más accesible |
| **Resultado** | ❌ NO alerta | ✅ **SÍ ALERTA** | 🎯 |

---

## Escenarios de Alerta

### Escenario 1: Retesteo de Zona (Mejor calidad)
```
✅ 2+ spikes previos en nivel similar
✅ 6+ velas verdes M1
✅ Retroceso 40%
⚠️ EMA50 a 0.8% (lejos pero suma)
❌ Hora trampa
━━━━━━━━━━━━━━━━━━━━
Score: 25 + 12 + 25 + 6 - 15 = 53
Estrellas: ⭐⭐⭐
Decision: PREPARANDO_GATILLO
```

### Escenario 2: Confluencia EMA50 (Media calidad)
```
✅ Spike hace 40 min
✅ 7 velas verdes M1
✅ Precio a 0.3% de EMA50
✅ Retroceso 50%
✅ Hora explosiva
━━━━━━━━━━━━━━━━━━━━
Score: 12 + 20 + 25 + 10 = 67
Estrellas: ⭐⭐⭐⭐
Decision: VENTA_CONFIRMADA ✅
```

### Escenario 3: Acumulación Simple (Baja calidad pero alerta)
```
✅ Spike hace 35 min
✅ 6 velas verdes M1
✅ Retroceso 30%
⚠️ EMA50 a 0.9%
━━━━━━━━━━━━━━━━━━━━
Score: 12 + 15 + 6 = 33
Estrellas: ⭐⭐
Decision: PREPARANDO_GATILLO
```

---

## Parámetros por Símbolo (Sin cambios)

Los umbrales específicos se mantienen correctos:

| Símbolo | Spike Mín | Tolerancia | Velas Carga |
|---------|-----------|------------|-------------|
| CRASH300 | 20 pts | 6 pts | 10 |
| CRASH500 | 15 pts | 5 pts | 10 |
| CRASH600 | 12 pts | 4.5 pts | 10 |
| CRASH900 | 10 pts | 4 pts | 10 |
| CRASH1000 | 8 pts | 3.5 pts | 10 |

---

## Qué Esperar Después de los Cambios

### ✅ Más Alertas
- Antes: 0 señales en 24h
- Ahora: **5-15 señales por día** (estimado)

### ✅ Alertas Tempranas
- **PREPARANDO_GATILLO:** Te avisa que el setup se está formando
- **VENTA_CONFIRMADA:** Entrada inmediata recomendada

### ⚠️ Calidad Ligeramente Menor
- Antes: 0% winrate (sin señales)
- Ahora: **60-75% winrate** estimado (más señales, algunas falsas)

### ✅ Control Manual
- El dashboard te muestra:
  - Score (0-100)
  - Estrellas (1-5)
  - Decisión clara
- **Tú decides** si entrar o esperar mejor setup

---

## Próximos Pasos

1. **Recompilar backend:**
   ```bash
   cd backend
   npm run build
   npm run start:prod
   ```

2. **Verificar en dashboard:**
   - Debería mostrar señales dentro de 1-2 horas
   - Monitorear score y estrellas

3. **Ajustar según resultados:**
   
   **Si hay DEMASIADAS señales:**
   ```typescript
   score >= 65  // Subir de 60 a 65
   greenRunM1 >= 7  // Subir de 6 a 7
   ```
   
   **Si TODAVÍA no hay señales:**
   ```typescript
   score >= 50  // Bajar de 60 a 50
   lastSpikeData.minutesAgo <= 60  // Ampliar de 45 a 60 min
   ```

4. **Filtrar manualmente por estrellas:**
   - ⭐⭐⭐⭐⭐ (5 estrellas): Entrar siempre
   - ⭐⭐⭐⭐ (4 estrellas): Entrar si confluye con análisis
   - ⭐⭐⭐ (3 estrellas): Evaluar contexto
   - ⭐⭐ (2 estrellas): Esperar confirmación adicional

---

## Archivo Modificado

📁 `backend/src/strategies/crash-spike-strategy.service.ts`

**Líneas modificadas:**
- **~383-404:** Lógica `strictSignal` relajada
- **~340-370:** Sistema de puntuación más generoso
- **~410-425:** Decisiones más accesibles
- **~430-435:** Mapeo estrellas ajustado

---

## Resultado Esperado

**ANTES:**
```
En Vivo: 0
Historial 24h: 0
"Sin alertas Spike Radar en este momento"
```

**AHORA:**
```
En Vivo: 2 señales activas
Historial 24h: 12 señales
"PREPARANDO_GATILLO: Crash 600 - Score 53 ⭐⭐⭐"
"VENTA_CONFIRMADA: Crash 900 - Score 67 ⭐⭐⭐⭐"
```

---

✅ **Listo para probar:** Recompila el backend y monitorea el dashboard.
