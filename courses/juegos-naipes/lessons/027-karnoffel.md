---
schemaVersion: 1
id: edba04ed-80b3-431b-a948-8ffdb1405b6a
sequence: 27
course: juegos-naipes
stepId: karnoffel
title: Karnöffel
publishedAt: 2026-12-04T04:08:50.389Z
generationDate: 2026-12-04
summary: Karnöffel es uno de los juegos de bazas más antiguos conocidos, con una
  baraja española de 52 cartas, equipos de dos o tres parejas y una jerarquía de
  triunfos asimétrica. El objetivo es ganar al menos tres de las cinco bazas de
  una mano para anotar la partida y, acumulando rondas, alcanzar la puntuación
  objetivo, habitualmente 101 puntos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 12f42eff41bf5f5edd65929ef741487c32f9003d46bfc23243cb804fe9e55673
---

## Por qué ahora

El juego Karnöffel, originario de Alemania del siglo XV, constituye una de las primeras formas de juego de bazas con triunfos asimétricos. Conocerlo ahora permite al alumno ampliar su repertorio más allá de los juegos de bazas tradicionales del siglo XX, entender la evolución histórica de los valores de las cartas y reconocer mecánicas que aparecen en juegos modernos como el Euchre o el Belot. Además, la regla de la carta especial 7 de triunfo y la ausencia de obligación de seguir el palo son conceptos que contrastan con los conocimientos previos del estudiante, generando un aprendizaje activo y una base para comparar variantes posteriores del curso.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores**: 4 (dos parejas) o 6 (tres parejas). Cada pareja se sienta frente a su compañero.
- **Baraja**: Naipes estándar de 52 cartas, sin jokers.
- **Cartas retiradas**: Ninguna; se usa la baraja completa.
- **Objetivo**: Ganar al menos tres de las cinco bazas de una mano; el equipo que lo consiga suma los puntos de la ronda. El juego continúa hasta que un equipo alcance la puntuación objetivo (usualmente 101).
- **Valores y jerarquías**: La jerarquía varía según el palo de triunfo. En el palo de triunfo, el orden de mayor a menor es: 7 de triunfo (carta especial), As, Rey, Dama, Caballo, 10, 9, 8, 6, 5, 4, 3, 2. En los palos no triunfos, el orden es el tradicional: As > Rey > Dama > Caballo > 10 > 9 > 8 > 7 > 6 > 5 > 4 > 3 > 2.
- **Dirección de juego**: Sentido horario.
- **Quién comienza**: El jugador que recibe la carta descubierta de menor rango determina el palo de triunfo; el jugador a su derecha (el “primer jugador”) lidera la primera baza, salvo que tenga el 7 de triunfo, que está prohibido liderar.
- **Obligaciones**: No hay obligación de seguir palo ni de superar la carta liderada. Sólo se prohíbe iniciar la primera baza con el 7 de triunfo.
- **Reposición**: No hay reposición durante la mano.
- **Excepciones**: El 7 de triunfo actúa como carta especial; gana cualquier baza en la que se juegue, incluso contra el As de triunfo.
- **Desempates**: Si ambos equipos ganan dos bazas y la quinta resulta en empate (imposible con reglas normales), la ronda se repite sin cambio de puntuación.

### Preparación
1. El repartidor entrega una carta boca arriba a cada jugador. El menor de esas cartas determina el palo de triunfo.
2. Después, el repartidor reparte cuatro cartas más a cada jugador, de modo que cada uno tenga cinco cartas en total.
3. El repartidor puede proponer aumentar el valor de la ronda en 3 puntos. Los oponentes aceptan (valor de ronda = 4 + 3 = 7) o se rinden, entregando 4 puntos al proponente.

### Turnos (desarrollo de la mano)
- El jugador a la izquierda del repartidor lidera la primera baza con cualquier carta excepto el 7 de triunfo.
- Cada jugador, siguiendo el sentido horario, coloca una carta de su mano.
- No hay obligación de seguir palo ni de superar la carta liderada.
- La baza la gana la carta más alta del palo liderado, salvo que se juegue alguna carta de triunfo; entonces gana la carta de triunfo más alta, y el 7 de triunfo supera a todas.
- El ganador de la baza lidera la siguiente.

### Final de mano
- Después de cinco bazas, se cuentan cuántas bazas ha ganado cada equipo.
- Si un equipo ha ganado tres o más bazas, anota los puntos de la ronda (4 o 7, según la propuesta aceptada). El otro equipo no anota.

### Puntuación y victoria
- La partida avanza ronda a ronda. Cada ronda anotada se suma a la cuenta total del equipo.
- Cuando un equipo alcanza o supera la puntuación objetivo (por lo general 101), se declara ganador del partido.

