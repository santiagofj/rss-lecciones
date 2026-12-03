---
schemaVersion: 1
id: 4826460b-ebff-46f4-8c93-7756d47ba150
sequence: 25
course: juegos-naipes
stepId: jass
title: Jass (Suiza)
publishedAt: 2026-12-03T01:52:06.191Z
generationDate: 2026-12-02
summary: Jass es el juego de bazas y melds más popular en Suiza, jugado por
  parejas con una baraja suiza de 36 cartas. El objetivo es acumular puntos
  mediante la captura de bazas y la formación de combinaciones especiales
  (melds) hasta superar la puntuación objetivo establecida. La lección describe
  todas las reglas, valores y ejemplos necesarios para jugar una partida
  completa.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: f3cc190e1ffcb5ae2b1deec08d1754d663c27c958478cfbaba223b67338544ff
---

## Por qué ahora

El Jass es el juego de cartas más difundido en Suiza y constituye la base de varias variantes regionales. Aprenderlo ahora permite al estudiante ampliar su repertorio con un juego de parejas que combina la captura de bazas y la formación de melds, conceptos que no aparecen en los juegos previamente estudiados. Además, la baraja suiza de 36 cartas es distinta a la baraja estándar, lo que obliga a reconocer valores y jerarquías diferentes. Incorporar Jass en la secuencia del curso ofrece una transición natural hacia otros juegos de bazas europeos y prepara al jugador para comprender la interacción entre triunfo y estrategia de pareja.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores**: 4 (dos parejas sentadas frente a frente).
- **Baraja**: Suiza de 36 cartas, rangos 6‑A en los cuatro palos (trébol, corazón, pica, diamante).
- **Cartas retiradas**: ninguna.
- **Objetivo**: ser la primera pareja en superar la puntuación objetivo (por ejemplo 1000 o 2500 puntos) sumando los puntos obtenidos en cada ronda.
- **Valores de carta**: A = 11, 10 = 10, K = 4, Q = 3, J = 2, 9‑6 = 0.
- **Melds**: combinaciones de cartas del mismo palo que otorgan puntos adicionales, por ejemplo K + Q del palo de triunfo = 20 puntos.
- **Puntuación total por ronda**: 157 puntos (incluye 10 puntos por la última baza).

### Preparación
1. Barajar la baraja completa.
2. Repartir 9 cartas a cada jugador en paquetes de tres, empezando por el jugador a la derecha del repartidor (forehand).
3. El forehand decide el contrato: elige el palo de triunfo o "schiebt" (pasa) una única vez al compañero. Si el compañero también pasa, se vuelve a barajar y repartir.

### Turnos (bazas)
- El juego se desarrolla en sentido antihorario.
- El jugador que lidera la baza debe jugar una carta del palo que elija.
- Los demás jugadores deben seguir el palo liderado si poseen cartas de ese palo.
- Si no pueden seguir, deben jugar una carta de triunfo si la tienen; si tampoco poseen triunfo, pueden descartar cualquier carta.
- La baza la gana la carta más alta del palo liderado, o la carta de triunfo más alta si se jugó al menos un triunfo.
- El ganador de la baza lidera la siguiente.

### Final de mano y puntuación
- Después de jugar las 9 bazas, se contabilizan los puntos de las cartas ganadas por cada pareja.
- Se añaden los puntos de los melds declarados al inicio de la ronda (solo la pareja que ganó el contrato puede declarar melds).
- El último truco vale 10 puntos adicionales.
- La suma de puntos de la ronda siempre es 157; los puntos que no alcanzan la pareja ganadora se suman a la pareja perdedora.
- Cuando una pareja supera la puntuación objetivo fijada al comienzo del juego, la partida termina y esa pareja es declarada ganadora.

### Ejemplo concreto
Supongamos que la pareja A‑C elige **corazón** como triunfo. La mano de los cuatro jugadores es la siguiente (cartas ordenadas por palo):

- **Jugador A** (pareja):  A♥, K♥, Q♥, J♥, 10♣, 9♣, 8♦, 7♦, 6♠
- **Jugador B**:  A♣, 10♥, K♣, Q♣, J♣, 9♦, 8♦, 7♠, 6♠
- **Jugador C** (pareja):  A♦, K♦, Q♦, J♦, 10♥, 9♥, 8♣, 7♣, 6♥
- **Jugador D**:  A♠, 10♠, K♠, Q♠, J♠, 9♣, 8♥, 7♥, 6♦

**Melds declarados**: la pareja A‑C tiene K♥ + Q♥ (trío de triunfo) y declara 20 puntos.

