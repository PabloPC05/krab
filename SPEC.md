# Especificación Maestra — `krab`

> **Estado:** Especificación cerrada v1.0 (implementación no iniciada)  
> **Fecha:** 2026-12-24  
> **Licencia:** `AGPL-3.0-only` (ver [`LICENSE`](LICENSE) y [`NOTICE.md`](NOTICE.md))  
> **Lenguaje y almacenamiento:** Rust + **SQLite único** (`rusqlite` `bundled`, sin planes de PostgreSQL)

---

## 1. Propósito y principios de diseño

`krab` es un agregador bancario y gestor financiero personal autoalojado, diseñado para que cualquiera pueda desplegarlo en su propio servidor con bajo consumo de memoria, control total sobre sus datos y cero dependencia de nubes propietarias o servidores centrales de datasets.

Principios rectores:

1. **Solo lectura bancaria:** `krab` nunca ejecuta pagos, transferencias ni órdenes de compraventa hacia bancos o brókeres. Solo escribe en su propia base de datos SQLite (y, cuando corresponde, en su cola de salida hacia almacenamiento de adjuntos/APNs).
2. **Un archivo SQLite portátil:** toda la verdad estructurada vive en un único archivo SQLite (`rusqlite`), sin depender de PostgreSQL ni de un servidor de base de datos externo. Pensado para instancia personal/familiar con separación por `titular_id` (no SaaS multi-tenant en v1).
3. **Aritmética exacta:** prohibido usar coma flotante (`f32`/`f64`) para saldos, importes, intereses, amortizaciones o `splits`. Todo importe se almacena como entero en unidades mínimas (`amount_minor: i64`, p. ej. céntimos de euro) o `Decimal` serializado de forma exacta (`rust_decimal`).
4. **Capas no destructivas:** el apunte original del banco o CSV nunca se sobrescribe ni se borra al re-sincronizar o re-ejecutar reglas.
5. **Estados explícitos (`enum`), sin booleanos contradictorios:** cada conector, movimiento y aviso tiene una fase única dentro de una máquina de estados cerrada.
6. **Integraciones opcionales y desacopladas:** `krab` funciona en modo autónomo sin Atenea ni motores fiscales externos, y se acopla a ellos solo mediante contratos HTTP/SSE o JSON/CLI versionados.
7. **Seguridad y separación de secretos:** credenciales bancarias cifradas en reposo; el servidor MCP jamás lee credenciales cifradas ni vuelca `raw_payload` pesados.

---

## 2. Alcance

### Dentro de v1

- **Conectores (solo lectura) tras el trait `BankAdapter`:**
  - Enable Banking (PSD2): CaixaBank / imagin, BBVA y Revolut (cuentas corrientes, saldos y movimientos).
  - MyInvestor (conector HTTP no oficial, activable como *feature* de Cargo; requiere gestión de 2FA/OTP y firma In-App cuando proceda).
  - Trade Republic (conector WebSocket no oficial, activable como *feature* de Cargo).
  - Importador **CSV/PDF** (soporte para huecos de PSD2: fondos, tarjetas, extractos históricos y **migración puntual desde exportación de Finanze**).
  - **Alta manual de efectivo** y movimientos manuales.
- **Datos de mercado sin servidor central:** fuentes públicas configurables (tipos de cambio FX, Euríbor y cotizaciones) con caché local en SQLite y degradación elegante al último valor cacheado.
- **Clasificación y contabilidad personal:** 3 capas no destructivas (`raw` → reglas JSON-AST → `manual_overlays` + `splits` con `undo`/`redo`), categorías jerárquicas, cubo presupuestario (`NEED` / `WANTS` / `SAVINGS` / `EXCLUDED`), etiqueta fiscal opcional y prioridad estricta `manual bloqueado > reglas > IA (LLM)`.
- **Patrimonio (v1):** posiciones de inversión, **inmuebles** (valoración, rentas, gastos recurrentes, amortización fiscal), **préstamos/hipotecas** (cuadro de amortización) e **instantáneas diarias de patrimonio**.
- **Atenea (opcional):** plugin `krab-plugin-atenea` que referencia correos/documentos por ID (`c_…` / `f_…`) mediante contrato HTTP firmado + SSE, cola *outbox* persistente y push APNs delegado.
- **Avisos push nativos APNs (sin `ntfy`):** emisor dual (delegado en `puerta` de Atenea o APNs directo con clave `.p8` propia) con 5 alertas configurables y horario silencioso.
- **Fiscalidad desacoplada:** exportación `FiscalExport` v1 (JSON/CLI) consumible por motores externos como `quod`.
- **Exposición y clientes:** API REST + SSE, servidor MCP nativo (`krab-mcp`, solo lectura por defecto), web integrada (auth propia + modo SSO opcional por cabecera confiable) y app **iOS nativa en SwiftUI** (`UniFFI` + caché offline + captura rápida + WidgetKit vía App Group).

