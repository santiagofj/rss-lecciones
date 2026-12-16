---
schemaVersion: 1
id: 6999b76d-4f6f-4ee2-aadf-ac8050ad221b
sequence: 39
course: juegos-naipes
stepId: schnapsen
title: Schnapsen
publishedAt: 2026-12-16T14:04:04.750Z
generationDate: 2026-12-16
summary: Schnapsen es un juego de bazas para dos jugadores que utiliza una
  baraja de 20 cartas (A,10,K,Q,J de cada palo). Cada partida se decide al
  alcanzar al menos 66 puntos de valor de cartas en una sola mano o al ganar la
  última baza cuando el talón está cerrado. El sistema de puntuación incluye
  bonificaciones por matrimonios y una escala de puntos de partida que determina
  el ganador del encuentro.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: ac1694540d192855d3d3dc6a38b39f1010c637cd5a74e7723190b58ffa9a7d19
---

## Por qué ahora

El conocimiento de Schnapsen amplía el repertorio de juegos de bazas europeos y permite comparar mecánicas de cierre de talón y matrimonios con otras variantes conocidas por el alumno. Dominar este juego en la primera fase del curso facilita la transición a sistemas de puntuación más complejos y prepara al jugador para partidas de duración media sin requerir grandes grupos ni apuestas. Además, Schnapsen mantiene la familiaridad de valores de cartas (A,10,K,Q,J) que el alumno ya maneja, reduciendo la carga cognitiva inicial.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 2
- **Baraja:** 20 cartas (A,10,K,Q,J de cada uno de los cuatro palos). Se retiran los valores 2‑9.
- **Cartas retiradas:** ninguna, la baraja se reduce a 20 antes de la partida.
- **Objetivo:** ser el primero en acumular al menos 66 puntos de valor de cartas en la mano o ganar la última baza después de cerrar el talón.
- **Valores de cartas:** A = 11, 10 = 10, K = 4, Q = 3, J = 2.
- **Jerarquía:** A > 10 > K > Q > J dentro de cada palo.
- **Dirección de juego:** en sentido horario.
- **Quién comienza:** el jugador a la derecha del repartidor (en partidas informales, el que reparte también juega la primera mano).
- **Obligaciones:** seguir el palo si es posible; si no, se debe jugar triunfo; si no se posee triunfo, se puede jugar cualquier carta.
- **Reposición:** mientras el talón está abierto, el ganador de la baza toma la primera carta del montón y el perdedor la segunda.
- **Excepciones:** al cerrar el talón se elimina la reposición y se aplican reglas estrictas de seguimiento de palo y triunfo.
- **Desempates:** si ambos jugadores alcanzan 66 puntos simultáneamente al cerrar el talón, el que haya ganado la última baza se declara ganador.

### Preparación
1. Barajar la baraja de 20 cartas.
2. Repartir cinco cartas a cada jugador (primero tres, luego dos).
3. Voltear la siguiente carta boca arriba; esa carta define el **triunfo** y se coloca debajo del montón restante, que forma el talón cruzado.
4. El resto del mazo queda como talón, disponible para extracción después de cada baza mientras esté abierto.

### Turnos
- **Líder de la baza:** el jugador que ganó la baza anterior lidera la siguiente. En la primera baza, el que no reparte lidera.
- **Jugada del líder:** puede jugar cualquier carta.
- **Respuesta del oponente:** debe seguir el palo si tiene alguna carta del mismo. Si no, debe jugar un triunfo si posee. Si tampoco tiene triunfo, puede jugar cualquier carta.
- **Matrimonio:** antes de liderar una nueva baza, el jugador puede declarar un **matrimonio** (K + Q del mismo palo). El matrimonio vale 20 puntos, o 40 si el palo es el de triunfo. La declaración se hace colocando ambas cartas simultáneamente y anotando la bonificación; después se continúa la baza con la carta que el jugador elija como líder.
- **Cierre del talón:** en cualquier momento antes de liderar, un jugador puede cerrar el talón diciendo «cierre». A partir de ese momento ya no se extraen cartas del talón y las reglas de seguimiento son obligatorias.

### Final de mano
La mano termina cuando:
1. Un jugador alcanza 66 o más puntos y declara la victoria; o
2. El talón se agota y se juegan todas las bazas restantes; la última baza decide el ganador si ninguno ha llegado a 66 puntos.

### Puntuación y victoria
- Se suman los valores de las cartas capturadas en bazas ganadas y los puntos de matrimonios declarados.
- Si un jugador alcanza 66 pts o más, se verifica el total del oponente:
  * 33 pts o más → el ganador recibe **1** punto de partida.
  * 1‑32 pts → el ganador recibe **2** puntos de partida.
  * 0 pts → el ganador recibe **3** puntos de partida.
- El encuentro se disputa como **Bummerl**: cada jugador comienza con 7 puntos de partida; al recibir los puntos descritos se restan del total del perdedor. El primero que llegue a **0** gana el partido.

### Ejemplo legal
Supongamos que el jugador A reparte. Después de la distribución, el talón muestra el **10 de tréboles** como triunfo. Las manos son:
- Jugador A: A♠, 10♥, K♣, Q♣, J♦
- Jugador B: A♥, 10♣, K♥, Q♥, J♠

