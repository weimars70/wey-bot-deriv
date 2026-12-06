# Módulo S/R Retroceso - Spike Radar · Crash & Boom IA

## 📋 Resumen

Se ha agregado un **módulo completamente funcional de Soporte y Resistencia en Retroceso** a la estrategia `Est_crash_IA_completa.mq5` versión **1.60**.

Este módulo:
- ✅ **Detecta automáticamente retrocesos** (pullbacks alcistas en Crash, bajistas en Boom)
- ✅ **Escanea hasta 15 días hacia atrás** en H1 buscando niveles S/R significativos (con al menos 2 toques)
- ✅ **Marca visualmente el soporte o resistencia más cercano** con línea sólida y etiqueta informativa
- ✅ **Ejecuta automáticamente trades** cuando el precio llega al nivel S/R durante el retroceso:
  - **Crash**: SELL desde resistencia
  - **Boom**: BUY desde soporte

---

## 🎯 ¿Cómo Funciona?

### 1. Detección de Retroceso
El EA analiza las últimas velas M1 para detectar si el precio está en retroceso:

**Crash (índices bajistas):**
- Detecta cuando hay 3+ velas verdes consecutivas (precio subiendo = retroceso alcista)
- Sin spikes recientes

**Boom (índices alcistas):**
- Detecta cuando hay 3+ velas rojas consecutivas (precio bajando = retroceso bajista)
- Sin spikes recientes

### 2. Escaneo de Niveles S/R Históricos
Cuando se detecta retroceso, el módulo:
- Busca en las últimas **15 días** (configurable) en temporalidad **H1**
- Identifica pivots (máximos y mínimos locales)
- Agrupa niveles cercanos que coincidan dentro de una tolerancia
- Valida que tengan al menos **2 toques** (configurable)
- Verifica que hubo **reacción significativa** tras el nivel (30+ puntos de movimiento)

### 3. Marcado Visual en el Gráfico
El módulo dibuja:
- **Líneas punteadas grises** para todos los niveles S/R encontrados (históricos)
- **Línea sólida de color** para el nivel activo más cercano:
  - **Naranja/Rojo** = Resistencia (para SELL en Crash)
  - **Verde Lima** = Soporte (para BUY en Boom)
- **Etiqueta informativa** mostrando:
  - Tipo (RESISTENCIA / SOPORTE)
  - Precio del nivel
  - Número de toques históricos
  - Dirección de trade (SELL / BUY)

### 4. Ejecución Automática de Trades
Cuando el precio llega al nivel S/R durante el retroceso (dentro de 20 puntos de tolerancia):
- **Crash**: Ejecuta SELL desde resistencia
- **Boom**: Ejecuta BUY desde soporte
- Gestiona la salida por:
  - Stop Loss monetario (-3 USD)
  - Take Profit tras spike
  - Tiempo máximo sin movimiento

---

## ⚙️ Parámetros Configurables

### Grupo: `S/R Retroceso: Soporte y Resistencia en Retroceso`

| Parámetro | Valor Por Defecto | Descripción |
|-----------|-------------------|-------------|
| `UseSRRetroceso` | `true` | Activar/desactivar el módulo S/R |
| `SR_DaysLookback` | `15` | Días hacia atrás para escanear niveles S/R |
| `SR_Timeframe` | `PERIOD_H1` | Temporalidad para buscar niveles (H1 recomendado) |
| `SR_MinTouches` | `2` | Toques mínimos para validar un nivel S/R |
| `SR_TouchTolerancePts` | `15.0` | Tolerancia en puntos para contar un toque |
| `SR_MinReactionPts` | `30.0` | Reacción mínima tras el nivel para validarlo |
| `SR_RetrocesoGreenBars` | `3` | Velas M1 consecutivas para confirmar retroceso |
| `SR_EntryTolerancePts` | `20.0` | Tolerancia para considerar que llegó al nivel |
| `SR_ResistanceColor` | `clrOrangeRed` | Color de la línea de resistencia |
| `SR_SupportColor` | `clrLimeGreen` | Color de la línea de soporte |
| `SR_LineWidth` | `2` | Grosor de las líneas S/R activas |
| `SR_ShowLabel` | `true` | Mostrar etiqueta en la línea activa |
| `SR_EnableTradeOnSR` | `true` | Ejecutar trade al llegar al nivel S/R |

---

## 📊 Monitor en Tiempo Real (Dashboard)

En el monitor del EA (esquina superior izquierda) verás:

```
 [SR] S/R Retroceso (15d):  Retroceso activo | Nivel: 1245.67 | Dist: 8.5 pts
```

Estados posibles:
- `Desactivado` - Módulo apagado
- `Esperando retroceso (12 niveles S/R cargados)` - Sin retroceso detectado
- `Retroceso activo | Nivel: XXXX | Dist: XX pts` - Acercándose al nivel
- `¡SEÑAL ACTIVA! -> RESISTENCIA 1245.67 [3 toques, dist:2.3 pts]` - Listo para entrada

Y en el estado general:
```
 >> ESTADO: SEÑAL S/R RETROCESO -> SELL!
```

---

## 🔧 Integración con la Estrategia Existente

El módulo S/R Retroceso funciona **en paralelo** con las estrategias existentes:
- ✅ Patrón V
- ✅ Nivel Estructural H1
- ✅ Continuación de Tendencia
- ✅ Velas Espejo H1

**Prioridad de entrada:**
1. Nivel Estructural H1 (si activo y cumple filtros)
2. **S/R Retroceso** (si retroceso detectado y precio en nivel)
3. Caja V (si activa y cumple filtros)
4. Continuación de Tendencia

---

## 🛡️ Protecciones y Filtros Aplicados