### Previsto para v2

- Conectores adicionales: **bunq** (API REST oficial + webhooks firmados), **Interactive Brokers** (Flex Queries / API oficial) y **Binance** (REST solo lectura).
- Posibles clientes adicionales (Android / escritorio) reutilizando `krab-core`.

### Fuera de alcance

- Ejecución de pagos, transferencias u órdenes de inversión desde la IA o desde `krab` (incluida contratación en MyInvestor).
- Soporte PostgreSQL o arquitectura SaaS multi-tenant.
- Integración con `ntfy`.
- Incorporar reglas tributarias o compilador Catala dentro de `krab`.
- Servidor propio centralizado de datasets o iconos de mercado.
- Anonimización forzada hacia APIs externas de LLM (las **credenciales, tokens y claves bancarias** sí quedan estrictamente excluidas).

---

## 3. Topología del repositorio y workspace Cargo

```text
krab/
├── Cargo.toml                 # Workspace root + feature flags de conectores
├── flake.nix                  # Paquetes, devShell y módulo NixOS opcional
├── SPEC.md
├── NOTICE.md
├── LICENSE                    # GNU AGPL-3.0
├── crates/
│   ├── krab-core/             # Dominio, enums, Decimal/minor, SQLite (rusqlite), cifrado, 3 capas, oráculo
│   ├── krab-connectors/       # Trait BankAdapter + features por entidad
│   ├── krab-market/           # Clientes configurables FX/Euríbor/cotizaciones + caché SQLite
│   ├── krab-ai/               # Clasificación LLM por API externa (solo casos sin lock)
│   ├── krab-plugin-atenea/    # Feature opcional: depende de atenea/crates/contrato (rev Git fijada)
│   ├── krab-server/           # HTTP/SSE (axum), auth propia + SSO, scheduler, outbox, APNs dual, FiscalExport
│   ├── krab-mcp/              # Servidor MCP nativo (solo lectura por defecto)
│   ├── krab-cli/              # CLI administrativa (sync, import, migrate-finanze, backup, export-fiscal)
│   ├── krab-ffi/              # Bindings UniFFI para iOS (XCFramework)
│   └── krab-tear-host/        # Solo dev/test: simulador determinista Ring 3 sobre SQLite temporal
├── fixtures/
│   └── anonymized/            # Respuestas JSON/WS/CSV anonimizadas para tests sin cuentas reales
├── web/                       # SPA TypeScript/React embebible o servida en solitario
└── apple/                     # App iOS SwiftUI + extensión WidgetKit (lee JSON de App Group)
```

### Aislamiento de conectores (Cargo *features*)

- `connector-enable-banking` *(por defecto)*: PSD2 vía REST + JWT RS256.
- `connector-csv-pdf` *(por defecto)*: importación CSV/PDF y migración desde Finanze.
- `connector-myinvestor` *(opcional)*: cliente HTTP no oficial; cambios de WAF/Imperva o endpoints no rompen la compilación de quien solo use PSD2.
- `connector-trade-republic` *(opcional)*: cliente WebSocket no oficial.
- `plugin-atenea` *(opcional)*: activa `krab-plugin-atenea`, fijando en `Cargo.toml` y `flake.lock` el *commit* exacto de `PabloPC05/atenea` (referencia actual: `7c55538da7c6c7eae448f554c6e0c18eae544b63`).

`rusqlite` (`bundled`) se encapsula tras traits de repositorio en `krab-core`; `krab-server` serializa las escrituras en un hilo dedicado (`WAL`, `busy_timeout`, `foreign_keys = ON`).

---

## 4. Modelo de datos y esquema SQLite

