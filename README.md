# Asistente 3 EA

La versión vigente es `Asistente 3 - TP Fijo.mq5` (v5.54). Incluye niveles 1–20 calculados como porcentaje del balance actual y protección SL opcional para todas las operaciones, sin importar el nivel.


## Novedades v5.54: riesgo por nivel y protección SL global

### Niveles 1–20

- El panel OPERAR muestra botones con **solo el número del nivel** (sin el porcentaje), desde el nivel 1 hasta `InpLevelsToShow` (1–20, predeterminado 20). Por ejemplo, si configuras 16, solo aparecen los niveles 1–16. El selector y la progresión automática quedan limitados a ese máximo; si luego reduces el valor, el nivel guardado se ajusta al nuevo límite.
- En las Entradas del EA puedes configurar `InpRiskPercentLevel1` … `InpRiskPercentLevel20`. Cada valor es un porcentaje independiente del **balance actual**; todos arrancan en 4.0% para conservar el riesgo inicial anterior. Ajusta cada nivel a tu plan antes de operar.
- El EA aumenta un nivel al detectar un cierre negativo; un cierre positivo sin SL protegido vuelve al nivel 1. Una salida positiva por SL protegido reduce tres niveles (o cuatro desde nivel 10), sin bajar de 1. Los niveles se limitan a 20. Como antes, si se ejecutan varias órdenes divididas, cada posición cerrada se evalúa individualmente.
- El importe del nivel se redondea hacia arriba a la unidad entera de la moneda de cuenta. El cálculo del lote usa `InpRiskDivPoints`; si no coincide con el SL de la orden, la pérdida real estimada puede diferir del importe objetivo. La pestaña CONFIG y el indicador “SI PIERDE” muestran esa proyección.

### Protección SL opcional en todos los niveles

`InpEnableProtectedSL` define el estado inicial (desactivado por defecto). También puedes activarlo o desactivarlo con el botón **SL PROTEGIDO** de OPERAR; el estado elegido se guarda para ese símbolo/magic entre reinicios. Activado, protege las posiciones existentes y nuevas de este EA (símbolo y magic actuales), sin importar su nivel: al alcanzar `InpActivationPoints`, mueve una sola vez el SL a `InpProtectedSL` puntos desde la entrada. No es un trailing continuo. Al apagar el botón, intenta restaurar el SL original de cada operación protegida; si el broker rechaza alguna modificación, avisa y reintenta en los siguientes ticks/temporizador.

## Novedad v5.51: lotaje redondeado hacia arriba

El resultado de `monto objetivo / (puntos divisor × valor por punto por lote)` se redondea **hacia
arriba al siguiente paso de volumen permitido por el broker**, no al siguiente lote entero:

- Paso `0.01`: `1.231 → 1.24`; `1.23 → 1.23`.
- Paso `0.001`: `0.1231 → 0.124`.
- Paso `0.25`: `1.26 → 1.50`.

Los múltiplos exactos se conservan (también cuando la división introduce ruido de coma flotante).
Se siguen respetando los límites de volumen: si el resultado queda debajo del mínimo se usa el mínimo;
si supera el máximo se limita al máximo y se muestra la advertencia correspondiente. El split conserva
el total calculado, sin redondear cada parte de nuevo hacia arriba.

**El redondeo hacia arriba puede aumentar el riesgo real respecto al importe objetivo.** Revisa
**SI PIERDE** para ver la pérdida estimada con el lote y el SL de la orden. El redondeo del importe
objetivo a la unidad monetaria superior no cambia.

## Novedades v5.50: reset, cierres manuales y diagnóstico

> Nota de compatibilidad: la descripción de sizing basada en máximo/capital base que sigue pertenecía a v5.50–v5.51. Desde v5.52 el tamaño se calcula con el porcentaje del nivel sobre el balance actual; el máximo/base quedan como estadísticas.

### Reiniciar el máximo histórico

En **CONFIG → Reiniciar máximo al balance actual**, confirma el aviso. El máximo pasa al
**balance actual de la cuenta** (no a la equidad ni a cero, salvo que el balance sea cero).
Por ejemplo: máximo 1,200, balance tras un retiro 800 → nuevo máximo 800; con riesgo del 4%,
el objetivo pasa de 48 a 32. Desde ese momento vuelve a subir cuando el balance supere el nuevo máximo.

- Recalcula el estado estadístico y refresca la interfaz, sin cerrar posiciones ni cambiar sus SL/TP. En v5.52 los lotes se calculan con el porcentaje del nivel sobre el balance actual.
- Se guarda en la variable global de cuenta y en `MQL5/Files/GQP_HWM_*.dat`.
- Se comparte entre símbolos y magic numbers de la misma cuenta/servidor/moneda **en el mismo terminal**.
  Los demás gráficos recogen el cambio en el siguiente tick/temporizador, incluso al guardar o salir.