### Términos clave
- **Truco**: En Karnöffel el término no se usa; el concepto equivalente es "baza".
- **Baza**: Conjunto de una carta jugada por cada jugador en una ronda.
- **Triunfo**: Palo determinado al inicio; las cartas de ese palo pueden ganar sobre cualquier otra.
- **Carta especial (7 de triunfo)**: Carta que, pese a ser numéricamente baja, supera a todas las demás en la baza cuando se juega.
- **Obligación de seguir palo**: Ausente en Karnöffel; los jugadores pueden descartar cualquier carta.

### Ejemplo completo
Supongamos una partida de cuatro jugadores (A‑B‑C‑D) en parejas A‑C y B‑D.
1. **Determinación del triunfo**: Las cartas descubiertas son 9♣ (A), K♦ (B), 5♥ (C), 2♠ (D). El menor es 2♠, por lo que el triunfo es picas (♠).
2. **Reparto**: Después de la carta descubierta, el repartidor entrega cuatro cartas más a cada jugador. Las manos resultantes son:
   - A: A♠, 7♠, Q♥, 10♦, 3♣
   - B: K♠, J♥, 9♦, 8♣, 4♠
   - C: 5♠, 6♥, 10♠, 2♦, Q♣
   - D: 3♠, 8♥, K♦, 7♦, 9♣
3. **Propuesta de aumento**: El repartidor (A) propone +3 puntos. B‑D aceptan.
4. **Primera baza**: A lidera con Q♥ (no es 7♠). Jugadas: B 9♦, C 6♥, D 8♥. No hay triunfo; la carta más alta del palo liderado (♥) es Q♥, por lo que A gana la baza.
5. **Segunda baza**: A lidera con 10♦. B juega J♥ (descarta), C 2♦, D K♦. El mayor de ♦ es K♦, jugado por D, que gana la baza.
6. **Tercera baza**: D lidera con 7♦. A juega 3♣, B 4♠, C 5♠. No hay triunfo, y el mayor de ♦ (7♦) es la carta más alta del palo, por lo que D gana.
7. **Cuarta baza**: D lidera con 9♣. A 3♣, B 8♣, C Q♣. El mayor de ♣ es Q♣ (C), que gana.
8. **Quinta baza**: C lidera con 10♠ (triumfo). A 7♠ (carta especial), B K♠, D 3♠. El 7♠ supera al K♠ y al 10♠; C gana la baza.
**Resultado**: Equipo A‑C ha ganado 3 bazas (1ª, 4ª, 5ª); equipo B‑D ha ganado 2 bazas. Por tanto, A‑C anotan los 7 puntos de la ronda.

### Fuentes
- [Parlett Games – Karnöffel](https://www.parlettgames.uk/histocs/karnoeffel.html)
- [YouTube – Karnöffel Rules Overview](https://www.youtube.com/watch?v=1NsdUg7m_7U)
- [Playing in History – A Kerfuffle over Karnöffel](https://playinginhistory.wordpress.com/2017/10/23/a-kerfuffle-over-karnoffel)

## Práctica

#### Tarea práctica
1. Reúne una baraja completa de 52 cartas y forma dos equipos de dos jugadores cada uno.
2. Realiza una ronda completa siguiendo exactamente los pasos descritos: revele una carta a cada jugador, determine el triunfo, reparta el resto de las cartas y, si lo deseas, propone el aumento de 3 puntos.
3. Anota en una hoja la secuencia de bazas, indicando quién lidera, qué cartas se juegan y quién gana cada baza.
4. Al finalizar la quinta baza, cuenta las bazas ganadas por cada pareja y verifica que la puntuación obtenida coincide con la regla de "tres o más bazas = puntos de la ronda".
5. Repite la ronda al menos dos veces, variando el palo de triunfo y la propuesta de aumento, para observar cómo la carta especial 7 de triunfo influye en el desarrollo.

**Objetivo de la práctica**: familiarizarse con la ausencia de obligación de seguir palo, reconocer la potencia del 7 de triunfo y consolidar el conteo de bazas y puntuación sin asistencia externa.

## Comprobaciones

1. ¿Qué carta determina el palo de triunfo al inicio de la partida?
Respuesta: La carta descubierta de menor rango entre las cinco cartas iniciales determina el palo de triunfo.
2. En una ronda donde el equipo A gana cuatro bazas y el equipo B gana una, ¿cuántos puntos anotará el equipo A si la propuesta de aumento fue aceptada?
Respuesta: Anotará 7 puntos (4 puntos base + 3 puntos de aumento).

## Cierre

Con este repaso de Karnöffel el alumno ha interiorizado la mecánica de un juego de bazas con triunfos asimétricos y la importancia de la carta especial. El siguiente paso del recorrido presentará otro juego histórico que conserva la ausencia de obligación de seguir palo, ampliando la perspectiva sobre la evolución de los sistemas de triunfo.