### 4.1 Tipos y máquinas de estado (`krab-core`)

```rust
pub enum ConnectorHealth {
    Ok { last_sync_at: i64 },
    Needs2fa { since: i64, challenge_hint: String },
    ConsentExpiring { expires_at: i64 },
    ConsentExpired { expired_at: i64 },
    WafBlocked { since: i64, message: String },
    RetryableInfra { since: i64, attempts: u32, next_retry_at: i64 },
    Disabled,
}

pub enum TxLifecycle {
    Provisional { source_hint: String },
    Booked { booked_at: i64 },
    Cancelled,
}

pub enum BudgetBucket { Need, Wants, Savings, Excluded }

pub enum ClassificationOrigin {
    Unclassified,
    Llm { model: String, confidence_bps: u16 },
    Rule { rule_id: String },
    Manual { locked: bool, updated_by: String },
}
```

Los fallos transitorios (`RetryableInfra`, `WafBlocked`, `Needs2fa`) **nunca** sobrescriben ni borran el último saldo conocido ni disparan falsos avisos de caída de saldo.

### 4.2 Tablas principales (`PRAGMA journal_mode=WAL; PRAGMA foreign_keys=ON;`)

```sql
CREATE TABLE titulares (
  id          TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  tax_region  TEXT,                      -- opcional (p. ej. "ES-MD", "ES-GA")
  created_at  INTEGER NOT NULL
);

CREATE TABLE connections (
  id              TEXT PRIMARY KEY,
  titular_id      TEXT NOT NULL REFERENCES titulares(id),
  adapter         TEXT NOT NULL,         -- 'enable_banking' | 'myinvestor' | 'trade_republic' | 'csv' | 'manual'
  display_name    TEXT NOT NULL,
  health_state    TEXT NOT NULL,         -- ConnectorHealth en JSON
  consent_exp_at  INTEGER,
  created_at      INTEGER NOT NULL
);

-- Credenciales/tokens cifrados con XChaCha20-Poly1305 (nonce aleatorio de 24 bytes por fila)
CREATE TABLE encrypted_credentials (
  connection_id   TEXT PRIMARY KEY REFERENCES connections(id) ON DELETE CASCADE,
  key_id          TEXT NOT NULL,
  nonce           BLOB NOT NULL,
  ciphertext      BLOB NOT NULL,
  updated_at      INTEGER NOT NULL
);

CREATE TABLE accounts (
  id              TEXT PRIMARY KEY,
  titular_id      TEXT NOT NULL REFERENCES titulares(id),
  connection_id   TEXT REFERENCES connections(id),
  external_id     TEXT,
  kind            TEXT NOT NULL,         -- 'checking' | 'savings' | 'cash' | 'broker' | 'crypto' | 'credit'
  name            TEXT NOT NULL,
  iban_masked     TEXT,
  currency        TEXT NOT NULL DEFAULT 'EUR',
  balance_minor   INTEGER,
  balance_at      INTEGER,
  archived        INTEGER NOT NULL DEFAULT 0,
  UNIQUE(connection_id, external_id)
);

-- CAPA 1: Inmutable tras inserción (salvo enlace de deduplicación Provisional -> Booked)
CREATE TABLE raw_transactions (
  id              TEXT PRIMARY KEY,
  account_id      TEXT NOT NULL REFERENCES accounts(id),
  source          TEXT NOT NULL,         -- 'enable_banking' | 'myinvestor' | 'trade_republic' | 'csv_pdf' | 'manual'
  external_id     TEXT,
  dedup_key       TEXT NOT NULL,
  lifecycle       TEXT NOT NULL,         -- 'provisional' | 'booked' | 'cancelled'
  occurred_at     TEXT NOT NULL,         -- ISO-8601 (UTC)
  value_date      TEXT,
  amount_minor    INTEGER NOT NULL,
  currency        TEXT NOT NULL,
  counterparty    TEXT,
  iban_counter    TEXT,
  raw_description TEXT NOT NULL,
  raw_payload     TEXT,                  -- JSON original; EXCLUIDO por defecto de krab-mcp
  superseded_by   TEXT REFERENCES raw_transactions(id),
  ingested_at     INTEGER NOT NULL,
  UNIQUE(account_id, external_id)
);
CREATE INDEX idx_raw_tx_acc_date ON raw_transactions(account_id, occurred_at);
CREATE INDEX idx_raw_tx_dedup ON raw_transactions(account_id, amount_minor, currency, occurred_at);

-- Emparejamiento de transferencias propias (evita doble conteo en flujo de caja)
CREATE TABLE internal_transfers (
  id              TEXT PRIMARY KEY,
  out_tx_id       TEXT NOT NULL UNIQUE REFERENCES raw_transactions(id),
  in_tx_id        TEXT NOT NULL UNIQUE REFERENCES raw_transactions(id),
  matched_by      TEXT NOT NULL,         -- 'auto' | 'manual'
  created_at      INTEGER NOT NULL
);

CREATE TABLE categories (
  id               TEXT PRIMARY KEY,
  parent_id        TEXT REFERENCES categories(id),
  name             TEXT NOT NULL,
  budget_bucket    TEXT NOT NULL,        -- 'NEED' | 'WANTS' | 'SAVINGS' | 'EXCLUDED'
  requires_invoice INTEGER NOT NULL DEFAULT 0,
  default_tax_tag  TEXT
);

-- CAPA 2: Reglas deterministas (JSON-AST evaluables por prioridad)
CREATE TABLE classification_rules (
  id              TEXT PRIMARY KEY,
  priority        INTEGER NOT NULL,
  enabled         INTEGER NOT NULL DEFAULT 1,
  name            TEXT NOT NULL,
  ast_json        TEXT NOT NULL,
  actions_json    TEXT NOT NULL,
  created_at      INTEGER NOT NULL,
  updated_at      INTEGER NOT NULL
);

-- CAPA 3: Overlays manuales y splits (soporta undo/redo no LIFO)
CREATE TABLE tx_overlays (
  id              TEXT PRIMARY KEY,
  tx_id           TEXT NOT NULL REFERENCES raw_transactions(id),
  seq             INTEGER NOT NULL,
  origin          TEXT NOT NULL,         -- 'manual' | 'rule:<id>' | 'llm:<model>'
  locked          INTEGER NOT NULL DEFAULT 0,
  confidence_bps  INTEGER,
  notes           TEXT,
  reverted_at     INTEGER,
  created_at      INTEGER NOT NULL
);

CREATE TABLE tx_allocations (
  id              TEXT PRIMARY KEY,
  overlay_id      TEXT NOT NULL REFERENCES tx_overlays(id) ON DELETE CASCADE,
  amount_minor    INTEGER NOT NULL,      -- invariante: SUM(amount_minor) == raw_transactions.amount_minor
  category_id     TEXT REFERENCES categories(id),
  budget_bucket   TEXT,
  tax_tag         TEXT,
  property_id     TEXT REFERENCES properties(id),
  memo            TEXT
);
```