- El máximo histórico y la antigua base de capital se conservan como estadísticas de compatibilidad; desde v5.52 no afectan el tamaño de los lotes por nivel.
- Actualiza **todas** las instancias de TP Fijo a la misma versión; una versión antigua no conoce la nueva sincronización.
- Si no puede guardar el respaldo en archivo, lo avisa; el valor queda en la variable global del terminal.

### Cerrar operaciones del par

En **POSIC.**, cada posición tiene **Cerrar** y cada pendiente tiene **Cancelar**. El botón
**CERRAR TODO [símbolo] (incl. pendientes)** cancela las pendientes y cierra las posiciones del par.
Todas estas acciones piden confirmación (la opción predeterminada es No).

**Alcance de los cierres manuales:** todas las operaciones del símbolo del gráfico, incluidas las
manuales y las de otros EA/magic numbers. **No toca otros símbolos.** Abarca pendientes LIMIT, STOP
y STOP LIMIT. Los cierres automáticos del viernes siguen limitados al símbolo + magic del EA.

El cierre individual usa el ticket completo, no el número de fila, para no cerrar otra operación
si cambia la lista. En cuentas *hedging* permite cerrar cada posición por separado; en cuentas
*netting* MetaTrader consolida las entradas del símbolo en una única posición y se cierra esa posición completa.
Los filtros de sesión y de entrada del viernes no bloquean estos cierres manuales, pero siguen siendo
necesarios conexión, permisos de trading y un mercado que permita ejecutarlos.

Un rechazo, una ejecución parcial o una solicitud todavía sin confirmar **no se anuncian como cierre total**.
El cierre del par intenta el resto de tickets y muestra un resumen con el último fallo; el registro
conserva el detalle de cada uno. Revisa POSIC. antes de repetir: no hay reenvíos automáticos y otro EA
podría volver a abrir operaciones por su cuenta.

### Por qué no abre una operación

La franja **ÚLTIMA ACCIÓN**, visible en todas las pestañas, muestra el resultado y conserva el último
mensaje mientras el EA está activo. Si no cabe, coloca el cursor sobre el texto para ver el mensaje
completo; también aparece en **Caja de herramientas → Expertos**.

Se comprueban permisos/Algo Trading, conexión, riesgo/lote, configuración del split, SL/TP positivos,
horario, cierre preventivo del viernes, dirección permitida y precio LIMIT (BUY debajo de ASK,
SELL encima de BID). Antes de enviar se ejecuta `OrderCheck`; los rechazos incluyen el motivo, código
MT5, error local y comentario del broker: margen insuficiente, mercado cerrado, volumen inválido,
SL/TP demasiado cercanos, modo de ejecución no admitido, etc.

En operaciones divididas, se valida que ninguna parte quede por debajo del mínimo antes de enviar.
Si falla una parte, o una entrada a mercado queda parcial/sin confirmar, se detiene el resto y se indica
cuántas solicitudes fueron aceptadas. **Las partes ya ejecutadas no se deshacen**: revisa POSIC. antes
de volver a pulsar BUY/SELL. La aceptación de una LIMIT significa que se colocó la pendiente, no que
ya se haya ejecutado.

El JSON añade `last_action_message`, `last_action_error` y `last_action_time` (hora del servidor como
entero `datetime` de MQL5). El texto se escapa para admitir comentarios del broker con comillas o saltos de línea.

### Instalación y validación

1. Abre **`Asistente 3 - TP Fijo.mq5`** en MetaEditor y compila con **F7**.
2. Usa el nuevo **`Asistente 3 - TP Fijo.ex5`** en los gráficos; el `Asistente 3.ex5` del repositorio
   corresponde a otra versión y **no** contiene estos cambios. `Asistente 3.mq5` tampoco se ha modificado. El archivo `.ex5` no se puede generar en este entorno.
3. Prueba primero en demo siguiendo [la lista de comprobación](tests/MT5_CHECKLIST.md).

Pruebas locales: `python -m unittest discover -s tests -v` (Python 3 y `g++`). Revisan contratos del
código y ejecutan funciones extraídas con API de terminal simulada. **No sustituyen la compilación
MQL5, el Strategy Tester ni las pruebas con el broker.** No se genera un `.ex5` en este entorno.

## Panel OPERAR

La barra superior muestra cinco cifras que se ven desde cualquier pestaña:

