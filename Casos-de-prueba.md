| Caso | Expresión | Contexto inicial | Resultado obtenido |
|------|-----------|------------------|--------------------|
| 1 | `AVANZAR` | — | La nave avanza (energía 100→95) |
| 2 | `AVANZAR + DISPARAR` | enemigo=true, vida=100 | Avanza y luego dispara (vida enemigo 100→60) |
| 3 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=true | Dispara |
| 4 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=false | Avanza |
| 5 | `DISPARAR` seguido de `SI VIDA_BAJA ENTONCES DISPARAR SINO AVANZAR` | enemigo=true, vida=50 | El primer disparo deja la vida en 10; la condición lee ese nuevo valor (no el 50 inicial) y elige "rematar" con otro disparo |