### 4.3 Tablas de patrimonio, evidencias, cola *outbox* y caché de mercado

```sql
CREATE TABLE positions (
  id              TEXT PRIMARY KEY,
  account_id      TEXT NOT NULL REFERENCES accounts(id),
  instrument_key  TEXT NOT NULL,         -- ISIN, ticker o símbolo cripto
  instrument_kind TEXT NOT NULL,         -- 'fund' | 'etf' | 'stock' | 'crypto' | 'deposit'
  quantity_dec    TEXT NOT NULL,         -- Decimal exacto como texto
  avg_cost_minor  INTEGER,
  market_val_minor INTEGER,
  currency        TEXT NOT NULL,
  as_of           INTEGER NOT NULL,
  UNIQUE(account_id, instrument_key)
);

CREATE TABLE properties (
  id                  TEXT PRIMARY KEY,
  titular_id          TEXT NOT NULL REFERENCES titulares(id),
  name                TEXT NOT NULL,
  acquired_at         TEXT NOT NULL,     -- ISO-8601
  acquisition_minor   INTEGER NOT NULL,
  acquisition_costs_minor INTEGER NOT NULL DEFAULT 0,
  estimated_val_minor INTEGER NOT NULL,
  monthly_rent_minor  INTEGER,
  rent_due_day        INTEGER,           -- día del mes esperado (alerta de impago/retraso)
  rent_ends_at        TEXT,
  annual_depreciation_minor INTEGER,     -- amortización fiscal anual
  is_rented           INTEGER NOT NULL DEFAULT 0,
  recurring_costs_json TEXT NOT NULL DEFAULT '[]' -- comunidad, IBI, seguro, etc.
);

CREATE TABLE loans (
  id                  TEXT PRIMARY KEY,
  titular_id          TEXT NOT NULL REFERENCES titulares(id),
  property_id         TEXT REFERENCES properties(id),
  name                TEXT NOT NULL,
  principal_minor     INTEGER NOT NULL,
  remaining_minor     INTEGER NOT NULL,
  rate_type           TEXT NOT NULL,     -- 'fixed' | 'variable'
  rate_bps            INTEGER NOT NULL,  -- puntos básicos (p. ej. 392 = 3,92 %)
  spread_bps          INTEGER,           -- diferencial si es variable
  reference_index     TEXT,              -- p. ej. 'EURIBOR_12M'
  next_payment_date   TEXT,
  maturity_date       TEXT
);

CREATE TABLE daily_snapshots (
  snapshot_date   TEXT NOT NULL,         -- YYYY-MM-DD
  titular_id      TEXT NOT NULL REFERENCES titulares(id),
  currency        TEXT NOT NULL,
  liquid_minor    INTEGER NOT NULL,
  invested_minor  INTEGER NOT NULL,
  real_estate_minor INTEGER NOT NULL,
  debt_minor      INTEGER NOT NULL,
  net_worth_minor INTEGER NOT NULL,
  PRIMARY KEY(snapshot_date, titular_id, currency)
);

-- Referencias a correos/archivos (SIN duplicar los documentos que gestiona Atenea)
CREATE TABLE evidence_refs (
  id              TEXT PRIMARY KEY,
  tx_id           TEXT NOT NULL REFERENCES raw_transactions(id) ON DELETE CASCADE,
  source          TEXT NOT NULL,         -- 'atenea_email' | 'atenea_file' | 'local_file'
  external_ref    TEXT NOT NULL,         -- ID c_... / f_... de Atenea o ruta relativa local
  sha256_hex      TEXT,
  match_reason    TEXT NOT NULL,         -- 'manual' | 'rule' | 'llm' | 'upload_ios'
  created_at      INTEGER NOT NULL,
  UNIQUE(tx_id, source, external_ref)
);

-- Cola outbox persistida para sobrevivir a reinicios de Atenea o APNs
CREATE TABLE outbox_jobs (
  id              TEXT PRIMARY KEY,
  kind            TEXT NOT NULL,         -- 'atenea_upload' | 'apns_push'
  payload_json    TEXT NOT NULL,
  attempts        INTEGER NOT NULL DEFAULT 0,
  next_attempt_at INTEGER NOT NULL,
  last_error      TEXT,
  state           TEXT NOT NULL,         -- 'pending' | 'sent' | 'failed'
  created_at      INTEGER NOT NULL
);

CREATE TABLE market_cache (
  series_key      TEXT PRIMARY KEY,      -- p. ej. 'fx:EUR:USD', 'rate:EURIBOR_12M', 'px:IE00...'
  value_dec       TEXT NOT NULL,
  source          TEXT NOT NULL,
  fetched_at      INTEGER NOT NULL
);

CREATE TABLE alert_preferences (
  kind            TEXT PRIMARY KEY,      -- las 5 alertas v1
  enabled         INTEGER NOT NULL DEFAULT 1,
  quiet_start_hhmm TEXT,                 -- p. ej. '22:00'
  quiet_end_hhmm   TEXT,                 -- p. ej. '08:00'
  threshold_json  TEXT NOT NULL DEFAULT '{}'
);
```