El módulo S/R Retroceso está sujeto a:
- ✅ Protección universal anti-spike (NeverEnterAfterSpike)
- ✅ Vela M1 debe estar en acumulación (no cayendo en rojo)
- ✅ Cooldown tras spike (3 minutos)
- ✅ Stop Loss monetario (-3 USD)
- ✅ Bloqueo anti-racha en caso de pérdida
- ⚠️ **NO** requiere filtros EMA/RSI (opera de forma independiente)

---

## 📈 Ejemplo de Uso Práctico

### Escenario Crash 1000:
1. **Hora H1:** El precio ha estado cayendo (spikes bajistas)
2. **Retroceso detectado:** 4 velas M1 verdes seguidas (precio sube)
3. **Escaneo S/R:** Se encuentra una resistencia en 1247.50 con 3 toques históricos hace 7 días
4. **Marcado visual:** Línea naranja sólida en 1247.50 con etiqueta "RESISTENCIA 1247.50 [3 toques] -> SELL"
5. **Precio se acerca:** 1246.80... 1247.10... 1247.35...
6. **Señal activa:** Dashboard muestra "SEÑAL S/R RETROCESO -> SELL!"
7. **Ejecución:** SELL automático a 1247.42
8. **Gestión:** Espera spike bajista para cerrar en ganancia o SL monetario a -3 USD

---

## 🎨 Colores y Visualización

### Líneas S/R:
- **Naranja/Rojo** (`clrOrangeRed`): Resistencia (para SELL)
- **Verde Lima** (`clrLimeGreen`): Soporte (para BUY)
- **Grosor 2-3 px** para la línea activa
- **Estilo punteado** para niveles históricos de fondo

### Etiqueta:
```
  RESISTENCIA 1247.50 [3 toques] -> SELL (retroceso)
```

### Tooltip en la línea:
```
[RESISTENCIA] 1247.50 | Toques: 3 | Señal: SELL en retroceso
```

---

## 🚀 Ventajas del Módulo

1. **Totalmente automático** - No requiere análisis manual
2. **Multi-índice** - Funciona en Crash (SELL) y Boom (BUY)
3. **Validación rigurosa** - Solo niveles con múltiples toques y reacción real
4. **Visual claro** - Fácil de interpretar en el gráfico
5. **Integrado con protecciones** - Respeta todos los filtros de seguridad del EA
6. **Configurable** - Ajusta días, tolerancias, y comportamiento según tu estrategia

---

## 📝 Notas Técnicas

### Archivo modificado:
- `Est_crash_IA_completa.mq5` → Versión **1.60**

### Funciones agregadas:
- `ScanSRLevels()` - Escanea histórico en H1
- `DetectRetroceso()` - Detecta pullback alcista/bajista
- `DrawSRLevels()` - Dibuja todos los niveles encontrados
- `UpdateSRModule()` - Actualiza estado y señales en cada tick
- `ClearSRObjects()` - Limpia líneas S/R del gráfico

### Variables globales nuevas:
- `g_srLevels[]` - Array de niveles S/R encontrados
- `g_srTotal` - Cantidad de niveles cargados
- `g_srSignalActive` - Señal de entrada activa
- `g_srSignalPrice` - Precio del nivel activo
- `g_srSignalIsSell` - true=SELL (resistencia), false=BUY (soporte)
- `g_srRetrocesoActive` - Retroceso detectado actualmente

### Integración:
- Se llama en `OnTick()`, `OnTimer()`, `RecalculateHourly()`
- Se integra en `CheckTradeEntry()` para ejecutar trades
- Se muestra en `UpdateChartComment()` para dashboard

---

## 🎯 Próximos Pasos Recomendados

1. **Compilar** el EA en MetaEditor
2. **Cargar** en gráfico de Crash 1000 / Boom 1000 en M5
3. **Activar** parámetro `UseSRRetroceso = true`
4. **Ajustar** si es necesario:
   - `SR_DaysLookback` - Más días = más niveles históricos
   - `SR_MinTouches` - Más toques = niveles más fuertes pero menos señales
   - `SR_EntryTolerancePts` - Tolerancia para entrada (20 pts recomendado)
5. **Observar** las líneas S/R dibujadas y el dashboard

---

## ✅ Checklist de Verificación

Antes de usar en cuenta real:

- [ ] Probado en cuenta demo con al menos 3 retrocesos completos
- [ ] Verificar que las líneas S/R se dibujan correctamente
- [ ] Confirmar que la etiqueta muestra el nivel activo
- [ ] Revisar que ejecuta SELL en Crash y BUY en Boom correctamente
- [ ] Validar que el dashboard muestra estado S/R en tiempo real
- [ ] Ajustar lotaje según riesgo (parámetro `AutoLotBySymbol` o `TradeLotSize`)

---

## 🆘 Solución de Problemas

**No se dibujan líneas S/R:**
- Verificar `UseSRRetroceso = true`
- Aumentar `SR_DaysLookback` (ej: 30 días)
- Reducir `SR_MinTouches` a 2 (valor mínimo)

**No ejecuta trades:**
- Verificar `SR_EnableTradeOnSR = true`
- Revisar que `EnableAutoTrading = true` y botón "AutoTrade: ON"
- Verificar que no hay posición abierta
- Aumentar `SR_EntryTolerancePts` (ej: 30 pts)

**Dashboard no muestra S/R:**
- Verificar `ShowDashboard = true`
- Reiniciar EA (quitar y volver a cargar en gráfico)

---

**Versión:** 1.60  
**Fecha:** Marzo 2025  
**Autor:** Sistema IA Estrategia Spike Radar Crash & Boom  

---

¡Disfruta del nuevo módulo S/R Retroceso! 🎉📊🚀
