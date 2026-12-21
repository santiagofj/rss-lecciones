---
schemaVersion: 1
id: af263abe-5165-4628-a860-776491bec1e2
sequence: 44
course: juegos-naipes
stepId: pinochle
title: Pinochle
publishedAt: 2026-12-21T10:15:21.772Z
generationDate: 2026-12-21
summary: Aprende las reglas completas de Pinochle, el juego de parejas de bazas
  y combinaciones, para alcanzar 500 puntos mediante meld y captura de bazas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 6c2102bc13f32e0e9e68be7a04ba4675e85ffe71b1860180f5ce8baa3c69926a
---

## Por qué ahora

El repertorio de juegos de naipes es amplio y muchos jugadores experimentados conocen sólo los clásicos de su región. Incorporar Pinochle en el momento actual permite explorar una mecánica que combina subasta, meld y captura de bazas, ofreciendo una experiencia estratégica distinta a los juegos ya dominados. Además, el juego se juega con una baraja reducida de 48 cartas, lo que simplifica la manipulación física y facilita su introducción en grupos de cuatro jugadores. Aprender Pinochle ahora enriquece la capacidad de adaptación a variantes de bazas y fortalece la comprensión de conceptos como meld, contrato y puntuación por bazas, habilidades transferibles a otros juegos de la serie.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores**: 4 (dos parejas).
- **Baraja**: 48 cartas de Pinochle, compuesta por dos copias de los valores 9, 10, J, Q, K y A de cada palo.
- **Cartas retiradas**: No se retiran cartas adicionales; la baraja completa de 48 cartas se utiliza en cada mano.
- **Objetivo**: Anotar al menos 500 puntos mediante la suma de puntos obtenidos en meld y en la captura de bazas.
- **Valor de las cartas**: Para el conteo de bazas A=10, 10=10, K=4, Q=3, J=2, 9=0. La última baza vale 10 puntos adicionales.
- **Jerarquía**: Dentro del mismo palo, el orden descendente es A, 10, K, Q, J, 9. Los triunfos superan a cualquier carta del palo liderado.
- **Dirección de juego**: Sentido horario.
- **Quién comienza**: El jugador que gana la subasta (el mayor puntaje propuesto) elige el pozo y declara el palo de triunfo.
- **Obligaciones**: No hay obligación de seguir palo; el jugador puede jugar cualquier carta, pero para ganar la baza debe presentar el mayor triunfo o la carta más alta del palo liderado.
- **Reposición**: No hay reposición de cartas durante la mano; el pozo de tres cartas permanece fuera de juego después de ser tomado por el ganador de la subasta.
- **Excepciones y desempates**: En caso de empate en la baza (dos triunfos del mismo valor), gana la carta jugada primero.

### Preparación
1. Barajar las 48 cartas y repartir 15 a cada jugador, dejando un pozo de tres cartas boca abajo.
2. Iniciar la subasta: cada jugador indica el número mínimo de puntos que espera lograr en la mano. El mayor puntaje gana el pozo y declara el triunfo.
3. El ganador del pozo incorpora esas tres cartas a su mano, luego descarta tres cartas al azar (o según estrategia) para volver a tener 15.
4. Cada pareja revela sus melds (combinaciones) y suma los puntos correspondientes.

### Turnos (fase de juego)
- El jugador a la izquierda del que tomó el pozo lidera la primera baza.
- Cada jugador coloca una carta; no es obligatorio seguir palo.
- La baza la gana la carta de triunfo de mayor rango; si no hay triunfos, gana la carta más alta del palo liderado.
- El ganador de la baza lidera la siguiente.
- Se juegan 15 bazas, una por cada carta de la mano.

### Final de mano y puntuación
1. **Puntos por meld**: Se contabilizan combinaciones predefinidas, por ejemplo:
   - *Pinochle* (J♣ + Q♦) = 40 puntos.
   - *Matrimonio* (K + Q del mismo palo) = 20 puntos.
   - *Ronda* (A‑10‑K‑Q‑J del mismo palo) = 150 puntos.
2. **Puntos por bazas**: Se suman los valores de las cartas capturadas según la tabla de valores. La última baza aporta 10 puntos extra.
3. **Total de la mano**: Meld + bazas. La pareja que alcance o supere los 500 puntos totales al final de la mano gana la partida. Si ninguna pareja supera el umbral, se continúa con otra mano manteniendo el mismo proceso.

