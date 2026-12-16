# Corrección Crítica - Módulo SR15
## Problema: -365.87 USD con múltiples pérdidas de -6.00

---

## Diagnóstico del Problema

### Resultado anterior:
- **Balance:** -365.87 USD
- **Patrón:** Muchas pérdidas de -6.00 (MaxLossUSD), pocas ganancias pequeñas
- **Causa:** Entrada **demasiado anticipada** sin confirmación de rechazo real

### Error en la lógica:
```cpp
// LÓGICA ANTERIOR (pura anticipación)
if(inZone && accumOk) {
    g_sr15SignalReady = true;  // ❌ Entraba solo con acumulación
}
```

**Problema:** Entraba cuando el precio llegaba al nivel con momentum alcista, pero:
- El spike NO siempre ocurría
- El precio podía seguir subiendo atravesando el nivel
- No había confirmación de rechazo real
- Niveles débiles o rotos generaban señales falsas

---

## Solución Implementada

### 1. **Lógica Híbrida: Anticipación + Confirmación Inicial**

```cpp
// NUEVA LÓGICA (anticipación con confirmación)
if(inZone) {
    bool accumOk = SR15_CheckAccumulation(!isBoom);
    if(!accumOk) return;  // Sin acumulación = sin señal
    
    // ✅ REQUIERE confirmación inicial de rechazo:
    bool earlyReject = false;
    
    if(!isBoom) {  // CRASH/SELL
        double wickUp = m1H1 - MathMax(m1O1, m1C1);
        double range  = m1H1 - m1L1;
        bool redCandle   = (m1C1 < m1O1);              // Vela roja
        bool bigWick     = (wickUp > range * 0.3);     // Mecha superior 30%+
        bool priceDropped = (bid < m1H1 - zone * 0.3); // Precio cayó
        
        earlyReject = (redCandle || bigWick || priceDropped);
    }
    
    if(earlyReject) {
        g_sr15SignalReady = true;  // ✅ Entra con confirmación
    }
}
```

**Mejora:**
- ✅ Detecta acumulación (momentum hacia el nivel)
- ✅ Confirma rechazo inicial (vela roja, mecha superior, o caída)
- ✅ No entra si el precio sigue subiendo sin rechazo
- ✅ Timing optimizado: después de primer rechazo, antes del spike completo

---

### 2. **Filtro de Niveles Respetados**

```cpp
// Verificar que el nivel NO fue roto en las últimas 5 velas H1
bool recentlyRespected = true;
for(int r = 1; r <= MathMin(5, iBars(_Symbol, PERIOD_H1) - 1); r++) {
    double rC = iClose(_Symbol, PERIOD_H1, r);
    if(isR && rC > lvl + zone) { recentlyRespected = false; break; }
}
if(!recentlyRespected) continue;  // Descartar nivel roto
```

**Efecto:** Solo opera niveles que el precio ha respetado recientemente (últimas 5 horas H1).

---

### 3. **Filtros de Calidad Activados**

| Filtro | Estado | Efecto |
|--------|--------|--------|
| `SR15_UseTrendFilter` | ✅ **true** | Requiere precio bajo EMA50 M15 |
| `SR15_UseRsiFilter` | ✅ **true** | Requiere RSI ≥ 60 (sobrecompra) |
| `SR15_UseSpikeFilter` | ✅ **true** | Bloquea entrada tras spike reciente |

**Resultado:** Solo entradas de alta probabilidad con confluencia de factores.

---

### 4. **Parámetros Ajustados para Calidad**

| Parámetro | Valor | Justificación |
|-----------|-------|---------------|
| `SR15_MinTouches` | **3** | Niveles fuertes (antes: 2 = débiles) |
| `SR15_ReactionPts` | **100** | Reacción histórica significativa |
| `SR15_ZonePts` | **15** | Zona precisa (antes: 20 = muy amplia) |
| `SR15_GreenBarsMin` | **4** | Acumulación confirmada |
| `SR15_MaxTradesPerH1` | **1** | Máximo 1 entrada por hora (selectividad) |

**Efecto:** Menos entradas, mayor calidad.

---

### 5. **Límite de Trades por Hora**

```cpp
// Contador por hora H1
datetime currentH1_SR15 = (TimeCurrent() / 3600) * 3600;
if(g_sr15LastTradeH1 != currentH1_SR15) {
    g_sr15TradesThisH1 = 0;
}

if(g_sr15TradesThisH1 >= SR15_MaxTradesPerH1) {
    return;  // No más entradas esta hora
}
```

**Protección:** Evita sobreoperar el mismo nivel o niveles débiles.

---

## Comparación de Lógicas

### ANTES (Anticipación Pura)
```
Precio sube → 4+ velas verdes → Llega a nivel → ❌ ENTRA
                                               ↓
                                    Puede seguir subiendo
                                    Nivel débil = -6.00 USD
```

