# Registro de errores (repaso espaciado)

Reglas:
- Error nuevo → Veces=1, Nivel=0, Próximo repaso = hoy+1, Estado=abierto.
- Error repetido → Veces+1, Nivel=0, Próximo repaso = hoy+1.
- Repaso bien resuelto → Nivel 0→1 (+3 días), 1→2 (+7 días), 2→3 (+14 días); acierto en Nivel 3 → superado.
- Repaso fallado → Veces+1, Nivel=0, Próximo repaso = hoy+1.

| ID | Fecha | Tema | Qué hice | Por qué está mal | Concepto | Veces | Nivel | Próximo repaso | Estado |
|---|---|---|---|---|---|---|---|---|---|
| E001 | 2026-12-04 | 1.1 Intérprete vs JIT | Dije que el eval loop pasa el bytecode a código máquina | El eval loop lee y ejecuta cada instrucción saltando a código C ya compilado; traducir a máquina es lo que hace un JIT | Intérprete (CPython) vs JIT (PyPy, V8, JVM) | 2 | 0 | 2026-12-07 | abierto |
| E002 | 2026-12-04 | 1.1 Quién genera el .pyc | Dije que util se cachea por tener "funciones ya establecidas" | El .pyc lo escribe el sistema de imports; el script principal corre como __main__ sin pasar por él | Solo los módulos importados dejan .pyc | 1 | 0 | 2026-12-07 | abierto |
| E003 | 2026-12-04 | 1.1 SyntaxError | Dije que b.py imprimía "hola" antes del SyntaxError | El archivo se parsea completo antes de ejecutar; si el parser falla no corre nada | SyntaxError (fase compilar) = no se ejecuta ninguna línea | 1 | 1 | 2026-12-08 | abierto |
| E004 | 2026-12-05 | 1.1 Fases compilar/ejecutar | En ej2 dije que solo se imprimía "Antes de calcular" y omití el primer print | Un error de ejecución (NameError) detiene el programa en esa línea, pero todo lo anterior ya corrió | Lo previo a un error de ejecución sí corre; el error detiene lo que sigue | 2 | 0 | 2026-12-07 | abierto |
| E005 | 2026-12-05 | 1.1 Leer bytecode (dis) | En ej3 traduje COMPARE_OP + RETURN_VALUE como `if falta > 0: return falta` | Sin POP_JUMP_IF_* no hay if; RETURN_VALUE devuelve la cima = el bool de la comparación | Una comparación produce True/False y se puede devolver directo | 1 | 0 | 2026-12-06 | abierto |
| E006 | 2026-12-06 | 1.1 Por qué Python es lento | Dije que el for es lento porque se tokeniza, parsea y compila | Compilar ocurre una sola vez antes de ejecutar; la lentitud es por iteración: varias instrucciones de bytecode por vuelta, cada una despachada por el eval loop con chequeo de tipos y objetos nuevos | Costo por instrucción del eval loop (no de la compilación) | 1 | 0 | 2026-12-07 | abierto |
| E007 | 2026-12-06 | 1.2a rm -f | Dije que `-f` borra igual lo que necesita permisos de administrador | `-f` (force) solo evita preguntar y no reclama si el archivo no existe; no salta permisos (eso es `sudo`) | `rm -f` = sin confirmación ni avisos ≠ `sudo` = permisos de admin | 1 | 0 | 2026-12-07 | abierto |
| E008 | 2026-12-06 | 1.2a ~ es absoluta | En ej2 b) di `~/aceleradora/scripts/reporte.py` como ruta relativa | El shell reemplaza `~` por /home/deivi antes de ejecutar: es una ruta absoluta abreviada; relativa = no empieza con / ni ~ | Ruta relativa (desde el cwd, con `..`) vs absoluta (`/` o `~`) | 1 | 0 | 2026-12-07 | abierto |
| E009 | 2026-12-06 | 1.2a mv renombra | Dije que `mv reporte_final.csv reporte_dic.csv` falla por no haber carpeta destino | Si el destino no es una carpeta existente, `mv` renombra el archivo (mover = cambiarle la ruta, incluido el nombre) | `mv` mueve o renombra según si el destino es carpeta existente | 1 | 0 | 2026-12-07 | abierto |
| E010 | 2026-12-06 | 1.2a Secuencias de comandos | En ej4 omití volver con `cd ../../..` y el `ls` relativo falló desde diciembre/ | Cada `cd` cambia el cwd de todos los comandos siguientes; una ruta relativa se lee desde donde quedaste | El cwd es estado: seguirlo paso a paso; subir N niveles = `..` N veces | 1 | 0 | 2026-12-07 | abierto |
| E011 | 2026-12-06 | 1.2a Nombres exactos (calidad) | Typos en nombres de archivo: `resumen_vestas.csv` (ej4) y `ventas_fintechs.csv` (caso real) | Un programa busca el nombre exacto; un carácter de más o de menos = archivo no encontrado | Usar Tab para autocompletar y revisar con `ls` después de crear/mover | 2 | 0 | 2026-12-07 | abierto |