| Celda | Qué muestra |
|-------|-------------|
| RIESGO | Importe objetivo por operación (monto redondeado hacia arriba) |
| SI PIERDE | Pérdida estimada si salta el SL |
| SI GANA | Ganancia estimada si salta el TP |
| EQUIDAD | Equity actual de la cuenta |
| LOTE | Lotaje que se usará en la próxima operación |

La moneda de la cuenta se indica una sola vez, a la derecha de la barra de título. Los importes grandes se
abrevian (`100.0K`, `1.25M`) para que quepan en la celda. El valor de LOTE se pinta en naranja —y con `⚠`—
cuando el broker obliga a usar su lote mínimo o máximo.

Debajo, OPERAR muestra el riesgo activo del nivel seleccionado (`NIVEL N · RIESGO X% DEL BALANCE`), los
selectores 1–20, el precio para las órdenes LIMIT y los botones BUY / SELL / BUY LIMIT / SELL LIMIT.
Las pestañas CUENTA, POSIC. y CONFIG se mantienen.

## Riesgo porcentual por nivel

Cada nivel tiene su propio porcentaje editable en las Entradas (`InpRiskPercentLevel1` a `InpRiskPercentLevel20`). El monto objetivo se calcula como porcentaje del **balance actual**, nunca de la equidad ni del máximo histórico. Por ejemplo, con balance 1,000 y nivel 3 en 2.5%, el objetivo de riesgo de ese nivel es 25 (antes del redondeo hacia arriba a la unidad monetaria).

Los veinte niveles comienzan en 4.0% para mantener el ajuste previo. **No es una progresión de riesgo automática:** configura los porcentajes que quieras para cada nivel. Cambiar el nivel desde OPERAR selecciona su porcentaje; el selector y el nivel activo se conservan al reiniciar.

El lote se calcula con `InpRiskDivPoints` y el valor por punto del símbolo. El divisor puede diferir de `InpSL_Points`, por lo que el riesgo monetario objetivo y la pérdida proyectada al SL podrían diferir. Revisa las cifras **RIESGO**, **SI PIERDE** y la pestaña CONFIG. El lote mínimo/máximo del broker también puede hacer que la pérdida proyectada exceda el objetivo.

La base histórica configurable (`InpRiskBaseMode` / `InpBaseCapital`) ya no determina los lotes de los niveles; se conserva para las estadísticas de máximo/base y compatibilidad con los respaldos. El dimensionamiento por nivel usa siempre el balance actual.

## Base histórica

El máximo balance, el capital de referencia y el botón para reiniciar el máximo siguen guardándose como estadísticas auxiliares. No cambian el importe objetivo por nivel, que siempre es porcentaje del balance actual. El máximo se conserva entre reinicios y entre gráficos de la misma cuenta; el panel CONFIG lo muestra como dato informativo.

## Horarios y cierres

En las propiedades del EA (MetaTrader → Entradas):

- `InpUseSessionFilter`: activa el horario de sesión (desactivado de forma predeterminada para no bloquear entradas sin configuración).
- `InpSessionStart` / `InpSessionEnd`: horario diario en hora del servidor del broker, formato `HH:MM`. Fuera de ese horario no permite abrir operaciones nuevas. Al terminar, elimina las órdenes BUY LIMIT y SELL LIMIT creadas por este EA; deja abiertas las posiciones que ya estén activas. Admite sesiones que cruzan medianoche.
- `InpCloseBeforeFridayMarketEnd`: cierra las posiciones de este EA y cancela sus órdenes pendientes LIMIT y STOP (incluidos STOP LIMIT) el viernes.
- `InpFridayCloseMinutes`: por defecto, 30 minutos antes del último cierre de sesión del símbolo publicado por el broker. Si MetaTrader no informa el horario, usa `InpFridayMarketCloseFallback` (por defecto `23:59`, hora del servidor).

Los cierres automáticos solo abarcan el símbolo del gráfico y el `InpMagicNumber` de esta instancia; no modifican operaciones ajenas al EA. El terminal debe permanecer abierto, con el EA activo y el trading algorítmico permitido para que el temporizador ejecute los cierres.

## JSON para el dashboard

El estado exportado (`GQP_*_state.json`) incluye `current_level`, `levels_to_show`, `level_risk_percent`, `risk_base_mode: current_balance`,
`risk_base` (balance actual), `trailing_stop` y los puntos de activación/protección. `lots_mode` vale
`from_level_percent_of_current_balance`. Los campos históricos `risk_base_capital` y
`risk_base_start_balance` se conservan por compatibilidad, pero no dimensionan los lotes de nivel.
`expected_loss_percent_balance` muestra la pérdida proyectada como porcentaje del balance actual. El riesgo
es de solo lectura para el dashboard: cualquier intento de cambiarlo por comando se ignora.
