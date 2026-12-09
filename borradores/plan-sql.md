# Plan SQL — BORRADOR (para revisar con Deivi)

Plan **independiente** del de Python: si un tema se repite (modelado, índices, dbt, SQL desde Python), se vuelve a ver completo. Así sirve de repaso y se mira desde el lado de SQL.

- 1 lección = 1 concepto, máx. 25 min + 15 min de autoevaluación.
- 🌐 = transversal (cualquier motor). Sin 🌐 = depende del motor y se muestran las diferencias.
- Motor de práctica: **DuckDB** (corre en Codespaces, cero setup) + **Postgres**, con notas de **Snowflake / BigQuery** (por confirmar: el motor del trabajo de Deivi).
- Datos sintéticos de la aceleradora: startups, rondas de inversión, ventas, usuarios, eventos, métricas mensuales.
- Etiquetas: [SQL] lenguaje · [MODEL] modelado · [PERF] rendimiento · [TX] transacciones · [DATA] pipelines · [TEST] calidad · [CLEAN] estilo · [PY] SQL desde Python · [SEC] seguridad · [DBT] dbt · [INT] entrevista

---

## FASE 1 — Fundamentos

### Módulo 1 — Qué es una base de datos relacional [SQL]
- 1.1 Qué es una base de datos y un motor (SGBD); por qué no basta un CSV o un Excel 🌐
- 1.2 El modelo relacional: tablas, filas, columnas, claves 🌐
- 1.3 Tu entorno: DuckDB y `psql`, conexión, ejecutar archivos `.sql`
- 1.4 Tipos de datos: numéricos, texto, booleanos, fechas y cómo elegirlos 🌐
- 1.5 DDL: `CREATE`, `ALTER`, `DROP TABLE`
- 1.6 Restricciones: PK, FK, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT` 🌐

### Módulo 2 — Consultar una tabla [SQL]
- 2.1 `SELECT` y `FROM`: columnas, expresiones y alias 🌐
- 2.2 `WHERE`: comparaciones, `AND`/`OR`/`NOT` y precedencia, `IN`, `BETWEEN`, `LIKE` 🌐
- 2.3 `NULL` y la lógica de 3 valores: `IS NULL`, `COALESCE`, `NULLIF` 🌐
- 2.4 `ORDER BY`, `LIMIT`/`OFFSET`, orden de los NULL, resultados no deterministas 🌐
- 2.5 `DISTINCT` y por qué muchas veces esconde un bug 🌐
- 2.6 Orden lógico de ejecución: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY 🌐
- 2.7 `CASE`: lógica condicional 🌐

### Módulo 3 — Funciones escalares [SQL]
- 3.1 Funciones de texto: `UPPER`, `TRIM`, `SUBSTRING`, `CONCAT`, `REPLACE`
- 3.2 Conversión de tipos: `CAST`, `::`, conversiones implícitas y sus trampas 🌐
- 3.3 Fechas I: `DATE`, `TIMESTAMP`, intervalos, extraer partes
- 3.4 Fechas II: zonas horarias, UTC vs `America/Santiago`, `TIMESTAMPTZ`, cambio de horario 🌐
- 3.5 Fechas III: `date_trunc`, semanas ISO, calendario fiscal
- 3.6 Números: división entera, redondeo, `NUMERIC` vs `FLOAT` 🌐

## FASE 2 — Agregar y combinar

### Módulo 4 — Agregación [SQL]
- 4.1 Funciones de agregación y cómo tratan NULL 🌐
- 4.2 `GROUP BY` y el grain del resultado 🌐
- 4.3 `HAVING` vs `WHERE` 🌐
- 4.4 `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)` 🌐
- 4.5 Agregación condicional: `FILTER` y `SUM(CASE …)`
- 4.6 `GROUPING SETS`, `ROLLUP`, `CUBE`: subtotales

### Módulo 5 — Joins [SQL]
- 5.1 Qué es un join: producto cartesiano + filtro 🌐
- 5.2 `INNER JOIN` 🌐
- 5.3 `LEFT`/`RIGHT`/`FULL OUTER` y la trampa del `WHERE` sobre la tabla de la derecha 🌐
- 5.4 Cardinalidad y fan-out: por qué se duplican filas (y se inflan las sumas) 🌐
- 5.5 Self join y `CROSS JOIN` 🌐
- 5.6 Semi join y anti join: `EXISTS`, `NOT EXISTS` vs `NOT IN` con NULL 🌐
- 5.7 Joins por rango y por fecha (non-equi joins, as-of) 🌐

### Módulo 6 — Subqueries, CTEs y conjuntos [SQL]
- 6.1 Subqueries escalares, en `WHERE` y en `FROM` 🌐
- 6.2 Subqueries correlacionadas y su costo 🌐
- 6.3 CTEs (`WITH`): legibilidad y encadenamiento 🌐
- 6.4 CTEs recursivos: jerarquías y series
- 6.5 `UNION` vs `UNION ALL`, `INTERSECT`, `EXCEPT` 🌐
- 6.6 Vistas, vistas materializadas y tablas temporales 🌐

## FASE 3 — SQL analítico

### Módulo 7 — Window functions [SQL]
- 7.1 Qué es una ventana: `OVER`, `PARTITION BY` (y en qué se diferencia de `GROUP BY`) 🌐
- 7.2 Ranking: `ROW_NUMBER`, `RANK`, `DENSE_RANK` 🌐
- 7.3 `LAG` / `LEAD`: comparar con la fila anterior 🌐
- 7.4 Sumas y promedios acumulados y móviles 🌐
- 7.5 Marcos: `ROWS` vs `RANGE`, `UNBOUNDED PRECEDING` 🌐
- 7.6 `FIRST_VALUE`, `LAST_VALUE`, `NTILE`
- 7.7 Deduplicar con `ROW_NUMBER` y `QUALIFY`

### Módulo 8 — Patrones analíticos [SQL] 🌐
- 8.1 Top-N por grupo
- 8.2 Crecimiento MoM / YoY
- 8.3 Rellenar fechas faltantes: series y calendario
- 8.4 Gaps & islands (rachas, periodos continuos)
- 8.5 Sesiones a partir de eventos
- 8.6 Cohortes y retención
- 8.7 Funnels de conversión
- 8.8 Pivot y unpivot

### Módulo 9 — Datos semiestructurados [SQL]
- 9.1 JSON en SQL: extraer campos y tipos
- 9.2 Arrays: `UNNEST` (Postgres/BigQuery/DuckDB) y `LATERAL FLATTEN` (Snowflake)
- 9.3 Estructuras anidadas (STRUCT / VARIANT) y cuándo aplanar

## FASE 4 — Escribir datos y transacciones

### Módulo 10 — DML [SQL] [TX]
- 10.1 `INSERT` e `INSERT … SELECT` 🌐
- 10.2 `UPDATE` y `DELETE` (con join) y el `WHERE` olvidado 🌐
- 10.3 Upsert: `ON CONFLICT` y `MERGE`
- 10.4 Transacciones: `BEGIN`/`COMMIT`/`ROLLBACK` y ACID 🌐
- 10.5 Niveles de aislamiento y anomalías 🌐
- 10.6 MVCC, locks y deadlocks 🌐

## FASE 5 — Por dentro y rendimiento

### Módulo 11 — Cómo ejecuta una query el motor [PERF]
- 11.1 Del texto al resultado: parser, optimizador y ejecutor 🌐
- 11.2 Almacenamiento por filas: páginas y heap 🌐
- 11.3 Índices B-tree por dentro 🌐
- 11.4 Índices compuestos, cobertura y selectividad 🌐
- 11.5 `EXPLAIN` / `EXPLAIN ANALYZE`: leer un plan
- 11.6 Algoritmos de join: nested loop, hash, merge 🌐
- 11.7 Estadísticas y por qué el optimizador se equivoca 🌐
- 11.8 Anti-patrones: funciones sobre columnas indexadas, `SELECT *`, `OR`, conversiones implícitas 🌐

### Módulo 12 — Data warehouses columnares [PERF]
- 12.1 Filas vs columnas: OLTP vs OLAP 🌐
- 12.2 Arquitectura de Snowflake / BigQuery: almacenamiento y cómputo separados
- 12.3 Particionado y poda de particiones (pruning) 🌐
- 12.4 Clustering
- 12.5 Costos: bytes escaneados, créditos, cómo no quemar plata
- 12.6 Joins distribuidos y skew 🌐

## FASE 6 — Modelado

### Módulo 13 — Modelado transaccional [MODEL] 🌐
- 13.1 Entidades, relaciones, cardinalidad, diagramas ER
- 13.2 Normalización: 1FN, 2FN, 3FN
- 13.3 Cuándo y cómo desnormalizar

### Módulo 14 — Modelado analítico [MODEL] 🌐
- 14.1 Por qué se modela distinto para analítica
- 14.2 El grain: la decisión más importante
- 14.3 Esquema estrella: hechos y dimensiones
- 14.4 Tipos de tablas de hechos: transaccional, snapshot periódico, acumulativa
- 14.5 Surrogate keys vs natural keys
- 14.6 Dimensiones lentamente cambiantes: SCD tipo 1 y 2
- 14.7 Dimensión fecha, degeneradas, junk, role-playing
- 14.8 Kimball vs Inmon vs One Big Table vs Data Vault
- 14.9 Capas bronze / silver / gold
- 14.10 Métricas sin ambigüedad y capa semántica

## FASE 7 — Ingeniería de datos con SQL

### Módulo 15 — Pipelines en SQL [DATA] 🌐
- 15.1 ETL vs ELT
- 15.2 Cargar archivos: `COPY`, CSV vs Parquet, tablas de staging
- 15.3 Cargas completas vs incrementales; watermarks
- 15.4 Idempotencia: correr dos veces sin duplicar
- 15.5 Datos que llegan tarde y deduplicación
- 15.6 Change Data Capture (CDC)
- 15.7 Backfills

### Módulo 16 — Calidad de datos [TEST] 🌐
- 16.1 Dimensiones de la calidad de datos
- 16.2 Tests en SQL: unicidad, nulos, integridad referencial, rangos
- 16.3 Reconciliación entre fuente y destino, y entre capas
- 16.4 Debugging de resultados incorrectos: metodología

## FASE 8 — SQL profesional

### Módulo 17 — Clean SQL [CLEAN] 🌐
- 17.1 Estilo y formato
- 17.2 Nombres y convenciones
- 17.3 CTEs modulares: una responsabilidad por CTE
- 17.4 Linter: sqlfluff
- 17.5 SQL en git y code review de queries

### Módulo 18 — SQL desde Python [PY]
- 18.1 DB-API: conexión, cursor, commit
- 18.2 Parámetros y SQL injection 🌐
- 18.3 SQLAlchemy Core
- 18.4 DuckDB, pandas y polars: SQL sobre DataFrames y archivos

### Módulo 19 — Seguridad y gobierno [SEC] 🌐
- 19.1 Usuarios, roles y `GRANT`: mínimo privilegio
- 19.2 Row-level security y enmascaramiento
- 19.3 Datos personales (PII): qué guardar y cómo

## FASE 9 — dbt y orquestación

### Módulo 20 — dbt [DBT]
- 20.1 Qué problema resuelve dbt
- 20.2 Modelos, `ref` y `source`: el DAG
- 20.3 Materializaciones: view, table, incremental, ephemeral
- 20.4 Modelos incrementales a fondo
- 20.5 Tests y documentación
- 20.6 Jinja y macros
- 20.7 Snapshots (SCD tipo 2)
- 20.8 Estructura de un proyecto: staging / intermediate / marts
- 20.9 dbt en CI: correr solo lo modificado

### Módulo 21 — Orquestación [DATA] 🌐
- 21.1 DAGs y dependencias
- 21.2 Airflow ejecutando SQL y dbt
- 21.3 Programación, reintentos, alertas y SLAs

## FASE 10 — Nivel entrevista

### Módulo 22 — SQL de entrevista [INT] 🌐
- 22.1 Cómo abordar un problema: aclarar, grain, casos borde, verificar
- 22.2 Set: joins y fan-out
- 22.3 Set: agregaciones y agregación condicional
- 22.4 Set: window functions
- 22.5 Set: gaps & islands y sesiones
- 22.6 Set: cohortes, retención y funnels
- 22.7 Set: fechas y zonas horarias
- 22.8 Simulacro cronometrado

### Módulo 23 — Diseño en entrevista [INT] [MODEL] 🌐
- 23.1 "Modela los datos de este producto"
- 23.2 "Diseña este pipeline"
- 23.3 "Esta métrica cayó un 20%: investígalo"
- 23.4 Simulacro completo

---

**Total: 10 fases · 23 módulos · 136 lecciones.**

### Formato semanal (igual que Python, por confirmar)
- Sesiones de lección: lección + ejercicios (predecir el resultado de una query, encontrar el bug, escribir la query) + repasos espaciados.
- 🎯 Modo entrevista semanal desde la Fase 2.
- 🛠️ Mini proyecto y 📖 leer SQL real (queries de 30–80 líneas con bugs escondidos).
- 🎫 Ticket acumulativo: el data warehouse de la aceleradora (staging → modelo estrella → métricas → dbt).
- Yo ejecuto cada query en DuckDB/Postgres antes de corregir.

### Pendiente de decidir
1. Repo aparte (`sql-diario`) o carpeta en este repo.
2. Días y hora.
3. Motor que se usa en el trabajo.
