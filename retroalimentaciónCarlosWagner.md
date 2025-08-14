**Nombre del equipo que prueba:** Carlos Wagner Escobar Guevara  
**Nombre del equipo dueño del código:** Carlos Wagner Escobar Guevara  
**Fecha:** 14/8/2025

| Atributo            | Valor   |
|---------------------|---------|
| Nombre del guerrero | Ninguno |
| Vida base           | Ninguno |
| Ataque base         | 10      |
| Defensa base        | 12      |
| Velocidad           | Ninguno |

Prueba el guerrero con enemigos que tengan distintos niveles de fuerza, vida y velocidad.

| Enemigo # | Vida | Ataque | Velocidad | ¿Ganó el guerrero? | Observaciones  |
|-----------|------|--------|-----------|--------------------|----------------|
| 1         |  46  |   46   |     0     |        no          | Pelee contra un enemigo sin aumentar fuerza o resistencia |
| 2         |  19  |   19   |     0     |        si          | Este enemigo era garantizado ganarle ya que con los valores inciales se puede ganar |
| 3         |  78  |   78   |     0     |        no          | Entrene fuerza y resistencia pero aun asi no se pudo ganar porque el enemigo que aparecio era muy fuerte |
| 4         |  52  |   52   |     0     |        si          | Era fuerte el enemigo pero despues de entrenar este enemigo fue derrotado |
| 5         |  81  |   81   |     0     |        si          | Despues de entrenar fuerza y resistencia de nuevo pelee contra este enemigo muy fuerte pero si se tenia suficiente poder para derrotarlo |

- ¿Aumenta la fuerza después de entrenar? ✅  
- ¿Consume energía de forma proporcional a las horas? ✅ 
- ¿El entrenamiento respeta el límite de 6 horas? ❌  
- Observaciones:  
  La fuerza aumenta como debe por cada hora igual que se consume la cantidad de energia por hora pero el limite de entrenamiento es solo 5 horas

- ¿Aumenta la resistencia? ✅
- ¿Afecta otras estadísticas? (por ejemplo, menos energía) ✅ 
- ¿Tiene sentido el impacto por hora entrenada? ❌  
- Observaciones:  
  Si aumenta la resistencia ademas de dar experiencia y consumir energia pero comparado con el entrenamiento de fuerza el resistencia da un punto menos de resistencia al coste de dar un punto de experiencia adicional, es raro que sea asi ya que igual se consume la misma cantidad de energia solo para tener un punto de resistencia menos pero mas experiencia que es muy poca, se siente que beneficia mas entrenar fuerza que resistencia

- ¿Recupera energía al descansar? ✅  
- ¿Se evita sobrecargar la energía (por ejemplo, pasar de 100)? ✅ 
- Observaciones:  
  Se recarga toda la energia del guerrero al sumar el valor de energia con mas del limite de energia y luego ponerlo al limite con otra funcion dentro del mismo metodo de dormir

- ¿El personaje sube de nivel correctamente con la experiencia acumulada? ✅
- ¿Se siente balanceado el avance del personaje? ❌  
- ¿Hay consecuencias claras si no tiene energía (por ejemplo, no puede entrenar)? ✅  
- Observaciones:  
  Subir de nivel funciona bien pero no aumenta el limite de experiencia para subir de nivel de nuevo ademas de que los enemigos en un punto van a ser muy simples al entrenar demasiada fuerza y resistencia, quedarse sin energia si da consecuencias como no entrenar y no pelear

| Requisito                                                        | Cumple ✅ / ❌ | Comentarios |
|------------------------------------------------------------------|-----------------|-------------|
| Menú interactivo con `switch` que se repite                      |        ✅       | El menu para elegir opciones funciona bien con el switch |
| Al menos una función por actividad (Ej: `EntrenarFuerza()`)      |        ✅       | Si se usa una funcion para que cada actividad funcione de forma correcta |
| Uso de operadores aritméticos, lógicos y de comparación          |        ✅       | Si se usan estos para que los valores del guerrero esten entre los limites establecidos [Ejemplo: if (Energia > 80) Energia = 80;] |
| Condiciones para subir de nivel, agotarse o perder una batalla   |        ✅       | Si hay condiciones para estos 3 |
| Validaciones de energía y límites                                |        ✅       | Si resta la energia por acciones y la accion de dormir lo restaura todo sin que se salga del limite de 80 |
| Decisión del usuario sobre cuántas horas invertir por acción     |        ✅       | Las opciones de entrenar fuerza y resistencia tienen una seleccion de horas |
| Uso de estructuras de control (`if`, `for`, `do-while`, etc.)    |        ✅       | Se usan para mantener el codigo funcional en basicamente todo el codigo [Ejemplo: if (horasMaximas == 0) {Console.WriteLine("Ya no tienes energia para entrenar fuerza!"); return;}] |

El juego esta funcional pero faltan algunos datos adicionales como la vida y velocidad del guerrero y los enemigos, opcion para elegir nombre para el guerrero, tener enemigos mas fuertes cuando subas de nivel, tener un limite de fuerza y resistencia dependiendo del nivel, aumentar la cantidad de experiencia que se necesite para mejorar de nivel cuando se suba un nivel, puede servir algo que haga que solo puedes hacer entrenamiento fuerza y resistencia una vez al dia, pero en general puedes agregarle cualquier cosa que pueda hacer el juego mas balanceado y divertido pero estas son mis sugerencias.