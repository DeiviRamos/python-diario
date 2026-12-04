# python-diario 🐍

Rutina diaria de Deivi para llegar a nivel de software engineer + data engineer top, partiendo desde lo básico.

## Cómo funciona

```
7:00 AM ─▶ llega la sesión ─▶ 25 min lección + 15 min autoevaluación
                              ─▶ aparte: ejercicios · caso real · repasos · ticket
        ─▶ respondo en el chat ─▶ corrección ─▶ todo queda guardado acá
```

| Día | Qué toca |
|---|---|
| Lun–Jue | Lección + ejercicios + repasos |
| Viernes | Lo mismo + 🎯 entrevista (rota entre Python/DSA, diseño y data engineering) |
| Sábado | 🛠️ Mini proyecto + 🎫 ticket de la semana |
| Domingo | 📖 Leer código real |

## Archivos

| Archivo | Qué es |
|---|---|
| `plan.md` | Las 326 lecciones: 8 fases, 43 módulos |
| `PROMPT.md` | Instrucciones del profesor (tarea programada) |
| `progreso.md` | Dónde voy |
| `errores.md` | Errores con repaso espaciado |
| `tickets.md` | Tickets del proyecto acumulativo |
| `estado.json` | Datos del panel |
| `dias/` | Una sesión por día, con mis respuestas y la corrección |
| `proyecto/` | El proyecto que crece todo el año |
| `index.html` | Panel de progreso |

## Correr los tests de un día

```bash
pytest dias/AAAA-MM-DD/
```
