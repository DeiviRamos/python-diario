# Plan de estudio — python-diario

Objetivo: llegar a nivel de software engineer + data engineer top (estándar Meta / Microsoft), partiendo desde lo básico para que no quede ningún hueco.

- Cada lección = **1 concepto**, máximo **25 min de lectura** + 15 min de repaso activo.
- Si un subtema no cabe bien explicado en 25 min, se divide en más lecciones (no hay apuro).
- 🌐 = concepto **transversal** (aplica en cualquier lenguaje / equipo). Lo que no lleva 🌐 es específico de Python.

**Etiquetas de rama:** [PY] lenguaje · [DSA] estructuras y algoritmos · [CLEAN] clean code · [DESIGN] diseño y arquitectura · [GIT] git · [TEST] testing · [DEBUG] debugging · [WEB] cómo funciona la web · [BACK] backend · [DB] bases de datos · [SEC] seguridad · [ASYNC] concurrencia · [DATA] data engineering · [OPS] producción · [SYS] system design

---

## FASE 1 — Fundamentos del lenguaje

### Módulo 1 — Cómo corre Python [PY] [TEST]
- 1.1 Qué es un programa: compilado vs interpretado, CPython, bytecode, módulo `dis` 🌐
- 1.2 La terminal para developers: rutas, comandos, stdin/stdout/stderr, exit codes 🌐 — dividida en:
  - 1.2a Rutas y comandos básicos (pwd, ls, cd, mkdir, touch, cat, cp, mv, rm) 🌐
  - 1.2b stdin/stdout/stderr y redirecciones (`>`, `>>`, `2>`, `2>&1`, `<`, `/dev/null`) 🌐
  - 1.2c Pipes (`|`) y exit codes (`$?`, `&&`, `||`, `sys.exit`) 🌐
- 1.3 REPL vs scripts, `python archivo.py`, `if __name__ == "__main__"`
- 1.4 Entornos virtuales: por qué existen, venv, pip, uv, requirements vs lockfile 🌐
- 1.5 Tu primer test: `assert`, pytest, ciclo rojo → verde 🌐
- 1.6 El editor como herramienta: VS Code / Codespaces, linter, formatter, atajos 🌐

### Módulo 2 — Tipos y objetos [PY]
- 2.1 Todo es un objeto: identidad, tipo y valor (`id`, `type`)
- 2.2 Números: `int` de precisión arbitraria, `float` e IEEE 754 (por qué 0.1 + 0.2 ≠ 0.3), `Decimal` 🌐
- 2.3 `bool`, `None` y truthiness
- 2.4 Variables como etiquetas: asignación, referencias, `is` vs `==` 🌐
- 2.5 Mutable vs inmutable y sus consecuencias 🌐
- 2.6 Memoria: stack vs heap, conteo de referencias, garbage collector, interning 🌐
- 2.7 Tipado dinámico y fuerte vs estático y débil; conversión de tipos 🌐

### Módulo 3 — Control de flujo, funciones e intro a Big O [PY] [DSA]
- 3.1 Operadores, precedencia y short-circuit 🌐
- 3.2 `if/elif/else` y `match` (pattern matching)
- 3.3 Bucles `while` / `for`, `range`, `break` / `continue` / `else`
- 3.4 Funciones: definición, retorno, parámetros, docstrings
- 3.5 Qué es la complejidad: contar operaciones, Big O, peor/mejor/promedio caso 🌐
- 3.6 Las complejidades típicas: O(1), O(log n), O(n), O(n log n), O(n²) y complejidad espacial 🌐

### Módulo 4 — Strings, unicode y regex [PY]
- 4.1 Strings inmutables, indexación y slicing
- 4.2 Métodos de strings y por qué concatenar en un bucle es O(n²): `join`
- 4.3 f-strings y formato
- 4.4 Unicode, code points, UTF-8, `encode` / `decode`, el problema de las tildes 🌐
- 4.5 Regex I: patrones, clases de caracteres, cuantificadores 🌐
- 4.6 Regex II: grupos, named groups, greedy vs lazy, cuándo NO usar regex 🌐