### AHORA (Anticipación + Confirmación)
```
Precio sube → 4+ velas verdes → Llega a nivel → Vela roja / mecha / caída
                                                        ↓
                                             ✅ ENTRA con rechazo inicial
                                             Nivel respetado + filtros OK
                                             Mayor probabilidad de spike
```

---

## Sistema de Validación por Capas

### Capa 1: Calidad del Nivel
- ✅ Mínimo 3 toques históricos
- ✅ Reacción histórica ≥ 100 pts
- ✅ Nivel respetado últimas 5 velas H1

### Capa 2: Momentum
- ✅ 4+ velas M1 de acumulación
- ✅ Precio en zona del nivel (±15 pts)

### Capa 3: Confirmación de Rechazo
- ✅ Vela roja M1, O
- ✅ Mecha superior ≥30%, O
- ✅ Precio cayó desde máximo

### Capa 4: Filtros de Confluencia
- ✅ Precio bajo EMA50 M15 (tendencia bajista)
- ✅ RSI M5 ≥ 60 (sobrecompra)
- ✅ Sin spike reciente (cooldown 3 min)

### Capa 5: Control de Riesgo
- ✅ Máximo 1 trade por hora H1
- ✅ SL monetario -6.00 USD
- ✅ Bloqueo de otros módulos cuando SR15 activo

---

## Resultados Esperados

### ✅ Menos pérdidas de -6.00
- No entra en niveles débiles o rotos
- Requiere confirmación de rechazo real
- Filtros de tendencia y RSI activos

### ✅ Mayor winrate
- Solo niveles de calidad (3+ toques, reacción 100+)
- Timing mejorado (rechazo inicial vs anticipación pura)
- Confluencia de factores (EMA + RSI + nivel fuerte)

### ✅ Control de sobreoperación
- Máximo 1 trade por hora H1
- Cooldown de 3 min tras spike
- Sistema de debug para monitoreo

---

## Monitoreo Post-Compilación

### Logs a verificar:
1. **Escaneo:** "SR15 Scan: X niveles validos encontrados"
   - Si X = 0 → Parámetros muy estrictos
   - Si X > 10 → Parámetros muy flojos

2. **Distancia:** "SR15: Nivel mas cercano [precio] a [dist] pts"
   - Monitorear si detecta niveles cercanos

3. **Acumulación:** "SR15: En zona [precio] pero sin acumulacion"
   - Si muy frecuente → Reducir `SR15_GreenBarsMin` a 3

4. **Rechazo:** "SR15: En zona [precio] con acumulacion pero sin rechazo inicial"
   - Normal, indica que está esperando confirmación

5. **Señal:** "SR15 SEÑAL LISTA: [descripción]"
   - Indica entrada inminente

6. **Entrada:** "SR15 SELL Ticket:[ID] [Trade 1/1 esta H1]"
   - Confirma ejecución y control de límite

7. **Bloqueo filtros:** "SR15 bloqueado: spikeOk=NO trendOk=OK rsiOk=NO"
   - Muestra qué filtro está bloqueando

---

## Ajustes Recomendados Según Resultados

### Si NO hay entradas en 4 horas:
```cpp
SR15_MinTouches = 2       // Relajar a 2 toques
SR15_ReactionPts = 80.0   // Reducir reacción requerida
SR15_UseTrendFilter = false  // Desactivar filtro EMA temporalmente
```

### Si hay muchas entradas perdedoras todavía:
```cpp
SR15_MinTouches = 4       // Aumentar a 4 toques (muy fuerte)
SR15_ReactionPts = 150.0  // Aumentar reacción requerida
SR15_GreenBarsMin = 5     // Más acumulación requerida
SR15_MaxTradesPerH1 = 1   // Ya en 1 (máximo control)
```

### Si hay pocas entradas pero buenas:
```cpp
// ✅ Configuración óptima encontrada, dejar como está
// Monitorear por 1 semana antes de ajustar
```

---

## Checklist de Implementación

- [x] Lógica híbrida implementada (anticipación + confirmación)
- [x] Filtro de niveles respetados agregado
- [x] Filtros de tendencia y RSI activados
- [x] Parámetros ajustados para calidad
- [x] Límite de 1 trade por hora H1
- [x] Sistema de debug completo
- [x] Sintaxis verificada (llaves balanceadas)
- [ ] Compilar en MetaEditor
- [ ] Probar en cuenta demo
- [ ] Monitorear logs 4-8 horas
- [ ] Ajustar parámetros según resultados
- [ ] Validar en cuenta real (si demo OK)

---

**Archivo:** `Est_crash_IA_completa.mq5`
**Fecha:** 2024
**Estado:** ✅ Listo para compilar y probar
