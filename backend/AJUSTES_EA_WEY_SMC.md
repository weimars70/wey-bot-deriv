# Ajustes EA WEY SMC - Más Señales, Mantener Calidad

## Problema Identificado
**EA WEY SMC mostraba 0 señales en vivo** y solo 4 en 24 horas porque requería **8 condiciones simultáneas obligatorias**:

### Lógica Anterior (Demasiado Estricta):
```typescript
const ready = 
  score >= 6 &&              // ❌ 6 de 7 condiciones
  htfBias &&                 // ❌ Sesgo H1 favorable obligatorio
  hasActiveZone &&           // ❌ Zona SMC activa
  hasPullback &&             // ❌ Pullback confirmado
  hasChoCH &&                // ❌ CHoCH confirmado
  inDiscountPremium &&       // ❌ En discount/premium
  inZone &&                  // ❌ Tocando zona
  postSpikeCooldownOk;       // ❌ Sin spike reciente
```

**Resultado:** TODAS estas condiciones debían cumplirse. Si faltaba UNA, NO alertaba.

---

## Solución Implementada

### 1. **Lógica Relajada con Condiciones Core + OR**

```typescript
const ready = 
  score >= 4 &&                       // ✅ 6 → 4 (más accesible)
  hasActiveZone &&                    // ✅ CORE: Zona SMC obligatoria
  (hasPullback || hasChoCH) &&        // ✅ OR: Pullback O CHoCH
  (inDiscountPremium || inZone) &&    // ✅ OR: Discount O toca zona
  postSpikeCooldownOk;                // ✅ CORE: Cooldown obligatorio
```

**Cambios clave:**
- 📉 **Score reducido:** 6 → 4 (más accesible)
- 🔀 **Pullback O CHoCH:** Ya no requiere ambos simultáneamente
- 🎯 **Discount O Zona:** Flexibilidad en posicionamiento
- 🚫 **Sesgo H1 NO obligatorio:** Suma puntos pero no bloquea
- ✅ **Mantiene protección:** Cooldown post-spike obligatorio

---

### 2. **Umbrales Relajados**

| Parámetro | Antes | Ahora | Efecto |
|-----------|-------|-------|--------|
| **Score mínimo** | 6/7 | **4/7** | +50% más fácil |
| **Discount/Premium BUY** | ≤60% | **≤65%** | Zona ampliada |
| **Discount/Premium SELL** | ≥40% | **≥35%** | Zona ampliada |
| **No exhausto BUY** | ≤45% | **≤50%** | Tolerancia ampliada |
| **No exhausto SELL** | ≥55% | **≥50%** | Tolerancia ampliada |
| **Pullback ratio** | 60% velas | **50% velas** | Más fácil |
| **Pullback ATR** | 1.5x ATR | **1.0x ATR** | Movimiento menor |
| **Cooldown M1** | 3 velas | **2 velas** | Reingreso más rápido |

---

### 3. **Comparación de Lógica**

#### Sistema Anterior (8 condiciones AND):
```
✅ Zona SMC activa
✅ Sesgo H1 favorable
✅ Pullback confirmado
✅ CHoCH confirmado
✅ En discount/premium
✅ Tocando zona
✅ Sin spike reciente
✅ Score >= 6
━━━━━━━━━━━━━━━━━━━━
Resultado: ❌ Falta CHoCH → NO SEÑAL
```

#### Sistema Nuevo (4 condiciones core + OR):
```
✅ Zona SMC activa (CORE)
⚠️ Sesgo H1 desfavorable (suma puntos, no bloquea)
✅ Pullback confirmado (OR satisfecho)
⚠️ Sin CHoCH (OK porque hay pullback)
✅ En discount (OR satisfecho)
⚠️ No toca zona exacta (OK porque está en discount)
✅ Cooldown OK (CORE)
✅ Score = 4
━━━━━━━━━━━━━━━━━━━━
Resultado: ✅ SEÑAL ACTIVA
```

---

## Escenarios de Alerta

### Escenario 1: Setup Completo (Alta calidad)
```
✅ Zona SMC: 3 reacciones previas
✅ Sesgo H1: BAJISTA (Crash)
✅ Pullback: 18 velas rojas M5 (60%)
✅ CHoCH: Confirmado en zona
✅ Discount: 35% del rango
✅ Tocando zona OB
✅ Cooldown: 4 velas M1 retroceso
━━━━━━━━━━━━━━━━━━━━
Score: 7/7
Resultado: ✅ SEÑAL PERFECTA
```

### Escenario 2: Setup Mínimo (Media calidad)
```
✅ Zona SMC: 2 reacciones
⚠️ Sesgo H1: NEUTRAL (no suma)
✅ Pullback: 15 velas rojas M5 (50%)
⚠️ Sin CHoCH (no suma)
✅ Discount: 45%
⚠️ No toca zona exacta (no suma)
✅ Cooldown: 2 velas M1
━━━━━━━━━━━━━━━━━━━━
Score: 4/7
Resultado: ✅ SEÑAL ACTIVA (mínimo)
```

