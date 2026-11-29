# S10.7 — Informe de carga

> **TODO S10.7c:** ejecuta Locust con `--csv reports/s10`, versiona los CSV
> generados y completa las tablas y el análisis de este archivo.

Plantilla del informe. Rellénala con **tus** resultados: dependen de la máquina,
del número de workers y de la configuración de `.env`. No copies cifras de otra
persona ni de la solución, que no incluye resultados.

## Cómo se ha medido

| Dato | Valor |
| --- | --- |
| Comando de la API | `uv run fastapi dev` (1 proceso) |
| Comando de Locust | `uv run --group load locust -f locustfile.py --headless -u 20 -r 5 -t 1m --host http://127.0.0.1:8000 --csv reports/s10` |
| Cliente usado | `front` |
| `rate_limit_per_minute` del cliente | 60 |
| Máquina | Windows, Python 3.13.4; CPU: Intel(R) Core(TM) 7 150U (1.80 GHz)|

Archivos generados por Locust y versionados junto a este informe:
`s10_stats.csv`, `s10_failures.csv` y `s10_stats_history.csv`.

## Resultados

Copia los valores de la fila `POST /v1/predictions` y de `Aggregated` de
`s10_stats.csv`.

Esta es la tabla con los valores de `s10_stats.csv` y el porcentaje de respuestas 429 calculado a partir de `s10_failures.csv`

| Endpoint | Peticiones | RPS | p50 (ms) | p95 (ms) | Fallos | % 429 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `POST /v1/predictions` |725	|12,20	|10|	33|	671|	92,55 %|
| `/v1/predictions [422]` |113|	1,90|	10|	42|	107	 | — |
| `GET /health` | 88	|1,48|	8|	44|	0 | — |
| Aggregated | 926|	15,58|	10|	35|	778|	84,02 % |

`% 429` = fallos `429` de `s10_failures.csv` / peticiones de
`POST /v1/predictions` × 100.

## Análisis (5–10 líneas)

- ¿Cuántas predicciones por minuto deja pasar el límite y cuántas ha pedido
  Locust? ¿Cuadra el `% 429` con esa cuenta?

  El límite deja pasar 60 predicciones por minuto. Locust pidió 725 predicciones válidas en un minuto. Se rechazaron 671 con un 429, es decir, un 92,55 %. Sí, cuadra con el límite.

- ¿Qué latencia (p50, p95) tiene `GET /health`, que no pasa por autenticación ni
  rate limit, frente a `POST /v1/predictions`?

  GET /health tuvo una latencia p50 de 8 ms y p95 de 44 ms. POST /v1/predictions tuvo p50 de 10 ms y p95 de 33 ms.

- ¿Qué cambiaría con dos workers (`fastapi run --workers 2`) y un contador en
  memoria por proceso?

  Con dos workers, cada proceso tendría su propio contador en memoria. Por tanto, el límite podría aplicarse por separado en cada worker y permitir más peticiones en total.

- Si quisieras medir la capacidad del servicio y no la política de cuotas, ¿qué
  cliente y qué límite usarías?

  Para medir la capacidad real del servicio, usaría un cliente específico para pruebas de carga, con permiso predict y un límite alto, por ejemplo, 10.000 peticiones por minuto.