### 4.4 Deduplicación y resolución `Provisional → Booked`

1. Si existe `external_id` del banco: clave única `(account_id, external_id)`.
2. Al llegar un movimiento `booked` sin coincidencia directa de `external_id`, se busca una fila `provisional` abierta con mismo `(account_id, amount_minor, currency)` y `|occurred_at_a - occurred_at_b| <= 3 días`. Si hay coincidencia única, se enlaza (`superseded_by`) y se **trasladan los `tx_overlays` manuales** al registro `booked` para no perder clasificaciones ni `splits`.
3. Las transferencias internas entre cuentas de un mismo `titular_id` (o entre titulares configurados) se emparejan por importe opuesto, moneda y ventana `<= 3 días`, registrándose en `internal_transfers` y excluyéndose de ingresos/gastos netos.

---

## 5. Integración con Atenea (`krab-plugin-atenea`) y avisos APNs

### 5.1 Contrato HTTP firmado + SSE (sin abrir el SQLite de Atenea)

- `krab` **nunca** abre los archivos `.sqlite` de Atenea. Reutiliza el crate `crates/contrato` de `PabloPC05/atenea` fijando su *commit* en `Cargo.toml` y `flake.lock`.
- Todas las llamadas HTTP salientes se firman con HMAC-SHA256 usando las cabeceras del contrato (`X-Atenea-Sujeto`, `X-Atenea-Permisos`, `X-Atenea-Hora`, `X-Atenea-Firma`).
- Escucha **SSE** con `Last-Event-ID` persistido en SQLite para recibir eventos de correos nuevos (`c_…`) y documentos (`f_…`). Los adjuntos procedentes del correo viven únicamente en Atenea; `krab` guarda solo su referencia en `evidence_refs`.
- Subida de fotos de ticket desde iOS: se encola en `outbox_jobs` (`atenea_upload`) y se envía a `archivos` de Atenea (recibiendo `f_…`). En modo autónomo (sin `plugin-atenea`), se almacena en una carpeta local con hash SHA-256.
- Los adjuntos son **100 % opcionales**: una transferencia o compra normal no genera avisos de falta de documento salvo que su categoría tenga `requires_invoice = 1`.