### Módulo 5 — Colecciones por dentro [PY] [DSA]
- 5.1 `list`: array dinámico, crecimiento amortizado, Big O de cada operación 🌐
- 5.2 Ordenar: `sort` vs `sorted`, `key`, estabilidad
- 5.3 `tuple`: inmutabilidad, unpacking, `namedtuple`
- 5.4 `dict` I: hash tables por dentro, función hash, colisiones 🌐
- 5.5 `dict` II: métodos, iteración, orden, `defaultdict`, `Counter`
- 5.6 `set` y `frozenset`: operaciones de conjuntos, pertenencia en O(1) 🌐
- 5.7 Copias: shallow vs deep, el bug de las listas anidadas 🌐
- 5.8 Elegir la estructura correcta: tabla de decisión 🌐

### Módulo 6 — Funciones a fondo [PY] [CLEAN]
- 6.1 `*args`, `**kwargs`, keyword-only y positional-only
- 6.2 Scope LEGB, `global`, `nonlocal` 🌐
- 6.3 Funciones como objetos de primera clase 🌐
- 6.4 Closures: qué capturan y cómo 🌐
- 6.5 El default mutable: el bug clásico y por qué ocurre
- 6.6 `lambda`, `map`, `filter`, `reduce`
- 6.7 Funciones puras, efectos secundarios e inmutabilidad (programación funcional) 🌐
- 6.8 Recursión introductoria y el call stack 🌐

### Módulo 7 — Iteración [PY]
- 7.1 Comprehensions (list / dict / set) y cuándo NO usarlas
- 7.2 Protocolo de iteración: iterable vs iterador, `__iter__` / `__next__`
- 7.3 Generadores y `yield`
- 7.4 Evaluación lazy y streaming: procesar archivos gigantes con memoria constante 🌐
- 7.5 `itertools`: `chain`, `groupby`, `islice`, `batched`
- 7.6 Pipelines de generadores y `yield from`

### Módulo 8 — Errores [PY] [CLEAN] [DEBUG]
- 8.1 Excepciones: `try/except/else/finally` y cómo se propagan
- 8.2 Jerarquía de excepciones: capturar lo específico 🌐
- 8.3 Excepciones propias y cuándo crearlas 🌐
- 8.4 EAFP vs LBYL
- 8.5 Context managers: `with`, `__enter__` / `__exit__`, `contextlib`
- 8.6 Fail fast, validar entradas y errores que se explican solos 🌐

---

## FASE 2 — Herramientas de developer

### Módulo 9 — Git I [GIT] 🌐
- 9.1 Por qué control de versiones; git guarda snapshots, no diferencias
- 9.2 `init`, `add`, `commit`: working directory, staging y repositorio
- 9.3 `status`, `diff`, `log`: leer la historia
- 9.4 Buenos commits: atómicos, buenos mensajes, conventional commits
- 9.5 `.gitignore` y qué nunca commitear (secretos)
- 9.6 Deshacer: `restore`, `reset`, `revert`, `--amend` y cuándo usar cada uno
- 9.7 Remotos: `clone`, `push`, `pull`, `fetch` y GitHub

### Módulo 10 — Git II [GIT] 🌐
- 10.1 Branches: qué son realmente (punteros) y qué es `HEAD`
- 10.2 `merge`: fast-forward vs merge commit
- 10.3 Conflictos: leerlos y resolverlos
- 10.4 `rebase` vs `merge` y la regla de oro del rebase
- 10.5 Pull requests: anatomía de un buen PR
- 10.6 Code review: cómo dar y recibir feedback
- 10.7 Flujos de trabajo: trunk-based, GitHub flow, git flow; tags y releases
- 10.8 Rescates: `stash`, `cherry-pick`, `reflog`

### Módulo 11 — Proyecto profesional [CLEAN]
- 11.1 Módulos e imports: cómo busca Python (`sys.path`)
- 11.2 Paquetes, `__init__.py`, imports relativos vs absolutos, imports circulares
- 11.3 Estructura de proyecto: src layout
- 11.4 `pyproject.toml` y uv: dependencias, lockfile, versionado semántico 🌐
- 11.5 Linters y formatters: ruff y por qué automatizar el estilo 🌐
- 11.6 pre-commit hooks 🌐
- 11.7 README, documentación y docstrings 🌐

