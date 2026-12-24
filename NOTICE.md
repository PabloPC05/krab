# Avisos y atribuciones

Este repositorio (`krab`) se distribuye bajo la licencia **GNU Affero General Public License v3.0** (`AGPL-3.0-only`). Consulta el texto íntegro en [`LICENSE`](LICENSE).

## Proyectos de referencia

- **[`finanze/finanze`](https://github.com/finanze/finanze)** (`AGPL-3.0`, revisión de referencia `f024c5fa770f55223c1a76c69b3480c1c5cae3fe` del 2026-12-24): referencia directa de lógica y flujos de conectores bancarios (Enable Banking / PSD2, MyInvestor v2 y Trade Republic). El código fuente resultante en `krab` mantiene la licencia copyleft `AGPL-3.0-only`.
- **[`PabloPC05/atenea`](https://github.com/PabloPC05/atenea)** (`AGPL-3.0-only`, revisión de referencia `7c55538da7c6c7eae448f554c6e0c18eae544b63` del 2026-12-20): reutilización del crate opcional `crates/contrato` (IDs `c_…` / `f_…`, firma HMAC-SHA256 `X-Atenea-*` y eventos SSE con `Last-Event-ID`).
- **Referencias conceptuales (sin copia de código):**
  - `anomalyco/radiant` (sin licencia declarada en GitHub a 2026-12-24): solo se toma la idea arquitectónica de capas no destructivas (`raw` → reglas → *overlays* manuales / `splits` con `undo`/`redo`).
  - `anomalyco/tear` (`MIT`, `v0.4.0`): ideas de máquinas de estado con `enum`, pruebas de propiedades y pruebas deterministas basadas en modelos con *replay* exacto.
  - `anthropics/rattle` (`Apache-2.0`): hábitos de especificación y verificación (oráculo simple en memoria, no debilitar invariantes, separar fallos de infraestructura de fallos de lógica).
