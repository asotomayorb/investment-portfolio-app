# Investment Portfolio App

Aplicación privada y local para monitorear una cartera de inversión. Esta primera entrega implementa **Stage 0** de la especificación V1.

## Alcance actual

- Dashboard de cartera en USD.
- Cartera inicial de 13 instrumentos: VT, SMH, BTCUSD, INDA, MSFT, NVDA, AVGO, GLD, URA, XLE, VHT, PLTR y QQQ.
- Pesos objetivo iniciales: activos 95% y efectivo 5%. El objetivo de efectivo es fijo en esta etapa.
- Edición de cantidades, costo promedio, tipo de activo, nombre y pesos objetivo.
- Cálculo de valor conocido, valor invertido y pesos actuales, incluyendo el efectivo en la tabla de asignación.
- Persistencia local en SQLite.
- Respaldo CSV con importación y exportación.
- Pruebas automatizadas y workflow CI.

## Advertencia sobre los datos demo

Los precios mostrados son **sintéticos e ilustrativos**. No son cotizaciones actuales ni datos históricos. La app no consulta proveedores externos, no se conecta a IBKR y no envía órdenes. Los instrumentos agregados manualmente sin precio demo se muestran como no valorados; la app indica que la valoración está incompleta en vez de inventar un precio.

## Requisitos

- Python 3.11 o superior.
- pip.

## Instalación y ejecución

Desde la raíz del repositorio:

```bash
python -m venv .venv
```

Activar el entorno:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows PowerShell**
```powershell
.venv\\Scripts\\Activate.ps1
```

Instalar dependencias y ejecutar:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

La aplicación se abrirá en el navegador local. La base de datos `portfolio.db` se crea automáticamente junto al código y queda excluida de Git.

## Uso básico

1. Edita las cantidades y los demás campos en la tabla.
2. Ingresa el efectivo disponible en USD.
3. Pulsa **Guardar cartera**. Los cambios quedan almacenados en SQLite.
4. Usa **Exportar cartera CSV** para crear un respaldo.
5. Para recuperar un respaldo, carga el CSV y pulsa **Validar e importar CSV**. En Android, el selector puede mostrar otros tipos de archivo porque se desactivó el filtro por extensión para evitar que algunos proveedores de documentos bloqueen la selección; el contenido se valida como CSV antes de importarlo.

Los pesos objetivo de los instrumentos deben sumar 95%, porque el efectivo mantiene un objetivo fijo de 5%. Las cantidades iniciales son cero: los pesos objetivo no representan posiciones reales.

## Pruebas

```bash
python -m pytest -q
```

GitHub Actions ejecuta las pruebas al hacer push a `main` y en pull requests dirigidos a `main`.

## Estructura

- `app.py`: interfaz Streamlit.
- `portfolio.py`: cartera inicial, validación, cálculos y CSV.
- `storage.py`: persistencia SQLite.
- `tests/`: pruebas de cálculos, validación, CSV y persistencia.
- `.github/workflows/tests.yml`: integración continua.

## Próximas etapas (no incluidas todavía)

- **Stage 1:** un proveedor de precios de referencia con fuente y timestamp.
- **Stage 2:** HH52 y ATR20W con validaciones de integridad histórica.
- **Stage 3:** conexión IBKR exclusivamente de lectura y conciliación.
- **Stage 4:** propuestas basadas en reglas solo tras aprobación y congelamiento explícito de reglas operativas.

No hay funciones de trading, apalancamiento, CFDs, margen ni envío de órdenes en esta versión.

## Bitácora de investigación — 2026-12-11

**Instrucción:** retomar Stage 1 únicamente como investigación documental. Toda alternativa debe ser gratuita permanentemente; descartar pruebas, créditos promocionales y funciones esenciales pagadas. No realizar consultas API, crear cuentas, descargar datos ni iniciar backtesting sin autorización y validación previa.

**Hallazgos:**

- **Twelve Data Basic:** precio publicado de $0, con 8 créditos API/minuto y 800/día. Sin embargo, la página de precios lo presenta para pruebas/proyectos personales y especifica uso interno no-display; el soporte indica que Basic es para evaluar la API y no está licenciado para uso comercial. No queda acreditado que permita alimentar de forma permanente la interfaz de esta aplicación. **No aprobado como proveedor de Stage 1.**
- **Market History:** ofrece gratuitamente los últimos 100 datos diarios para determinados pares spot de Binance, incluido BTCUSDT. El acceso al rango histórico completo requiere comprar barras (precio publicado desde $5 por millón). Por tanto, no cumple el requisito de historial completo 100% gratuito. Puede quedar como referencia limitada, no como fuente histórica aprobada.
- **BTCUSDT no equivale a BTC/USD:** es un par cotizado contra USDT y no debe sustituirse silenciosamente por BTC/USD.

**Fuentes consultadas:**
- Twelve Data pricing: https://twelvedata.com/pricing
- Twelve Data trial: https://support.twelvedata.com/en/articles/5335783-trial
- Twelve Data personal/commercial usage: https://support.twelvedata.com/en/articles/5332349-commercial-and-personal-usage
- Twelve Data terms: https://twelvedata.com/terms
- Market History crypto spot: https://getmarkethistory.com/data/crypto/spot

**Archivos modificados:** `README.md` únicamente.

**Estado:** [PENDIENTE: identificar fuentes de precios e históricos que sean gratuitas permanentemente y permitan el uso personal/local previsto, verificando cobertura de los 13 instrumentos y condiciones de licencia. No iniciar integración ni backtesting.]