### Módulo 12 — Testing [TEST] 🌐
- 12.1 Por qué testear; pirámide de tests: unitarios, integración, end-to-end
- 12.2 pytest a fondo: estructura Arrange-Act-Assert y nombres de tests
- 12.3 Fixtures
- 12.4 `parametrize` y casos borde
- 12.5 Testear excepciones y salidas
- 12.6 Test doubles: mocks, stubs, fakes y `monkeypatch`
- 12.7 Cuándo NO mockear: tests frágiles
- 12.8 TDD: rojo → verde → refactor
- 12.9 Cobertura y sus límites
- 12.10 Property-based testing con hypothesis

### Módulo 13 — Debugging [DEBUG]
- 13.1 Leer un traceback de abajo hacia arriba 🌐
- 13.2 Método científico de debugging: reproducir, aislar, hipótesis, verificar 🌐
- 13.3 `pdb`, `breakpoint()` y el debugger del editor
- 13.4 `logging`: niveles, handlers y por qué no `print` 🌐
- 13.5 Logging estructurado y contexto 🌐
- 13.6 Bugs típicos de Python y cómo cazarlos
- 13.7 `git bisect`: encontrar el commit culpable 🌐

---

## FASE 3 — Diseño de software

### Módulo 14 — Clean code [CLEAN] 🌐
- 14.1 Qué es código limpio y por qué importa: el código se lee muchas más veces de las que se escribe
- 14.2 Nombres
- 14.3 Funciones pequeñas, una sola responsabilidad, niveles de abstracción
- 14.4 Argumentos y flags booleanos
- 14.5 Comentarios: cuándo sí y cuándo no
- 14.6 DRY, KISS, YAGNI y sus trampas
- 14.7 Code smells I
- 14.8 Code smells II
- 14.9 Refactoring: extract, inline, rename, siempre con tests como red
- 14.10 Manejo de errores limpio y guard clauses

### Módulo 15 — Programación orientada a objetos [PY] [DESIGN]
- 15.1 Clases y objetos: por qué existen y qué es `self`
- 15.2 Atributos de clase vs de instancia
- 15.3 Métodos de instancia, `@classmethod`, `@staticmethod`
- 15.4 Encapsulación en Python: `_`, `__` y `@property`
- 15.5 Dunder methods I: `__repr__`, `__str__`, `__eq__`, `__hash__`
- 15.6 Dunder methods II: `__len__`, `__getitem__`, `__iter__`, operadores
- 15.7 `dataclasses`
- 15.8 Herencia, `super()` y MRO
- 15.9 Composición vs herencia 🌐
- 15.10 Cuándo NO usar clases

### Módulo 16 — SOLID e interfaces [DESIGN] 🌐
- 16.1 Acoplamiento y cohesión
- 16.2 S — Single Responsibility
- 16.3 O — Open/Closed
- 16.4 L — Liskov Substitution
- 16.5 I — Interface Segregation
- 16.6 D — Dependency Inversion
- 16.7 Interfaces en Python: ABC vs Protocol (duck typing)
- 16.8 Inyección de dependencias sin frameworks y testabilidad

### Módulo 17 — Tipado [PY] [CLEAN]
- 17.1 Tipado estático vs dinámico y type hints 🌐
- 17.2 Tipos básicos, `Optional`, `Union`, colecciones
- 17.3 mypy: configurarlo y leer sus errores
- 17.4 Generics y `TypeVar`
- 17.5 `Protocol`, `TypedDict`, `Literal`, `Callable`
- 17.6 pydantic: validar datos en las fronteras del sistema 🌐

### Módulo 18 — Patrones de diseño [DESIGN] 🌐
- 18.1 Qué es un patrón, por qué existen y sus 3 familias
- 18.2 Factory
- 18.3 Builder y Abstract Factory
- 18.4 Singleton y por qué en Python suele ser antipatrón
- 18.5 Adapter y Facade
- 18.6 Patrón Decorator vs `@decorador` de Python, y Proxy
- 18.7 Strategy (con funciones de primera clase)
- 18.8 Observer / pub-sub
- 18.9 Command, Template Method y State
- 18.10 Repository y Unit of Work
- 18.11 Integrador: refactorizar con patrones y cuándo NO usarlos

