# Parra MCP

[English](#english) · [Español](#español)

## English

Connect your AI assistant to Parra’s public, read-only MCP demo to explore Bitcoin liquidation heatmaps and compare market snapshots.

**Server URL:** `https://demo.parra.ml/mcp`

### Connect

Add the URL as a remote HTTP MCP server in your client. For copy-and-paste setup in Claude Code, Codex, or Cursor, see the [connection guide](https://parra.ml/en/#conectar). Once connected, try asking your assistant what data is available.

### Try three prompts

1. Use `list_datasets` and `get_data_freshness` to tell me which BTC windows have recent data. Include UTC timestamps.
2. Using the latest 12-hour BTC snapshot, identify liquidation zones above and below the closing price. Tell me if the snapshot is unavailable.
3. If two 24-hour snapshots are available, compare them. Which price levels entered or left the highest-intensity group?

The demo serves snapshots, not live market data. Coverage varies by window. Check freshness before comparing results. See the [interactive preview](https://parra.ml/en/).

## Español

Conecta tu asistente de IA al MCP público de Parra, una demo de solo lectura para explorar mapas de liquidación de Bitcoin y comparar capturas del mercado.

**URL del servidor:** `https://demo.parra.ml/mcp`

### Conexión

Añade la URL como servidor MCP remoto por HTTP en tu cliente. Para copiar la configuración de Claude Code, Codex o Cursor, consulta la [guía de conexión](https://parra.ml/#conectar). Una vez conectado, pídele al asistente que te diga qué datos están disponibles.

### Tres consultas para empezar

1. Usa `list_datasets` y `get_data_freshness` para decirme qué ventanas de BTC tienen datos recientes. Incluye las fechas y horas en UTC.
2. Con la última captura de BTC de 12 horas, identifica las zonas de liquidación por encima y por debajo del precio de cierre. Avísame si la captura no está disponible.
3. Si hay dos capturas de 24 horas disponibles, compáralas. ¿Qué niveles de precio entraron o salieron del grupo de mayor intensidad?

La demo ofrece capturas, no datos de mercado en tiempo real. La cobertura varía según la ventana. Comprueba la fecha de los datos antes de comparar resultados. Puedes ver una [muestra interactiva](https://parra.ml/).