### Términos clave
- **Palo**: Cada una de las cuatro familias tradicionales (corazones, diamantes, tréboles y picas).
- **Baza**: Conjunto de una carta jugada por cada jugador en un turno.
- **Triunfo**: Palo designado que supera a los demás en la determinación del ganador de la baza.
- **Meld**: Conjunto de cartas que forman una combinación preestablecida y otorgan puntos antes de iniciar la fase de bazas.
- **Pozo**: Tres cartas que permanecen boca abajo al inicio y son tomadas por el ganador de la subasta.

### Ejemplo práctico
Supongamos que la pareja A‑B gana la subasta con 80 puntos, toma el pozo y declara *picas* como triunfo. Después de incorporar las tres cartas del pozo y descartar tres, la mano de A contiene: A♠, 10♠, K♠, Q♠, J♠, A♥, 10♥, K♥, Q♥, J♥, 9♦, 9♣, 9♥, 9♠, 10♦.
- **Meld**: A‑10‑K‑Q‑J de picas (ronda) = 150 puntos; matrimonio de corazones (K♥ + Q♥) = 20 puntos; pinochle (J♣ + Q♦) = 40 puntos. Total meld = 210 puntos.
- **Jugada de bazas**: A lidera la primera baza con A♠ (triunfo). B responde con 10♠, C con 9♠, D con K♠. A gana la baza porque A♠ es el triunfo más alto. Repite el proceso durante 15 bazas.
- **Puntuación de bazas**: Supongamos que A‑B capturan bazas cuyo valor total asciende a 180 puntos, incluida la última baza (+10). Entonces, puntos de bazas = 190.
- **Total de la mano**: 210 (meld) + 190 (bazas) = 400 puntos. La pareja C‑D anotó 100 puntos en meld y 110 en bazas, sumando 210.
- **Resultado**: Ninguna pareja supera los 500 puntos, por lo que se juega una segunda mano. En la siguiente mano, A‑B ya llevan 400 puntos acumulados; cualquier puntuación adicional les permitirá alcanzar el objetivo.

Este ejemplo muestra cómo se combinan las fases de meld y bazas, cómo se contabilizan los valores y cómo el triunfo influye en la determinación de cada baza.

## Práctica

1. Prepara una baraja de Pinochle completa (48 cartas). Si no dispones de una baraja específica, retira las cartas 2‑8 de una baraja francesa y duplica los valores 9‑A.
2. Forma cuatro grupos de 15 cartas cada uno y coloca tres cartas boca abajo como pozo.
3. Realiza una subasta rápida con los cuatro participantes (puede ser simulada) y decide quién toma el pozo y cuál será el palo de triunfo.
4. Después de incorporar el pozo, identifica y anota todas las combinaciones de meld posibles en tu mano. Utiliza la tabla de valores presentada en la explicación para calcular el total de puntos de meld.
5. Juega una ronda completa de 15 bazas sin necesidad de que los demás jugadores respondan; simplemente simula la jugada siguiendo el orden de turno y anotando qué carta ganaría cada baza según la regla de triunfo.
6. Suma los puntos de las bazas ganadas y añádelos al total de meld. Registra el resultado final de la mano.
7. Repite el proceso al menos una vez más, cambiando el ganador de la subasta, para comparar cómo varía la puntuación según el triunfo y la composición del pozo.
Esta práctica permite experimentar con la mecánica de meld y la captura de bazas sin requerir una partida completa con oponentes, y ayuda a interiorizar los cálculos de puntuación necesarios para alcanzar los 500 puntos.

## Comprobaciones

1. En una mano de Pinochle, una pareja ha anotado 150 puntos por meld y 170 puntos por bazas, incluida la última baza. ¿Cuál es su total de puntos para esa mano?
Respuesta: 320.
2. Si una pareja gana la subasta y declara corazones como triunfo, pero en la primera baza juega un 9 de tréboles y otro jugador responde con un A de corazones, ¿quién gana la baza?
Respuesta: El jugador que jugó el A de corazones, porque los triunfos superan a cualquier carta de otro palo.

## Cierre

Con esta lección el alumno dispone de todas las reglas necesarias para jugar Pinochle de forma completa y precisa. La siguiente lección introducirá otro juego de bazas que amplía la variedad de combinaciones y estrategias, manteniendo la continuidad del recorrido por juegos de distintas tradiciones.
