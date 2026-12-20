---
schemaVersion: 1
id: b56305db-7e31-443f-93e1-a665cc98aa8e
sequence: 43
course: juegos-naipes
stepId: sevens
title: Sevens
publishedAt: 2026-12-20T09:08:38.510Z
generationDate: 2026-12-20
summary: Sevens es un juego de descarte por secuencias que utiliza una baraja
  francesa completa. El objetivo es ser el primero en quedarse sin cartas,
  extendiendo corridas ascendentes o descendentes a partir de los sietes de cada
  palo. El juego se adapta a 3‑8 jugadores y se juega con la baraja completa sin
  retirar cartas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: ce809cf5c5ec4c73c496ebabd9b2b765a2380741fd1e4800197986ac9e72807b
---

## Por qué ahora

En el recorrido de juegos de naipes, Sevens introduce la mecánica de construcción simultánea de varias corridas, lo que refuerza la planificación de mano y la observación de los descartes de los oponentes. Después de haber estudiado juegos de captura y de bazas, este paso permite al alumno practicar la gestión de múltiples hilos de juego sin depender de apuestas o de componentes ocultos. La regla de pasar (knock) obliga a reconocer cuándo no existen jugadas legales, una habilidad esencial para juegos posteriores que emplean descartes obligatorios. Además, el rango amplio de jugadores (3‑8) lo hace útil para grupos sociales habituales.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 3 – 8
- **Baraja:** 52 cartas francesas, sin retirar ninguna.
- **Objetivo:** Descartar todas las cartas de la mano extendiendo corridas a partir de los sietes.
- **Valor de las cartas:** Los valores siguen el orden numérico tradicional (A = 1, 2‑10, J = 11, Q = 12, K = 13). No hay valores especiales para el conteo de puntos, salvo en la variante de penalización.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador que posea cualquier siete puede iniciar una corrida colocando ese siete sobre la mesa. Si varios jugadores tienen sietes, el que lo haga primero según el orden de turno inicia.
- **Obligaciones:** En su turno, el jugador debe colocar una carta que continúe alguna corrida existente, ya sea la carta inmediatamente superior o inferior del mismo palo. Si no posee una jugada legal, debe pasar (knock).
- **Reposición:** No hay reposición de cartas durante la partida.
- **Excepciones y desempates:** No existen cartas de comodín. Si dos jugadores se quedan sin cartas en el mismo turno (por ejemplo, al jugar la última carta de una corrida), se declara empate y se reparten puntos según la variante de penalización.

### Preparación
1. El crupier reparte todas las cartas una a una en sentido horario. Con número impar de jugadores, algunos recibirán una carta más que otros; esto no afecta la mecánica.
2. Cada jugador revisa su mano sin mostrarla.

### Turnos y desarrollo de la partida
- **Inicio:** El jugador que tenga un siete coloca esa carta sobre la mesa, iniciando la primera corrida de ese palo.
- **Jugada legal:** Después, cualquier jugador puede añadir a cualquier corrida existente la carta inmediatamente superior o inferior del mismo palo. Por ejemplo, si la mesa muestra 7♢, pueden jugar 6♢ o 8♢. Si ya hay 6♢ y 7♢, el siguiente legal sería 5♢ o 8♢, respectivamente.
- **Paso (knock):** Cuando un jugador no posee ninguna carta que continúe una corrida, anuncia "pasa" y su turno termina.
- **Continuación:** El juego sigue hasta que un jugador quede sin cartas. Esa persona gana la ronda.

### Final de mano y puntuación
- **Regla básica:** El ganador se lleva la ronda sin recibir puntos; los demás pueden registrar una penalización basada en el número de cartas que les quedan en mano.
- **Variante de penalización:** Cada carta cuenta como un punto; las figuras (J, Q, K) valen 10 puntos cada una. El total de puntos de los perdedores se suma y se registra como puntuación del ganador en rondas subsiguientes. El juego completo finaliza cuando se alcanza una puntuación objetivo acordada (por ejemplo, 100 puntos) o después de un número predeterminado de rondas.

### Términos clave
- **Corrida:** Secuencia continua de cartas del mismo palo que se extiende hacia arriba o abajo a partir del siete.
- **Knock (pasar):** Acción de declarar que no se tiene jugada legal y ceder el turno.
- **Descarte:** Colocar una carta en la corrida para eliminarla de la mano.
- **Penalización:** Puntos que se asignan a los jugadores que no lograron vaciar su mano.

### Ejemplo legal
Supongamos una partida de 4 jugadores (A, B, C, D). La distribución inicial es la siguiente (solo se muestran algunas cartas relevantes):
- **A:** 7♥, 9♣, K♦
- **B:** 6♥, 8♣, Q♠
- **C:** 7♣, 5♥, J♦
- **D:** 7♠, 4♦, 10♣