### Módulo 19 — Decoradores y metaprogramación [PY]
- 19.1 Decoradores desde cero (con closures)
- 19.2 `functools.wraps` y decoradores con argumentos
- 19.3 Decoradores útiles: timing, retry, cache
- 19.4 `functools`: `lru_cache`, `partial`, `singledispatch`
- 19.5 Descriptores: cómo funciona `property` por dentro
- 19.6 Metaprogramación ligera: `getattr`, `__getattr__`, introspección, y cuándo es mala idea

---

## FASE 4 — Estructuras de datos y algoritmos (nivel entrevista) 🌐

### Módulo 20 — Arrays y strings [DSA]
- 20.1 Cómo enfrentar un problema de entrevista: aclarar, ejemplos, fuerza bruta, optimizar, comunicar
- 20.2 Hashing para contar y buscar
- 20.3 Two pointers
- 20.4 Sliding window de tamaño fijo
- 20.5 Sliding window de tamaño variable
- 20.6 Prefix sums
- 20.7 Matrices y recorridos

### Módulo 21 — Stacks, queues y linked lists [DSA]
- 21.1 Stack: implementación y casos de uso
- 21.2 Monotonic stack
- 21.3 Queue y `deque`
- 21.4 Linked list: implementación
- 21.5 Linked list: técnicas (fast/slow pointers, invertir)
- 21.6 LRU cache (dict + linked list)

### Módulo 22 — Recursión, ordenamiento y búsqueda [DSA]
- 22.1 Recursión a fondo
- 22.2 Backtracking I: subconjuntos y permutaciones
- 22.3 Backtracking II: poda
- 22.4 Merge sort
- 22.5 Quick sort y por qué O(n log n) es el límite para ordenar por comparación
- 22.6 Búsqueda binaria clásica
- 22.7 Búsqueda binaria sobre la respuesta y `bisect`

### Módulo 23 — Árboles y heaps [DSA]
- 23.1 Árboles: vocabulario y recorridos DFS
- 23.2 BFS por niveles
- 23.3 Problemas recursivos en árboles
- 23.4 Binary search trees
- 23.5 Árboles balanceados y B-trees (el puente a los índices de bases de datos)
- 23.6 Heaps y `heapq`
- 23.7 Top-K y merge de K listas
- 23.8 Tries

### Módulo 24 — Grafos [DSA]
- 24.1 Representaciones: lista y matriz de adyacencia
- 24.2 BFS y camino más corto sin pesos
- 24.3 DFS, ciclos y componentes
- 24.4 Grids como grafos
- 24.5 Topological sort (la base de Airflow, make y los gestores de dependencias)
- 24.6 Dijkstra
- 24.7 Union-Find

### Módulo 25 — Programación dinámica y greedy [DSA]
- 25.1 Qué es DP: subproblemas solapados y memoización
- 25.2 Tabulación
- 25.3 DP en una dimensión
- 25.4 DP en dos dimensiones
- 25.5 Knapsack y variantes
- 25.6 DP en strings: LCS y edit distance
- 25.7 Greedy y cuándo funciona
- 25.8 Problemas de intervalos

---

## FASE 5 — Backend y web

### Módulo 26 — Cómo funciona la web [WEB] 🌐
- 26.1 Modelo cliente-servidor: qué pasa cuando escribes una URL
- 26.2 IP, puertos, TCP vs UDP
- 26.3 DNS
- 26.4 HTTP: requests, métodos y status codes
- 26.5 Headers, cookies y caché HTTP
- 26.6 HTTPS y TLS
- 26.7 HTTP/2, WebSockets y CORS

### Módulo 27 — APIs REST con FastAPI [BACK]
- 27.1 Qué es una API y qué es REST: recursos y URLs 🌐
- 27.2 FastAPI: tu primera API y routing
- 27.3 Modelos de request y response con pydantic
- 27.4 Status codes y manejo de errores 🌐
- 27.5 Idempotencia y métodos seguros 🌐
- 27.6 Paginación, filtros y ordenamiento 🌐
- 27.7 Versionado, contratos y OpenAPI 🌐
- 27.8 Testing de APIs
- 27.9 Middlewares y dependencias de FastAPI
- 27.10 Sync vs async en una API