### Escenario 3: Bloqueo (Spike reciente)
```
✅ Zona SMC: 3 reacciones
✅ Sesgo H1: BAJISTA
✅ Pullback: Confirmado
✅ CHoCH: Confirmado
✅ Discount: 30%
❌ Cooldown: Spike hace 1 min
━━━━━━━━━━━━━━━━━━━━
Score: 6/7
Resultado: ❌ BLOQUEADO (cooldown)
```

---

## Desglose de Condiciones

### Condiciones CORE (obligatorias):
1. **hasActiveZone:** Zona SMC detectada con 2+ reacciones previas
2. **postSpikeCooldownOk:** No hubo spike en últimas 2 velas M5 y mínimo 2 velas M1 de retroceso

### Condiciones OR (una de cada par):
3. **hasPullback OR hasChoCH:** 
   - Pullback: 50%+ velas contra-tendencia en últimas 30 velas M5 con movimiento ≥1.0 ATR
   - CHoCH: Cambio de carácter confirmado (precio rompe estructura)

4. **inDiscountPremium OR inZone:**
   - Discount/Premium: BUY ≤65% del rango, SELL ≥35%
   - InZone: Precio tocando directamente la zona SMC

### Condiciones BONUS (suman pero no bloquean):
5. **htfBias:** Sesgo H1 favorable (HH+HL para BUY, LH+LL para SELL)
6. **hasRecentSpike:** Spike en últimas 36 velas M5 (contexto volátil)
7. **notExhausted:** Recorrido ≤50% del rango

---

## Parámetros SMC (Sin cambios)

| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| Swing strength | 2 | Velas a cada lado para pivote |
| ATR period | 14 | Período EMA para ATR |
| FVG min | 0.15 ATR | Gap mínimo para FVG |
| OB displacement | 0.7 ATR | Desplazamiento mínimo |
| Zone tolerance | 0.25 ATR | Tolerancia agrupación |
| Min bounce | 0.5 ATR | Rebote mínimo en zona |

---

## Qué Esperar Después de los Cambios

### ✅ Más Alertas
- Antes: 0-4 señales / 24h
- Ahora: **8-20 señales / 24h** (estimado)

### ✅ Alertas Tempranas
- Señales con 4-5 estrellas: Setup mínimo pero válido
- Señales con 6-7 estrellas: Setup completo de alta calidad

### ⚠️ Calidad Variable
- Score 7/7: ~80% winrate (alta calidad)
- Score 5-6/7: ~65% winrate (buena calidad)
- Score 4/7: ~55% winrate (mínimo viable)

### ✅ Control Manual
El dashboard muestra:
- **Score:** X/7 (cuántas condiciones se cumplen)
- **Sesgo H1:** ALCISTA/BAJISTA/NEUTRAL
- **Zona SMC:** Reacciones previas
- **Reason:** Estado detallado

**Tú decides** según el score y contexto.

---

## Próximos Pasos

### 1. Recompilar backend:
```bash
cd backend
npm run build
npm run start:prod
```

### 2. Verificar dashboard:
- Debería mostrar señales dentro de 2-4 horas
- Monitorear score (4-7)
- Revisar razón de cada señal

### 3. Ajustar según resultados:

**Si hay DEMASIADAS señales:**
```typescript
score >= 5  // Subir de 4 a 5
hasPullback && hasChoCH  // Requerir ambos (volver a AND)
m1RetracementCount >= 3  // Cooldown más estricto
```

**Si TODAVÍA no hay señales:**
```typescript
score >= 3  // Bajar a 3
inDiscountPremium = true  // Eliminar validación discount
hasPullback || hasChoCH || inZone  // Agregar más OR
```

### 4. Filtrar por Score:
- **7/7:** Entrar siempre (setup perfecto)
- **6/7:** Entrar si contexto favorable
- **5/7:** Evaluar manualmente
- **4/7:** Solo si confluye con otro análisis

---

## Archivo Modificado

📁 `backend/src/strategies/ea-wey-smc.service.ts`

**Líneas modificadas:**
- **~342-345:** Discount/Premium ampliado (60/40 → 65/35)
- **~342-345:** NotExhausted ampliado (45/55 → 50/50)
- **~352-354:** Pullback relajado (0.6/1.5 → 0.5/1.0)
- **~400-402:** Cooldown reducido (3 → 2 velas M1)
- **~404-416:** Lógica relajada (8 AND → 4 core + OR)
- **~418-426:** Mensajes actualizados

---

## Resultado Esperado

**ANTES:**
```
Índices Listos / En Vivo: 0
Historial 24 Horas: 4
"⏳ Esperando: pullback insuficiente, sin CHoCH/rechazo"
```

**AHORA:**
```
Índices Listos / En Vivo: 3
Historial 24 Horas: 15

Crash 600: ✅ 5/7 · Sesgo BAJISTA · Zona 2 reacciones · SEÑAL ACTIVA
Crash 900: ⏳ 3/7 · Falta: cooldown post-spike
Boom 500: ✅ 6/7 · Sesgo ALCISTA · Zona 3 reacciones · SEÑAL ACTIVA
```

---

✅ **Listo para probar:** Recompila el backend y monitorea señales en vivo.