### 5.2 Emisor push APNs dual y 5 alertas v1 (sin `ntfy`)

`Notifier` es un trait con dos implementaciones:
1. **`AteneaDoorNotifier`** *(por defecto cuando `plugin-atenea` está activo)*: delega el envío push en la `puerta` de Atenea (reutilizando sus tokens de dispositivo y su clave `.p8`).
2. **`DirectApnsNotifier`** *(modo autónomo)*: envía directamente a APNs con una clave `.p8` propia configurada por el usuario.

Todos los envíos pasan por `outbox_jobs` con reintento exponencial y respetan el horario silencioso configurado. Las **5 alertas v1** son:

1. `psd2_consent_expiring`: consentimiento Enable Banking a `<= 7` días de caducar.
2. `connector_needs_2fa`: MyInvestor o Trade Republic esperando validación OTP/2FA.
3. `rent_overdue`: inmueble marcado `is_rented = 1` sin cobro coincidente tras `rent_due_day` (+ días de gracia).
4. `unusual_charge`: cargo fuera de rango respecto al histórico de esa contraparte o categoría.
5. `missing_invoice`: movimiento en categoría con `requires_invoice = 1` sin `evidence_refs` tras el plazo configurado.

---

## 6. Contrato fiscal desacoplado (`FiscalExport` v1)

`krab` no incluye lógica legal ni Catala. Exporta un documento JSON versionado (por CLI `krab export-fiscal --titular <id> --year <YYYY>` o endpoint HTTP protegido) para que motores externos (como `quod`) evalúen y optimicen impuestos:

```json
{
  "schema_version": "krab.fiscal_export.v1",
  "generated_at": "2027-01-15T10:00:00Z",
  "titular": {
    "id": "titular_ejemplo",
    "tax_region": "ES-MD"
  },
  "tax_year": 2026,
  "currency": "EUR",
  "incomes_and_expenses": [
    {
      "tx_id": "tx_...",
      "allocation_id": "al_...",
      "occurred_at": "2026-06-15T00:00:00Z",
      "amount_minor": -12500,
      "tax_tag": "rental_repair",
      "property_id": "prop_...",
      "category_path": "vivienda/reparaciones",
      "origin": "manual_locked",
      "evidence_refs": [
        { "source": "atenea_file", "external_ref": "f_abc12345", "sha256_hex": "..." }
      ]
    }
  ],
  "properties": [
    {
      "id": "prop_...",
      "acquired_at": "2025-01-01",
      "acquisition_minor": 20000000,
      "acquisition_costs_minor": 1500000,
      "annual_depreciation_minor": 150000,
      "gross_rent_minor": 1200000,
      "deductible_costs_minor": 180000
    }
  ],
  "loans": [],
  "investment_summary": {
    "realized_gains_minor": 0,
    "realized_losses_minor": 0,
    "dividends_gross_minor": 0,
    "interest_gross_minor": 0,
    "withholding_tax_minor": 0
  }
}
```

