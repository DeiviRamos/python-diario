# Registro de errores (repaso espaciado)

Reglas:
- Error nuevo → Veces=1, Nivel=0, Próximo repaso = hoy+1, Estado=abierto.
- Error repetido → Veces+1, Nivel=0, Próximo repaso = hoy+1.
- Repaso bien resuelto → Nivel 0→1 (+3 días), 1→2 (+7 días), 2→3 (+14 días); acierto en Nivel 3 → superado.
- Repaso fallado → Veces+1, Nivel=0, Próximo repaso = hoy+1.

| ID | Fecha | Tema | Qué hice | Por qué está mal | Concepto | Veces | Nivel | Próximo repaso | Estado |
|---|---|---|---|---|---|---|---|---|---|
