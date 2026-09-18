| Caso | Expresión | Contexto inicial | Resultado obtenido |
|------|-----------|------------------|--------------------|
| 1 | `AVANZAR` | — | <img width="400" height="48" alt="image" src="https://github.com/user-attachments/assets/a6e3f5a2-6ee0-4d13-a2f7-a5305c854fa7" />|
| 2 | `AVANZAR + DISPARAR` | enemigo=true, vida=100 | <img width="475" height="68" alt="image" src="https://github.com/user-attachments/assets/e00ed485-f1ae-4306-8838-b942243777ab" /> |
| 3 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=true | Dispara |
| 4 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=false | Avanza |
| 5 | `DISPARAR` seguido de `SI VIDA_BAJA ENTONCES DISPARAR SINO AVANZAR` | enemigo=true, vida=50 | El primer disparo deja la vida en 10; la condición lee ese nuevo valor (no el 50 inicial) y elige "rematar" con otro disparo |