Cambios incompatibles incrementan `schema_version` (`v2`, etc.); campos nuevos opcionales mantienen compatibilidad dentro de `v1`.

---

## 7. Servidor MCP (`krab-mcp`) y política de exposición

`krab-mcp` arranca en **solo lectura por defecto**. La escritura acotada (etiquetar movimientos o registrar gastos en efectivo) se activa únicamente mediante configuración explícita.

| Herramienta | Modo | Qué devuelve / hace |
| :--- | :---: | :--- |
| `net_worth_snapshot` | Lectura | Patrimonio neto, liquidez, inversión, inmuebles, deuda e histórico reciente |
| `cashflow_summary` | Lectura | Ingresos, gastos y ahorro por periodo, `budget_bucket` y categoría (excluyendo `internal_transfers`) |
| `transactions_search` | Lectura | Búsqueda paginada por fecha, cuenta, importe, categoría, `tax_tag` y `evidence_refs` |
| `positions_list` | Lectura | Posiciones valoradas con último precio de `market_cache` y antigüedad del dato |
| `connector_health` | Lectura | Estado `ConnectorHealth` por conexión (sin secretos ni tokens) |
| `missing_invoices` | Lectura | Movimientos en categorías `requires_invoice = 1` sin `evidence_refs` |
| `properties_and_loans` | Lectura | Inmuebles, rentas, gastos recurrentes, amortización fiscal y préstamos |
| `fiscal_export` | Lectura | Resumen `FiscalExport` v1 por titular y ejercicio |
| `tx_add_manual_cash` | Escritura opcional | Alta de gasto/ingreso manual en efectivo |
| `tx_set_overlay` | Escritura opcional | Etiquetar, partir (`splits`) o bloquear (`locked = 1`) un movimiento creando un nuevo `tx_overlay` |

**Restricciones obligatorias de `krab-mcp`:**
- Prohibido consultar o serializar `encrypted_credentials`, claves maestras o tokens de sesión.
- Prohibido devolver `raw_payload` completo salvo bandera explícita de depuración en CLI administrativa.
- La escritura opcional nunca modifica `raw_transactions` ni invoca conectores bancarios.

---

## 8. Autenticación, web, app iOS y WidgetKit

### 8.1 Autenticación dual y dominios (`krab-server`)

- **Modo propio (autónomo):** passkeys / sesión segura `HttpOnly; Secure; SameSite` y tokens Bearer revocables para la app iOS y agentes MCP.
- **Modo SSO opcional por proxy confiable:** cuando está activado, Caddy/proxy limpia cualquier cabecera externa y tras validar la sesión principal inyecta una cabecera configurable (p. ej. `X-Auth-User`), permitiendo embeber `web/` dentro de un host principal (p. ej. `<panel-principal>/finanzas`) mientras el proceso/API, los callbacks PSD2 y la app móvil apuntan al subdominio dedicado (`<subdominio-krab>`).

### 8.2 App iOS nativa (SwiftUI + `krab-ffi` vía UniFFI)

- Cliente conectado a `<subdominio-krab>` con **caché offline de lectura** y **cola offline** para altas rápidas de gasto en efectivo y fotos de ticket.
- La configuración avanzada de bancos, reglas JSON-AST y migraciones se realiza en la web.
- **WidgetKit (App Group):** la app principal escribe un JSON mínimo precalculado en un contenedor **App Group** compartido. La extensión del widget **no abre SQLite ni carga `UniFFI`**, manteniéndose por debajo del límite de memoria de iOS (~30 MB).

```json
{
  "schema_version": "krab.widget.v1",
  "updated_at": "2026-12-24T22:00:00Z",
  "currency": "EUR",
  "net_worth_minor": 0,
  "liquid_minor": 0,
  "month_income_minor": 0,
  "month_expense_minor": 0,
  "pending_alerts_count": 0
}
```

---

## 9. Seguridad, cifrado en reposo, arranque y copias de seguridad