### Módulo 28 — Bases de datos [DB]
- 28.1 Modelo relacional visto desde la aplicación 🌐
- 28.2 Modelado: entidades, relaciones y cardinalidad 🌐
- 28.3 Normalización (1FN–3FN) y cuándo desnormalizar 🌐
- 28.4 Índices: B-tree por dentro, cuándo ayudan, `EXPLAIN` 🌐
- 28.5 Transacciones y ACID 🌐
- 28.6 Niveles de aislamiento y anomalías 🌐
- 28.7 Conectar desde Python: DB-API, psycopg, parámetros y SQL injection
- 28.8 SQLAlchemy Core
- 28.9 SQLAlchemy ORM
- 28.10 El problema N+1 🌐
- 28.11 Migraciones con Alembic
- 28.12 NoSQL: documentos, key-value, columnar y cuándo usar cada uno 🌐

### Módulo 29 — Seguridad [SEC] 🌐
- 29.1 Mentalidad de seguridad y threat modeling básico
- 29.2 Hash de contraseñas: bcrypt / argon2 y salt
- 29.3 Autenticación: sesiones vs JWT
- 29.4 OAuth2 y OpenID Connect
- 29.5 Autorización: roles y permisos
- 29.6 OWASP Top 10 I: injection, XSS, CSRF
- 29.7 OWASP Top 10 II: SSRF, deserialización insegura, dependencias vulnerables
- 29.8 Manejo de secretos

### Módulo 30 — Arquitectura de backend [DESIGN] [BACK]
- 30.1 Monolito, monolito modular y microservicios 🌐
- 30.2 Arquitectura en capas 🌐
- 30.3 Services y repositories
- 30.4 Clean / hexagonal architecture 🌐
- 30.5 Configuración y la 12-factor app 🌐
- 30.6 Domain-driven design básico 🌐
- 30.7 Integrador: reestructurar una API en capas

### Módulo 31 — Consumir APIs externas [BACK] [DATA]
- 31.1 httpx: requests, sesiones y timeouts
- 31.2 Errores de red, reintentos con backoff exponencial y jitter 🌐
- 31.3 Paginación (offset y cursor) y rate limits 🌐
- 31.4 Autenticación con APIs externas
- 31.5 Webhooks 🌐
- 31.6 Testear código que llama APIs

---

## FASE 6 — Concurrencia y rendimiento

### Módulo 32 — Concurrencia [ASYNC]
- 32.1 Concurrencia vs paralelismo; procesos vs threads 🌐
- 32.2 El GIL
- 32.3 `threading` y race conditions 🌐
- 32.4 Locks y deadlocks 🌐
- 32.5 `multiprocessing`
- 32.6 `concurrent.futures`
- 32.7 asyncio I: event loop y coroutines
- 32.8 asyncio II: tasks, `gather` y semáforos
- 32.9 Elegir el modelo: I/O-bound vs CPU-bound 🌐

### Módulo 33 — Rendimiento [DEBUG] [SYS]
- 33.1 Medir antes de optimizar: `timeit` 🌐
- 33.2 `cProfile` y cómo leer un perfil
- 33.3 Memoria: `tracemalloc`, generadores vs listas
- 33.4 Caché e invalidación 🌐
- 33.5 Redis como caché 🌐
- 33.6 Optimizaciones típicas en Python

---

## FASE 7 — Data engineering

### Módulo 34 — Archivos y formatos [DATA]
- 34.1 `pathlib` y manejo de archivos
- 34.2 CSV a fondo: dialectos, encoding y archivos sucios
- 34.3 JSON: estructuras anidadas y normalización
- 34.4 `datetime`: naive vs aware
- 34.5 Zonas horarias y por qué se guarda en UTC 🌐
- 34.6 Formatos columnares: parquet y por qué es más rápido 🌐
- 34.7 Compresión y archivos grandes

