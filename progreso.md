# Progreso

| Campo | Valor |
|---|---|
| Fase actual | Fase 1 — Fundamentos del lenguaje |
| Módulo actual | 1 — Cómo corre Python [PY] [TEST] |
| Lección actual | 1.2b stdin/stdout/stderr, redirecciones, pipes y exit codes [PY] 🌐 — enviada el 2026-12-11, ejercicios pendientes |
| Última lección vista | 1.2a refuerzo (2026-12-07, respondida el 2026-12-09; sus repasos E001 y E004 siguen en la sesión del 2027-01-01; E011, en la del 2026-12-26) |
| Racha | 4 días |
| Días totales | 4 |
| Lecciones completadas | 2 / 326 (1.1, 1.2a) |
| Tickets aprobados | 0 |
| Casos reales entregados | 2 |

## Temas dominados
- Modelo de pila del bytecode: LOAD apila, BINARY_OP saca cima = derecho y siguiente = izquierdo, STORE/RETURN sacan (P1, P1 extra, P2 del 2026-12-06 ✅)
- Rutas absolutas/relativas, `.` `..`, `cd`/`pwd`/`mkdir -p`/`cp -r` (1.2a)
- `mv` mueve / renombra / sobrescribe / falla según el destino (ej3 2026-12-07 ✅)
- Pipeline tokenizer → parser → compilador → bytecode → VM

## Temas en refuerzo (repaso espaciado en errores.md)
- E001 Intérprete (CPython) vs JIT (PyPy, V8, JVM) — Veces 2 · repaso 2026-12-07
- E002 Solo los módulos importados dejan .pyc (recorrer TODOS los imports) — repaso 2026-12-07
- E004 Lo previo a un error de ejecución corre; el error detiene lo que sigue — Veces 2 · repaso 2026-12-07
- E005 Una comparación devuelve True/False directo — Nivel 1 · repaso 2026-12-09
- E006 La lentitud es por instrucción del eval loop, no por compilar — repaso 2026-12-07
- E007 `rm -f` no salta permisos (eso es `sudo`) y no reclama si el archivo no existe — Veces 2 · repaso 2026-12-10
- E008 `~` es absoluta abreviada; relativa = desde el cwd con `..` — repaso 2026-12-07
- E009 `mv` renombra si el destino no es carpeta — repaso 2026-12-07
- E010 El cwd es estado: cada `cd` afecta lo que sigue; subir N niveles = `..` N veces — Veces 2 · repaso 2026-12-10
- E011 Typos en nombres de archivo: Tab + verificar con `ls` (Veces 3) — repaso 2026-12-10
- E012 Sin comillas escritas, cada palabra separada por espacio es un argumento aparte — Veces 2 · repaso 2026-12-10
- E013 `cd a/b` recorre todos los tramos: quedas en `b` — repaso 2026-12-10
- E014 🌐 Calidad: responder todo lo que pide el enunciado (checklist) — Veces 3 · repaso 2026-12-10
- E003 SyntaxError no ejecuta nada — Nivel 1 · repaso 2026-12-08
- Hábito 🌐: al predecir salidas, recorrer línea por línea y anotar cada efecto (falló en E004: no vio `dias = 0`; en E002 omitió config; en ej4 de 1.2a omitió un paso) — patrón recurrente