1. **A** posee 7♥ y lo coloca, iniciando la corrida de corazones.
2. **B** tiene 6♥, la coloca debajo del 7♥, extendiendo la corrida a 6‑7.
3. **C** no tiene 5♥ ni 8♥, por lo que declara "pasa".
4. **D** tampoco posee 5♥ ni 8♥; pasa.
5. Vuelve a **A**; ahora puede colocar 8♥ (no la tiene) o 5♥ (tampoco). No tiene jugada y pasa.
6. **B** ahora tiene 8♣, que corresponde a la corrida de tréboles que aún no ha iniciado. No puede jugarla porque la corrida debe iniciarse con un siete. Por lo tanto, pasa.
7. **C** sí tiene 7♣, inicia la corrida de tréboles.
8. **D** tiene 8♣, la coloca sobre 7♣, extendiendo esa corrida.
9. **A** posee 9♣, la coloca sobre 8♣, continuando la corrida de tréboles.
10. **B** ahora tiene 8♥ en su mano, que sigue a 7♥ y 6♥; la coloca, extendiendo la corrida de corazones a 6‑7‑8.
11. **C** tiene Q♠, pero no hay corrida de picas iniciada; pasa.
12. **D** tiene 4♦, que no se relaciona con ninguna corrida; pasa.
13. **A** tiene K♦; sin una corrida de diamantes iniciada, pasa.
14. **B** tiene Q♠; sigue sin corrida de picas; pasa.
15. **C** posee 5♥, que continúa la corrida de corazones (6‑7‑8), colocándola bajo el 6♥.
16. **D** ahora tiene 10♣; la corrida de tréboles está en 6‑7‑8‑9, por lo que 10♣ es legal y la coloca.
17. **A** ya no tiene cartas útiles y pasa.
18. **B** solo le queda K♦, que no encaja; pasa.
19. **C** tiene J♦, sin corrida de diamantes; pasa.
20. **D** tiene 4♦, que puede colocarse bajo el 5♦ (que aún no existe); pasa.

En este punto, la partida continúa hasta que alguno de los jugadores logre colocar su última carta. Si, por ejemplo, **A** jugara su K♦ después de que se haya formado la corrida de diamantes 2‑3‑4‑5‑6‑7‑8‑9‑10‑J‑Q, quedaría sin cartas y ganaría la ronda.

### Fuentes
- [WikiHow – How to Play Sevens](https://www.wikihow.com/Play-Sevens-%28Card-Game%29)
- [Cool Old Games – Sevens Rules](https://www.coololdgames.com/card-games/shedding/sevens)
- [GroupGames101 – Sevens](https://groupgames101.com/how-to-play-sevens)

## Práctica

#### Tarea práctica
1. Reúne una baraja completa y forma un grupo de tres a cinco personas.
2. Distribuye todas las cartas según la regla de reparto descrita.
3. Anota en una hoja la mano que recibas y los sietes que están en la mesa al iniciar.
4. Juega una ronda completa, registrando cada jugada en orden de turno.
5. Al terminar, cuenta cuántas cartas quedó cada jugador y calcula la penalización de la variante de puntos.
6. Reflexiona sobre las decisiones que tomaste al pasar o al extender corridas. Identifica al menos dos situaciones en las que una jugada alternativa habría cambiado el flujo de la partida.

Esta actividad permite experimentar el ritmo del juego sin necesidad de un oponente permanente; los demás jugadores pueden alternar su papel de observador y comentar sobre la gestión de la mano. La anotación escrita facilita la revisión posterior y la consolidación de la regla de continuidad de corridas.

#### Consejos iniciales
- Prioriza jugar cartas extremas (A, K) tan pronto como la corrida lo permita, pues reducen la dificultad de colocarlas más adelante.
- Observa qué sietes están en manos de los demás; si varios sietes aparecen rápidamente, la partida tenderá a abrir más corridas y aumentará la velocidad de descarte.
- Evita pasar si posees una carta que pueda iniciar una nueva corrida; iniciar una corrida adicional brinda más opciones de juego para ti y para los demás, reduciendo la frecuencia de pases.

#### Errores comunes
- Intentar colocar una carta que no sea la inmediatamente superior o inferior del mismo palo, lo que invalida la jugada.
- Olvidar que las corridas pueden extenderse en ambas direcciones; algunos jugadores solo consideran la expansión ascendente.
- No registrar los pases; en partidas con muchos jugadores, perder la cuenta de los turnos puede generar confusión sobre quién tiene el turno.

## Comprobaciones

1. ¿Cuál es la carta legal que puede jugarse después de haber colocado 9♦ en la mesa?
Respuesta: 8♦ o 10♦.
2. En una partida de seis jugadores, ¿cuántas cartas recibe cada jugador al iniciar si la baraja completa se reparte sin retirar cartas?
Respuesta: Cada jugador recibe 8 cartas y quedan 4 cartas sin repartir; esas cartas se colocan boca abajo y no se usan en la ronda inicial.

## Cierre

La práctica de Sevens consolida la capacidad de gestionar varias corridas simultáneas y de reconocer rápidamente las jugadas legales. En el próximo paso se abordará un juego de origen italiano que combina captura y descarte, ampliando la comprensión de las mecánicas de puntuación en rondas sucesivas.