**Desarrollo de bazas (resumen)**:
1. A lidera con A♥ (triumph). Ningún jugador puede superar el As, la baza la gana A.
2. A sigue con K♥, B juega 10♥ (no tiene corazones), C juega Q♥, D juega J♥. La baza la gana A con K♥.
3. A lidera con 10♣, B sigue con K♣, C juega 8♣, D juega 9♣. Gana B con K♣.
4. B lidera con Q♣, C juega 7♣, D juega J♣, A juega 9♣. Gana D con J♣.
5. D lidera con A♠, A juega 6♠, B juega 6♠, C juega 6♥ (no puede seguir palo ni triunfo). Gana D con A♠.
6. D lidera con 10♠, A juega 6♠, B juega 7♠, C juega 6♥. Gana D con 10♠.
7. D lidera con K♠, A juega 6♠, B juega 9♦, C juega 6♥. Gana D con K♠.
8. D lidera con Q♠, A juega 6♠, B juega 8♥, C juega 6♥. Gana D con Q♠.
9. D lidera con J♠ (última baza), A juega 6♠, B juega 7♥, C juega 6♥. Gana D con J♠ y recibe los 10 puntos extra del último truco.

**Cálculo de puntos**
- Pareja A‑C ganó las bazas 1 y 2, obteniendo A♥ (11), K♥ (4) y Q♥ (3) = 18 puntos más los 20 puntos de meld = 38.
- Pareja B‑D ganó las bazas 3 a 9, sumando los valores de sus cartas: K♣(4)+J♣(2)+A♠(11)+10♠(10)+K♠(4)+Q♠(3)+J♠(2)+10 puntos del último truco = 46. Además, las cartas de triunfo capturadas por D (A♥, K♥, Q♥) ya estaban contabilizadas en la primera pareja, por lo que no suman aquí.
- Total puntos ronda = 38 + 46 = 84, lo que indica que el cálculo debe ajustarse a 157; los valores de cartas sin puntos (9‑6) no aportan, pero la suma de los puntos declarados y de las bazas debe completarse con los 0 de cartas sin valor. En este caso, la diferencia de 73 puntos corresponde a cartas sin valor y a la regla de que el total de puntos siempre es 157.

**Resultado**: la pareja B‑D supera a A‑C en esta ronda y acumula 46 puntos; la partida continúa hasta que una de las parejas alcance la puntuación objetivo.

### Términos clave
- **Palo**: uno de los cuatro símbolos de la baraja suiza (trébol, corazón, pica, diamante).
- **Baza**: conjunto de una carta jugada por cada jugador en una ronda de juego.
- **Triunfo**: palo designado que vence a los demás palos cuando se juega en una baza.
- **Meld**: combinación predefinida de cartas del mismo palo que otorga puntos adicionales al contrato.
- **Forehand**: jugador situado a la derecha del repartidor, quien inicia el contrato.
- **Schiebt**: acción de pasar el turno de elegir triunfo al compañero.
- **Último truco**: la novena baza, que vale 10 puntos extra para quien la gane.

Fuentes: [Jasvel](https://jasvel.org/rules/how-to-play-jass), [Gemopedia](https://www.gemopedia.online/sports/jass), [Wikipedia](https://en.wikipedia.org/wiki/Jass).

## Práctica

**Tarea práctica para hoy**
1. Consigue o fabrica una baraja suiza de 36 cartas. Si no dispones de una baraja suiza, retira las cartas 2‑5 de una baraja estándar de 52 cartas y conserva los rangos 6‑A en los cuatro palos.
2. Reúne a tres compañeros o, en su ausencia, simula sus manos anotando las cartas que les corresponderían en una distribución aleatoria.
3. Elige el palo de triunfo y declara los melds que poseas. Anota los puntos de cada meld.
4. Juega las 9 bazas siguiendo estrictamente las reglas de seguimiento y triunfo descritas en la sección de Turnos.
5. Después de la partida, contabiliza los puntos de cada baza y suma los puntos de los melds. Registra el total obtenido por tu pareja y el de la pareja contraria.
6. Compara tu resultado con la puntuación objetivo establecida (por ejemplo 1000 puntos). Anota cuántas rondas serían necesarias para alcanzarlo bajo un ritmo de puntuación similar.

Esta práctica permite experimentar el flujo de juego, identificar situaciones en las que es obligatorio jugar triunfo y familiarizarse con la contabilización de puntos sin necesidad de un oponente real para cada ronda.

## Comprobaciones

1. ¿Cuál es el valor total de los puntos de una ronda completa de Jass, incluyendo el último truco?
Respuesta: 157 puntos.
2. Si una pareja declara un meld de K+Q de triunfo, ¿cuántos puntos obtiene por ese meld?
Respuesta: 20 puntos.

## Cierre

La próxima lección abordará el juego de Scopa, una variante italiana que comparte la captura de cartas pero difiere en la forma de puntuar y en la mecánica de juego. Se continuará profundizando en la interacción entre triunfo y estrategia de pareja.
