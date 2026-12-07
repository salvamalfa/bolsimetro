# Bolsímetro

**Tu inflación personal con datos del INPC (Fuente: INEGI).**

Proyecto open source para que cualquier mexicano y mexicana pueda calcular **su propia inflación**
y ser más consciente de sus finanzas personales. Tomamos los índices de los 292 genéricos del INPC
y los re-ponderamos con tu propio gasto. Sirve para conocer tu costo de vida real y como benchmark
de tus inversiones (rendimiento real contra *tu* inflación, no contra la de un hogar promedio).

**Pruébalo en [formamx.com/bolsimetro/calcula](https://formamx.com/bolsimetro/calcula/)**: unas 25 preguntas y tienes tu cifra.

> Estado: fase 1 en curso. Ya están los datos nacionales y de las 55 ciudades, validados contra el INPC publicado,
> y la UDI y los Cetes de Banxico, validados contra el INPC.
> Ya calcula tu inflación personal en la web, con Claude o desde la línea de comandos.

## Hacia dónde vamos: tu inflación exacta, con tus datos

Hoy el Bolsímetro te pregunta cuánto gastas y tú contestas con rangos. Es una buena aproximación,
pero depende de tu memoria.

Queremos que no tengas que adivinar. Cuando en México puedas conectar tus cuentas bancarias, con tu
permiso, a ChatGPT, a Claude o al LLM de tu confianza, ese asistente podrá usar el Bolsímetro (los
datos, el cuestionario y el cálculo, todo abierto en este repo) para contestarte una pregunta simple:
*¿cuál es mi inflación, con lo que de verdad gasté?*

Para eso hace falta Open Finance. La [Ley Fintech](https://www.diputados.gob.mx/LeyesBiblio/pdf/LRITF.pdf)
lo pide desde 2018 en su artículo 76: que los bancos compartan datos por APIs estandarizadas. Los datos
abiertos y los agregados ya tienen reglas, pero los transaccionales, que son tus movimientos con tu
consentimiento, siguen sin reglamentarse (a diciembre de 2026).

En Estados Unidos esto ya se puede hacer: gracias a [Plaid](https://plaid.com), que conecta miles de
bancos, la función de finanzas de ChatGPT ya te deja ligar tus cuentas y preguntarle por tus gastos. En
México todavía no está disponible. No nos quedamos esperando: estamos al pendiente de los cambios en el
sistema financiero mexicano que lo hagan posible, y el Bolsímetro va a estar listo para cuando pase.

Mientras llega, el Bolsímetro ya está listo: el cálculo es abierto, corre en tu máquina y la
entrevista con Claude funciona hoy. Cuando existan esas conexiones, lo único que cambia es de dónde
salen tus números.

¿Por qué nos importa? Porque cada pago digital deja un dato que puedes usar a tu favor. Entre más
pagos digitales, más exacta tu inflación, y entre más clara tu inflación, mejores decisiones con tu
dinero. Queremos que la digitalización de los pagos en México sirva primero a quien paga.

## La idea en una fórmula

```
P(t) = 100 · Σ_k s_k · I_k(t) / I_k(b)
```

`I_k(t)` es el índice publicado del genérico k (nacional o de tu ciudad) y `s_k` es la parte de tu gasto
que va a ese genérico. Con los ponderadores oficiales del INEGI la fórmula reproduce el INPC publicado;
con los tuyos, da tu inflación.

## Principios

- **Precios oficiales, pesos propios.** Los precios vienen del INEGI; lo único personal son los ponderadores.
- **Local-first.** Tus movimientos bancarios y facturas no salen de tu máquina; lo que se comparte son agregados.
- **Transparencia.** Cada resultado dice qué parte de tu gasto se observó y qué parte se imputó.
- **Referencia, no recomendación.** No es asesoría de inversiones.

## Calcula tu inflación

**En la web:** entra a [formamx.com/bolsimetro/calcula](https://formamx.com/bolsimetro/calcula/)
(o abre [`web/index.html`](web/index.html) en tu navegador). Contestas unas 25 preguntas con
rangos y te da tu inflación de los últimos 12 meses. Todo se calcula en tu navegador; tus respuestas no se envían a ningún lado.

**Con Claude:** la entrevista conversada: en Claude Code, dentro de este repo, pide "hazme la
entrevista" (skill [`entrevista`](.claude/skills/entrevista/SKILL.md)). Claude te hace las
preguntas del [cuestionario estandarizado](src/bolsillometro/catalogos/cuestionario.toml) en
lenguaje común (renta, súper, luz, gasolina, colegiaturas…), arma tu presupuesto y te da **una
cifra: tu inflación de los últimos 12 meses**, qué la subió y si tus ahorros en Cetes le
ganaron. Tus respuestas se guardan en `presupuestos/`, que git ignora: no salen de tu máquina.

También se puede desde la línea de comandos. El paquete de Python conserva el nombre anterior
del proyecto, `bolsillometro`:

```
pip install -e .
bolsillometro entrevista respuestas.json        # respuestas del cuestionario → presupuesto.toml
bolsillometro plantilla mi-presupuesto.toml     # o llenar los 32 rubros directamente
bolsillometro mi-inflacion mi-presupuesto.toml  # --detalle compara con el INPC y desglosa
```

Hay un ejemplo en [`ejemplos/pachuca-renta-auto.toml`](ejemplos/pachuca-renta-auto.toml).

## Fase 0: datos del INEGI

El paquete `bolsillometro` descarga del INEGI, sin token, los índices nacionales de los 292 genéricos
(mensuales y quincenales, desde 2018) y los ponderadores oficiales de la canasta 2024. Antes de guardar
nada, comprueba que con esos datos se reconstruye el INPC publicado, periodo por periodo, con un error
de a lo más una milésima. Si el INEGI cambia algo, el pipeline falla en lugar de guardar datos malos.

Requiere Python 3.11 o más reciente.

```
pip install -e ".[dev]"
python -m bolsillometro actualizar   # descarga, valida y escribe data/
python -m bolsillometro verificar    # reconstruye el INPC con data/, sin red (--detalle para ver todo)
python -m bolsillometro actualizar-ciudades   # 55 ciudades, ~10 min; valida contra el nacional
python -m bolsillometro actualizar-banxico    # UDI y Cetes; valida la UDI contra el INPC
pytest                               # pruebas, incluida la reconstrucción con los datos reales
```

`verificar` reconstruye cada mes y cada quincena desde agosto de 2024 (la canasta vigente) con
error máximo de 0.001.

Los datos viven en [`data/`](data/LEEME.md) como CSV versionados (una fila por periodo, una columna
por genérico). El workflow [`actualizar-datos.yml`](.github/workflows/actualizar-datos.yml) corre en
los días de publicación del INPC y hace commit solo cuando hay datos nuevos.

| Módulo | Qué hace |
|---|---|
| `inegi.py` | Cliente de la app "Índices de Precios" del INEGI (la misma exportación que usan los .IQY de Excel). |
| `lectura.py` | Lee el árbol de series, la exportación CSV y el XLSX de ponderadores. |
| `indices.py` | Motor Laspeyres/Lowe: índice ponderado, pesos tipo Lowe, variaciones, incidencias, encadenamiento y rendimiento real. |
| `reconstruccion.py` | Reconstruye el INPC con los ponderadores oficiales y lo compara con el publicado. |
| `pipeline.py` | Descarga, valida y escribe `data/`. |
| `ciudades.py` | INPC por ciudad (55 ciudades × 292 genéricos, mensual): descarga, validación contra el nacional y `data/ciudades/`. |
| `banxico.py` | UDI y Cetes a 28 días del SIE de Banxico: descarga, validación de la UDI contra el INPC y rendimientos de fin de mes a fin de mes. |
| `red.py` | Cliente HTTP con reintentos, común al INEGI y a Banxico. |
| `personal.py` | Tu inflación: presupuesto en TOML, catálogo de rubros (`catalogos/rubros.csv`) y cálculo con precios de tu ciudad o nacionales. |
| `cuestionario.py` | Del cuestionario estandarizado (`catalogos/cuestionario.toml`) a un presupuesto: frecuencias, condiciones y reparto oficial entre rubros. |
| `reporte.py` | El reporte en lenguaje claro: una cifra, qué la movió y si los Cetes le ganaron; `--detalle` para el resto. |
| `web.py` | Exporta lo que necesita la web (`web/datos/`): los últimos 15 meses de precios, rubros, cuestionario y Cetes. |
| `web/` | La web estática ([publicada aquí](https://formamx.com/bolsimetro/calcula/)): la misma entrevista y el mismo cálculo en JavaScript (`calculo.js`), probado contra Python. |

## Documentos

- [`CHANGELOG.md`](CHANGELOG.md): lo que ya está hecho, por fase.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): cómo preparar el entorno, qué correr antes de cada push y las convenciones.
- [`data/LEEME.md`](data/LEEME.md): formato de los datos y cómo se validan.

## Licencia

[MIT](LICENSE).

---

Cálculos propios con datos del INPC (Fuente: INEGI). No es un producto oficial del INEGI ni de Banco de México.
