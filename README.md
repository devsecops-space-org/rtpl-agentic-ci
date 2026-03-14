# Agentic CI — Flujo ATDD con Copilot Coding Agent

Implementación de referencia para un flujo de desarrollo agéntico gobernado, donde
la IA ejecuta tareas acotadas y el humano mantiene el control de decisión.

## Resumen ejecutivo

- Modelo de trabajo: **ATDD** (criterios de aceptación antes del código).
- Gobernanza: **separación de responsabilidades** por agente + CI como barrera.
- Principio: **la IA acelera, el humano gobierna**.
- Resultado esperado: cambios trazables de Issue → PR → CI → aprobación humana.

## Arquitectura del flujo

```
Issue (humano)
  └─ label: agentic-mission
      └─ agent-planner → PR [ATDD] (.feature)
            └─ merge aprobado por humano
                ├─ agent-developer → PR [IMPL] (src/ + tests/step_defs/)
                └─ agent-tester    → PR [TEST] (tests/functional/)

PRs [IMPL]/[TEST] → CI (scope en [IMPL] + lint + security + tests) → aprobación humana → merge
```

## Roles y responsabilidades

| Rol | Responsable | Entrega | Restricción principal |
|---|---|---|---|
| Definición de intención | Humano | Issue estructurado | Define alcance y criterios |
| Planificación | `agent-planner` | PR `[ATDD]` con `.feature` | No código Python |
| Implementación | `agent-developer` | PR `[IMPL]` | Solo `src/` y `tests/step_defs/` |
| Testing funcional | `agent-tester` | PR `[TEST]` | Solo `tests/functional/` |
| Validación técnica | CI (`ci.yml`) | Checks de calidad/seguridad | Bloquea merge en rojo |
| Decisión final | Humano | Aprobación y merge | No delegable |

## Stack y estándares

- Python 3.11+
- FastAPI + Pydantic v2
- pytest-bdd (Gherkin en español)
- ruff (lint + formato)
- bandit (SAST)
- GitHub Actions
- Copilot Coding Agent con perfiles custom

## Estructura del repositorio

```
src/
├── main.py          # Endpoints
├── models.py        # Modelos Pydantic
└── services.py      # Lógica de negocio y storage en memoria

tests/
├── features/        # Contratos BDD (.feature)
├── step_defs/       # Step definitions de implementación
└── functional/      # Tests funcionales (httpx)

.github/
└── workflows/       # CI y automatización agéntica
```

## Pre-requisitos

### Organización

- Copilot Coding Agent habilitado.
- Repositorio `.github-private` con perfiles:
  - `agents/agent-planner.agent.md`
  - `agents/agent-developer.agent.md`
  - `agents/agent-tester.agent.md`

### Repositorio

- Labels creados: `agentic-mission`, `agentic-implementation`, `agentic-testing`, `needs-human-review`.
- Workflows habilitados en Actions.
- Branch protection en `main` con:
  - PR obligatorio
  - checks de CI obligatorios
  - mínimo 1 aprobación humana
- Secret opcional `AGENT_PAT` para asignación automática de Copilot a issues.

## Matriz de workflows

| Workflow | Trigger | Propósito |
|---|---|---|
| `agentic-plan.yml` | Issue con `agentic-mission` | Validar Issue y asignar `agent-planner` |
| `agentic-develop.yml` | Merge de PR `[ATDD]` | Crear Issue `[IMPL]` y asignar `agent-developer` |
| `agentic-test.yml` | Merge de PR `[ATDD]` | Crear Issue `[TEST]` y asignar `agent-tester` |
| `ci.yml` | PR hacia `main` | Scope check (solo `[IMPL]`) + lint + seguridad + contratos BDD + gate |
| `agentic-self-correct.yml` | Review de PR `[IMPL]` | Iterar correcciones automáticas y escalar si aplica |
| `preview.yml` | push a `main` / manual | Deploy efímero y ejecución de validación end-to-end |
| `functional-tests.yml` | `workflow_call` / manual | Tests funcionales contra URL desplegada |

## Contrato ATDD

La implementación y los tests se rigen por escenarios en `tests/features/`.

Cobertura mínima esperada por feature:

- 1 happy path
- 2 validaciones
- 1 edge case
- 1 escenario de seguridad

## Operación end-to-end

1. Crear Issue con estructura: **Misión / Alcance / Fuera de Alcance / Restricciones**.
2. Aplicar label `agentic-mission`.
3. Revisar PR `[ATDD]` y aprobar/ajustar escenarios.
4. Merge de `[ATDD]` para disparar `[IMPL]` y `[TEST]` en paralelo.
5. Revisar CI y cambios en ambos PRs.
6. Aprobación humana y merge secuencial.
7. Verificar `preview.yml` y `functional-tests.yml`.

## Runbook local

```bash
# instalar dependencias
pip install -r requirements.txt -r requirements-dev.txt

# tests
pytest tests/ -v --strict-markers

# calidad
ruff check src/ tests/
ruff format --check src/ tests/
bandit -r src/ -ll
```

## Gobernanza y seguridad

- Sin bypass de CI ni merge automático por agentes.
- Scope de cambios controlado por rol y validado en CI.
- Sin secretos hardcodeados.
- Escalación a humano con label `needs-human-review` cuando el loop automático no converge.

## Troubleshooting rápido

- **No se asigna Copilot automáticamente:** verificar `AGENT_PAT`; si falta, asignar manualmente en el Issue.
- **No se disparan workflows:** confirmar labels requeridos y Actions habilitado.
- **CI rojo persistente:** revisar logs, aplicar corrección, y escalar con `needs-human-review` si no converge.

## Referencias internas

- Instrucciones de agente por rol: [.github/copilot-instructions.md](.github/copilot-instructions.md)
- Workflows: [.github/workflows](.github/workflows)