1. **Baza 1** – Jugador B lidera con **K♥** (no es triunfo). Jugador A no tiene corazones, pero posee el triunfo **10♥**; debe jugarlo. Gana la baza A y anota 10 pts (valor 10) + 4 pts (K) = 14 pts.
2. **Reposición:** A toma la primera carta del talón (supongamos **Q♠**) y B toma la segunda (**J♥**).
3. **Baza 2** – A lidera con **A♠**. B no tiene picas, juega su **J♠** (no es triunfo). A gana la baza y suma 11 pts.
4. **Baza 3** – A declara un matrimonio de **K♣ + Q♣** (palo de trébol, no triunfo) antes de jugar. Obtiene 20 pts de bonificación y coloca la K♣ como carta líder. B responde con **10♣** (no tiene tréboles, juega su único trébol). A gana la baza, suma 10 pts por la carta y 20 pts por el matrimonio, total acumulado 55 pts.
5. **Cierre del talón:** A decide cerrar el talón antes de la siguiente baza, anunciando «cierre». No se extraen más cartas.
6. **Baza 4** – A lidera con **J♦**. B debe seguir el diamante, pero no tiene; debe jugar triunfo si posee, pero su única carta restante es **A♥**, que no es triunfo. Puede jugar cualquier carta, elige **A♥**. A gana la baza (J = 2 pts) y suma 2 pts, total 57 pts.
7. **Baza 5** – A lidera con **Q♠**. B solo tiene **J♥** (no es triunfo). A gana la baza, suma 3 pts, total 60 pts.
8. **Baza 6** – A lidera con **10♥** (triunfo). B no tiene cartas; juega **J♥**. A gana, suma 10 pts, total 70 pts.
9. **Declaración de victoria:** A ha superado 66 pts y verifica que B tiene 0 pts restantes. Según la tabla, A recibe 3 puntos de partida.

### Términos clave
- **Palo:** el conjunto de cartas de un mismo símbolo (picas, corazones, tréboles, diamantes).
- **Baza:** conjunto de cartas jugadas por cada jugador en una ronda; la carta más alta según las reglas gana la baza.
- **Triunfo:** palo designado al inicio que supera a los demás en la determinación del ganador de la baza.
- **Matrimonio:** combinación de K + Q del mismo palo que otorga puntos adicionales al declararse.
- **Cierre:** acción que bloquea el talón y obliga al seguimiento estricto de palo y triunfo.

### Fuentes
- [Reglas de Schnapsen (PDF)](https://cardrulesplus.com/printables/schnapsen.pdf)
- [Pick Me Up – Schnapsen explained](https://pickmeupgame.com/blogs/pick-me-up-blog/schnapsen-rules-explained-how-to-master-austria-s-classic-card-game)
- [Squarescores – Schnapsen](https://squarescores.com/explore/schnapsen)

### Diferencias regionales principales
En Austria y Alemania el juego se conoce como Schnapsen y se juega con la escala de 66 pts descrita. En otras regiones de Europa central, variantes como **66** o **Sixty‑Six** emplean una baraja de 24 cartas (añadiendo 9 y 8) y permiten que el jugador que cierra el talón declare “Schneider” o “Schwarz” para obtener bonificaciones adicionales. Estas diferencias no alteran la mecánica básica explicada aquí.

## Práctica

#### Tarea práctica
1. Reúne una baraja de 20 cartas eliminando los valores 2‑9 de cada palo. Coloca la carta superior del mazo como triunfo y forma el talón cruzado.
2. Distribuye cinco cartas a cada jugador siguiendo el orden 3‑2. Anota las cartas en papel para poder revisarlas después.
3. Juega una partida completa siguiendo las reglas descritas, prestando especial atención a:
   - Declarar matrimonios cuando sea posible.
   - Cerrar el talón en el momento que consideres ventajoso y observar cómo cambian las opciones de respuesta.
   - Registrar los valores de cada baza y los puntos de los matrimonios.
4. Al terminar, suma los valores de tus bazas y los puntos de matrimonio. Verifica si alcanzaste 66 pts o, en su defecto, cuenta los puntos del oponente para determinar los puntos de partida que corresponde a cada jugador.
5. Reflexiona sobre la influencia del cierre del talón en la toma de decisiones y escribe brevemente (3‑5 líneas) qué estrategia parece más efectiva en la fase inicial del juego.

Esta práctica permite experimentar con la mecánica de reposición y cierre sin necesidad de un adversario experimentado; puedes simular la respuesta del oponente con una segunda baraja o anotando decisiones hipotéticas.

## Comprobaciones

1. ¿Cuántos puntos vale un matrimonio de K + Q en el palo de triunfo?
Respuesta: 40 puntos.
2. Si un jugador cierra el talón y su mano contiene solo cartas de bajo valor, ¿qué regla de seguimiento debe aplicar en la siguiente baza?
Respuesta: Debe seguir el palo si tiene; si no, debe jugar un triunfo; si tampoco tiene triunfo, puede jugar cualquier carta.

## Cierre

En la siguiente lección se abordará el juego de **Piquet**, otro clásico de dos jugadores que introduce la fase de meld y una puntuación basada en combinaciones de cartas. La transición permitirá comparar la gestión de la mano en Schnapsen con la valoración de combinaciones en Piquet.