- **Cifrado de credenciales:** `XChaCha20-Poly1305` (nonce aleatorio de 24 bytes por fila) con clave derivada mediante `Argon2id` o clave maestra de 32 bytes.
- **Arranque sin supervisión vs. frase de paso:**
  - En servidores gestionados (p. ej. NixOS), la clave maestra se inyecta por credencial de systemd (`LoadCredential`), permitiendo auto-desbloqueo tras reinicios para mantener activos los chequeos de consentimiento PSD2, alquileres y alertas.
  - En instalaciones autónomas, se permite frase de paso interactiva opcional al arrancar.
- **Copias consistentes de SQLite en `WAL`:** antes de cualquier backup externo (p. ej. `restic`), ejecutar `krab backup --out <ruta.sqlite>`, que invoca `VACUUM INTO '<ruta.sqlite>'` para producir una instantánea cerrada y coherente sin parar `krab-server`.
- **Clasificación con LLM externo:** `krab-ai` solo procesa movimientos sin *lock* manual no resueltos por reglas (o documentos nuevos). Se permite enviar descripciones, importes y texto de recibos a la API LLM configurada; **nunca** se envían credenciales, tokens OAuth, claves `.p8` ni contenido de `encrypted_credentials`.
- **Frontera de confianza:** respuestas de conectores bancarios, CSV/PDF importados y salidas JSON del LLM se validan contra esquemas estrictos antes de persistir; cualquier fallo de red/WAF/2FA se mapea a `ConnectorHealth` sin alterar datos existentes.

---

## 10. Estrategia de verificación en 3 capas

Inspirada en hábitos de `anthropics/rattle` y el enfoque de `anomalyco/tear` (sin exigir compiladores experimentales en producción):

1. **Oráculo en memoria (`krab-core`):** implementación trivial sin SQL ni índices para contrastar sumas de `splits`, redondeos exactos, cálculo de amortización de préstamos y deduplicación `Provisional → Booked`.
2. **Pruebas de propiedades (`tear-pbt` o `proptest`):** invariantes aleatorios (`SUM(allocations) == raw.amount_minor`, ida y vuelta de `XChaCha20-Poly1305`, idempotencia de parsers CSV/PDF con `fixtures/anonymized/` y conformidad de `FiscalExport` v1).
3. **Simulador determinista (`krab-tear-host`, Ring 3):** levanta `krab-server` real contra un SQLite temporal fingiendo únicamente las fronteras externas (Enable Banking, MyInvestor, Trade Republic, API LLM, SSE de Atenea y APNs), arrancando con `concurrency: 2` para detectar carreras entre *sync* automático y edición manual, cortes de SSE (`Last-Event-ID`), pérdidas de cola *outbox* y fallos de 2FA. *(Las capas de OS shim `libtear_det.so` quedan opcionales fuera de `nix flake check` estándar.)*

**Regla de ingeniería:** todo check crítico debe comprobarse fallando frente a un bug plantado; nunca se debilita un invariante ni se borra un test para lograr verde.

---

## 11. Hoja de ruta (4 hitos) y criterio de transición

1. **Hito 1 — Base:** `Cargo.toml` workspace, `krab-core` (enums, `rusqlite`, 3 capas, `XChaCha20-Poly1305` + `Argon2id`, `VACUUM INTO`, oráculo y PBT), alta manual de efectivo, importador CSV/PDF y migración puntual desde exportación de Finanze.
2. **Hito 2 — Conectores y mercado:** `connector-enable-banking` (PSD2), `connector-myinvestor`, `connector-trade-republic`, *fixtures* anonimizadas y `krab-market` con caché local.
3. **Hito 3 — Inteligencia y ecosistema:** reglas JSON-AST, `krab-ai`, `krab-plugin-atenea` (HTTP firmado + SSE + `outbox_jobs` + APNs dual y 5 alertas), `krab-mcp` y exportación `FiscalExport` v1.
4. **Hito 4 — Clientes y despliegue:** SPA `web/` (auth propia + SSO opcional), `flake.nix`/módulo NixOS, app iOS SwiftUI (`krab-ffi` vía UniFFI, caché/cola offline y WidgetKit sobre App Group) y `krab-tear-host`.

**Criterio de paridad para retirar un despliegue previo (p. ej. Finanze):** saldos y movimientos reales contrastados en las entidades objetivo v1 (Enable Banking PSD2, MyInvestor y Trade Republic) más los inmuebles/préstamos importados y verificados.
