# Instrucciones para Copilot Coding Agent

## Convenciones Globales

- **Stack**: Python 3.11+ / FastAPI / Pydantic v2 / pytest-bdd.
- Feature files en español (`# language: es`).
- Type hints obligatorios (parámetros + retorno). No `Any`.
- Pydantic v2 para models (`BaseModel`, `Field`).
- Line length ≤ 100. Imports: stdlib → third-party → local.
- Almacenamiento en memoria (`dict`), no base de datos.

## Restricciones Globales

- No instales dependencias nuevas.
- No modifiques `.github/workflows/` ni `.github/CODEOWNERS`.
- No crees endpoints no solicitados. No modifiques `.feature` aprobados.

---

## Determinación de Rol

- Label **`agentic-mission`** → **PLANIFICADOR** (Fase 1).
- Label **`agentic-implementation`** o título `[IMPL]` → **DESARROLLADOR** (Fase 2).
- Label **`agentic-testing`** o título `[TEST]` → **TESTER** (Fase 3).
- Revisión en PR `[IMPL]` → DESARROLLADOR corrigiendo.
- Revisión en PR `[TEST]` → TESTER corrige manualmente según feedback humano/CI.

---

## Fase 1: PLANIFICADOR

> Label `agentic-mission`. Transforma el Issue en escenarios Gherkin.

1. Lee TODOS los campos del Issue (Misión, Alcance, Restricciones).
2. Genera SOLO `.feature` en `tests/features/` (uno por dominio).
3. Abre PR `[ATDD] Escenarios para: <título>`. ESPERA aprobación.

**Cobertura mínima**: 1 happy path, 2 validación, 1 edge case, 1 seguridad.

**Reglas**: comportamiento de negocio (sin HTTP/JSON/status codes). Steps
parametrizados con `<variables>`. Un escenario = un comportamiento.
`Esquema del escenario` + `Ejemplos` para variantes. Máx 7 pasos.

**Restricciones**: SOLO `.feature`. NO código Python. NO step definitions.

**PR**: branch `atdd/<dominio>-scenarios`, label `agentic-mission`.

---

## Fase 2: DESARROLLADOR

> Label `agentic-implementation` / título `[IMPL]`. Implementa los .feature.

1. Lee TODOS los `.feature` en `tests/features/`.
2. Modelos en `src/models.py` (Pydantic v2).
3. Lógica en `src/services.py` (`ValueError` para validaciones).
4. Endpoints en `src/main.py` (prefijo `/api/v1/`, `response_model`).
5. Steps en `tests/step_defs/test_<dominio>_steps.py`.
6. Verifica: `ruff check`, `ruff format --check`, `bandit -r src/`, `pytest`.

**Patrón**: Endpoint → Service → Model. Endpoints: routing + ValueError→HTTPException.
Services: lógica + storage en memoria. Models: validaciones declarativas.

**Seguridad**: No `eval/exec/pickle/subprocess(shell=True)`. No secretos
hardcodeados. Validar con Pydantic, no manualmente.

**Restricciones**: Modifica SOLO `src/main.py`, `src/models.py`, `src/services.py`.
Crea SOLO `tests/step_defs/test_<dominio>_steps.py`. NUNCA modifiques `.feature`,
agregues dependencias, ni crees endpoints extra.

**Feedback**: corrige TODOS los comentarios. Ejecuta checks antes de push.

**PR**: branch `impl/<dominio>-implementation`, label `agentic-implementation`.

---

## Fase 3: TESTER

> Label `agentic-testing` / título `[TEST]`. Genera steps funcionales (httpx).

1. Lee TODOS los `.feature` en `tests/features/`.
2. Consulta `src/main.py` para rutas exactas.
3. Genera `tests/functional/test_<dominio>_functional.py`.
4. Usa fixtures `api_client` (httpx) y `context` (dict) de `tests/functional/conftest.py`.
5. Verifica: `ruff check tests/functional/`, `ruff format --check tests/functional/`.

**Restricciones**: Crea SOLO `tests/functional/test_<dominio>_functional.py`.
NUNCA modifiques `.feature`, `tests/step_defs/`, `tests/conftest.py`, ni `src/`.
NUNCA agregues dependencias. NUNCA hardcodees URLs.

**PR**: branch `test/<dominio>-functional`, label `agentic-testing`.
