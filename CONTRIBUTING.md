# Cómo contribuir

## Preparar el entorno

Requiere Python 3.11 o más reciente.

```
pip install -e ".[dev]"
```

## Antes de cada push

```
ruff format --check src tests
ruff check src tests
pytest
```

Todas las pruebas deben pasar, incluidas las que usan los datos reales de `data/`: la
reconstrucción del INPC nacional y la validación de las ciudades.

## Convenciones

- **Idioma:** identificadores, docstrings, comentarios, commits y documentos en español.
- **Dependencias:** solo `requests` y `openpyxl`. Una nueva tiene que justificarse en su PR.
- **Datos de personas:** los presupuestos y respuestas van en `presupuestos/`, que git ignora.
  Nunca se suben ni se pegan en un PR o issue.
- **Datos:** `data/` no se edita a mano. Se regenera con `bolsillometro actualizar` y
  `bolsillometro actualizar-ciudades`, que validan antes de escribir.
- **Web:** `web/datos/` tampoco se edita a mano: si cambian `data/`, los rubros o el
  cuestionario, corre `bolsillometro web` (lo revisa `tests/test_web.py`). Si cambias el cálculo
  en Python, cambia igual `web/calculo.js`: las pruebas comparan ambos.
- **Commits y PRs:** un PR por paso, fusionado con squash. El título empieza con su área:
  `fase 1: …`, `docs: …` o `datos: …` (este último lo usa solo el workflow).

## Registro de cambios

- Cada PR que agrega o cambia algo para quien usa el Bolsímetro lo anota en
  [`CHANGELOG.md`](CHANGELOG.md), con su número.

## Dónde está qué

- **El INEGI:** endpoints e ids de estructura en `src/bolsillometro/inegi.py`; la receta de
  reconstrucción, en `src/bolsillometro/reconstruccion.py`.
- **Los datos:** formato y validaciones en [`data/LEEME.md`](data/LEEME.md).
- **Las fórmulas:** en `src/bolsillometro/indices.py`.
