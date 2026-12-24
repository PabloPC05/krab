# krab

Agregador bancario y gestor financiero personal autoalojado, escrito en **Rust** sobre un único archivo **SQLite**.

> **Estado:** especificación cerrada ([`SPEC.md`](SPEC.md)) — implementación pendiente (Hitos 1–4).

## Qué resuelve

- **Agregación bancaria en solo lectura (v1):**
  - **Enable Banking (PSD2):** CaixaBank / imagin, BBVA y Revolut.
  - **MyInvestor** y **Trade Republic** (conectores no oficiales aislados tras *features* de Cargo).
  - **Importador CSV/PDF** y **alta manual de efectivo**.
  - Previstos para v2: **bunq**, **Interactive Brokers** y **Binance**.
- **Ligero y portátil:** binario Rust con **un único archivo SQLite** (`rusqlite`), sin depender de PostgreSQL ni servidores externos de datasets.
- **Clasificación no destructiva en 3 capas:** movimientos originales inmutables, reglas JSON-AST y *overlays* manuales/`splits` con prioridad `manual bloqueado > reglas > IA (LLM)`.
- **Patrimonio completo en v1:** cuentas, posiciones de inversión, inmuebles (valoración, rentas, gastos recurrentes y amortización fiscal), hipotecas/préstamos e instantáneas diarias.
- **Integración opcional con [Atenea](https://github.com/PabloPC05/atenea):** referencias a correos y documentos (`c_…` / `f_…`) por contrato HTTP firmado + SSE (sin duplicar adjuntos ni abrir el SQLite de Atenea), cola *outbox* y push APNs delegado.
- **Fiscalidad desacoplada:** exportación JSON/CLI versionada (`FiscalExport` v1) para motores fiscales externos (como `quod`), sin meter reglas legales ni Catala en el núcleo.
- **Clientes y agentes:** web embebible (con autenticación propia y modo SSO opcional por cabecera confiable), app **iOS nativa en SwiftUI** (`UniFFI` + caché offline + WidgetKit con JSON mínimo en App Group) y servidor **MCP** nativo de solo lectura por defecto.

## Licencia y atribución

Licenciado bajo **`AGPL-3.0-only`** ([`LICENSE`](LICENSE)). `krab` se apoya en la lógica de conectores bancarios de [`finanze/finanze`](https://github.com/finanze/finanze) (`AGPL-3.0`) y en otras referencias documentadas en [`NOTICE.md`](NOTICE.md).

## Documentación

- [`SPEC.md`](SPEC.md): especificación maestra (arquitectura, esquema SQLite, contrato de Atenea, `FiscalExport`, `krab-mcp`, seguridad, estrategia de pruebas en 3 capas y hoja de ruta).