### Módulo 35 — DataFrames [DATA]
- 35.1 pandas: Series, DataFrame e índice
- 35.2 Seleccionar y filtrar
- 35.3 `groupby` / `agg` comparado con `GROUP BY`
- 35.4 `merge` / `join` comparado con SQL
- 35.5 Vectorización vs `apply`
- 35.6 Datos faltantes y tipos
- 35.7 polars: modo lazy y expresiones
- 35.8 DuckDB: SQL directo sobre archivos
- 35.9 Cuándo usar pandas, polars, DuckDB o la base de datos

### Módulo 36 — ETL / ELT [DATA] 🌐
- 36.1 ETL vs ELT
- 36.2 Idempotencia en pipelines
- 36.3 Cargas completas vs incrementales; watermarks
- 36.4 Upserts y deduplicación
- 36.5 Change Data Capture (CDC)
- 36.6 Slowly Changing Dimensions tipo 1 y 2
- 36.7 Arquitectura medallón
- 36.8 Batch vs streaming

### Módulo 37 — Calidad de datos [DATA] [TEST] 🌐
- 37.1 Dimensiones de la calidad de datos
- 37.2 Validación con pydantic y pandera
- 37.3 Contratos de datos
- 37.4 Tests de datos
- 37.5 Observabilidad de datos

### Módulo 38 — Orquestación y dbt [DATA]
- 38.1 Qué es un orquestador: DAGs, tareas y dependencias 🌐
- 38.2 Scheduling, cron y backfills 🌐
- 38.3 Airflow: conceptos
- 38.4 Prefect / Dagster y el enfoque de assets
- 38.5 dbt I: modelos y refs
- 38.6 dbt II: tests, documentación y modelos incrementales
- 38.7 Reintentos, alertas y SLAs 🌐

### Módulo 39 — Modelado analítico [DATA] [DB] 🌐
- 39.1 OLTP vs OLAP
- 39.2 Star schema: hechos y dimensiones
- 39.3 Granularidad
- 39.4 Warehouse, lake y lakehouse
- 39.5 Particionamiento y clustering
- 39.6 Costos y rendimiento en la nube

---

## FASE 8 — Producción y system design

### Módulo 40 — Docker [OPS] 🌐
- 40.1 El problema "en mi máquina funciona"; VM vs contenedor; namespaces y cgroups
- 40.2 Imágenes vs contenedores y capas; `docker run`, `ps`, `logs`, `exec`
- 40.3 Dockerfile I: `FROM`, `RUN`, `COPY`, `CMD` vs `ENTRYPOINT`
- 40.4 Dockerfile II: caché de capas, `.dockerignore`, multi-stage, usuario no root
- 40.5 Volúmenes y persistencia
- 40.6 Redes: puertos y comunicación entre contenedores
- 40.7 Docker Compose: app + Postgres
- 40.8 Producción: variables de entorno, secretos, healthchecks, imágenes livianas
- 40.9 Integrador: dockerizar una API FastAPI con Postgres

### Módulo 41 — CI/CD y operación [OPS] [GIT] 🌐
- 41.1 Qué es CI/CD y por qué existe
- 41.2 GitHub Actions: workflows, jobs y steps
- 41.3 Pipeline de calidad: lint + tipos + tests en cada PR
- 41.4 Matrices, caché y secretos
- 41.5 Build y publicación de imágenes
- 41.6 Estrategias de deploy: blue-green, canary, rollback
- 41.7 Observabilidad en producción: logs, métricas y trazas

### Módulo 42 — System design I: fundamentos [SYS] 🌐
- 42.1 Cómo abordar una entrevista de system design
- 42.2 Estimaciones back-of-the-envelope
- 42.3 Escalado vertical vs horizontal y load balancers
- 42.4 Caché distribuida y CDN
- 42.5 Replicación y sharding
- 42.6 Teorema CAP y consistencia eventual
- 42.7 Colas y mensajería: pub/sub y Kafka
- 42.8 Rate limiting y circuit breakers
- 42.9 Microservicios: comunicación y manejo de fallos

### Módulo 43 — System design II: casos [SYS] [DATA] 🌐
- 43.1 URL shortener
- 43.2 Rate limiter
- 43.3 Sistema de notificaciones
- 43.4 Feed / timeline
- 43.5 Pipeline de eventos en tiempo real
- 43.6 Plataforma de datos para una empresa
- 43.7 Design docs: cómo escribirlos
- 43.8 Simulación de entrevista completa
