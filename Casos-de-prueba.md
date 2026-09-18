| Caso | Expresión | Contexto inicial | Resultado obtenido |
|------|-----------|------------------|--------------------|
| 1 | `AVANZAR` | — | <img width="400" height="48" alt="image" src="https://github.com/user-attachments/assets/a6e3f5a2-6ee0-4d13-a2f7-a5305c854fa7" />|
| 2 | `AVANZAR + DISPARAR` | enemigo=true, vida=100 | <img width="475" height="68" alt="image" src="https://github.com/user-attachments/assets/e00ed485-f1ae-4306-8838-b942243777ab" /> |
| 3 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=true | <img width="480" height="42" alt="image" src="https://github.com/user-attachments/assets/410e6759-bb38-473a-8021-2703cc810e80" /> |
| 4 | `SI ENEMIGO ENTONCES DISPARAR SINO AVANZAR` | enemigo=false | <img width="402" height="42" alt="image" src="https://github.com/user-attachments/assets/732d4ee3-8e6b-4edb-b901-9d159329787f" /> |
| 5 | `DISPARAR` seguido de `SI VIDA_BAJA ENTONCES DISPARAR SINO AVANZAR` | enemigo=true, vida=50 | <img width="496" height="72" alt="image" src="https://github.com/user-attachments/assets/21341dc9-d065-4653-a14c-8afab0e1ccfd" /> |