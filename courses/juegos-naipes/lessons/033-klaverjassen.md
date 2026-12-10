---
schemaVersion: 1
id: ee931455-0bad-4c44-ab89-ffba8f838bd7
sequence: 33
course: juegos-naipes
stepId: klaverjassen
title: Klaverjassen
publishedAt: 2026-12-10T17:54:00.624Z
generationDate: 2026-12-10
summary: Klaverjassen es un juego de bazas por parejas que se juega con una
  baraja de 32 cartas. El objetivo es anotar más puntos que la pareja contraria
  ganando bazas y cumpliendo contratos, alcanzando la puntuación objetivo del
  juego (por ejemplo, 501 puntos).
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: ecd663494dac4d6aed5dc3da687ab2a4097906fb35c4240807d0397730571a61
---

## Por qué ahora

El conocimiento de Klaverjassen amplía la experiencia de juego de bazas más allá de los clásicos como Truco o Escoba. Al incorporarlo ahora, el alumno accede a una mecánica de parejas con valores de cartas y melds que favorecen la coordinación y el cálculo de puntos, habilidades útiles para otros juegos europeos. Además, la baraja reducida y la estructura de contrato facilitan la introducción sin requerir material adicional, lo que permite iniciar la práctica de inmediato.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 4, en dos parejas fijas.
- **Baraja:** 32 cartas (7, 8, 9, 10, J, Q, K, A de cada palo). No se retiran cartas.
- **Objetivo:** Anotar más de la mitad de los puntos de la mano (81 de 162) cuando se declara triunfo, y alcanzar la puntuación total establecida (usualmente 501).
- **Valores de las cartas:**
  - J de triunfo: 20 puntos
  - 9 de triunfo: 14 puntos
  - A: 11 puntos
  - 10: 10 puntos
  - K: 4 puntos
  - Q: 3 puntos
  - J sin triunfo: 2 puntos
  - 7, 8, 9 de palo no triunfo: 0 puntos
- **Jerarquía:** Dentro del triunfo, el orden es J > 9 > A > 10 > K > Q > 8 > 7. En los demás palos, el orden es A > 10 > K > Q > J > 9 > 8 > 7.
- **Dirección del juego:** Sentido horario.
- **Quién comienza:** El jugador a la izquierda del repartidor (el "Voorhand").
- **Obligaciones:** Seguir el palo liderado si se tiene; si no, se puede jugar cualquier carta, incluido el triunfo.
- **Reposición:** No hay reposición durante la mano.
- **Excepciones:** Ninguna; la regla de seguir palo es obligatoria.
- **Desempates:** En caso de empate en puntos al final de la partida, la pareja que ganó la última baza se declara ganadora.

### Preparación
1. Se elige aleatoriamente al repartidor y la posición rota en sentido horario después de cada mano.
2. El repartidor entrega ocho cartas a cada jugador en tres paquetes (3 + 2 + 3).
3. El jugador a la izquierda del repartidor (Voorhand) declara el palo de triunfo; no se permite pasar.
4. La pareja que declara triunfo se convierte en el equipo declarador.

### Turnos (Juego de bazas)
- El Voorhand lidera la primera baza con cualquier carta.
- Cada jugador, siguiendo el sentido horario, debe jugar una carta del mismo palo si posee; si no, puede jugar cualquier carta, incluyendo triunfos.
- La baza la gana la carta más alta del palo liderado, salvo que se haya jugado un triunfo; entonces la baza la gana el triunfo más alto.
- El ganador de la baza recoge las cartas y lidera la siguiente baza.

### Final de mano y puntuación
- Tras ocho bazas, se contabilizan los puntos de las cartas capturadas por cada pareja.
- Cada carta aporta su valor según la tabla anterior; la última baza otorga un bono adicional de 10 puntos a quien la haya ganado.
- Además, se añaden los puntos de los melds ("Roem"): secuencias de tres o más cartas del mismo palo (por ejemplo, A‑10‑K) y cuartetos de mismo rango. Cada tipo de meld tiene una bonificación establecida (por ejemplo, una secuencia de tres vale 20 puntos, un cuarteto vale 100). Estos puntos se suman al total de la mano.
- Si la pareja declaradora supera los 81 puntos, cumple el contrato y anota los puntos obtenidos. Si no los supera, la pareja defensora anota todos los puntos de la mano (incluidos los melds).
- El juego continúa con nuevas manos hasta que una pareja alcanza la puntuación objetivo (501 o 1000, según lo acordado).

### Ejemplo concreto
Supongamos una partida con los siguientes datos:
- **Truco:** Corazones.
- **Mano del declarador:** A♣, 10♥, K♠, Q♦, J♥ (trump), 9♥ (trump), 8♣, 7♦.
- **Mano del compañero declarador:** A♥ (trump), 10♣, K♥ (trump), Q♠, J♣, 9♣, 8♥ (trump), 7♠.
- **Manos de los defensores:** Distribuidas de forma aleatoria.

1. **Primera baza:** El Voorhand (defensor) lidera con 10♣. El declarador responde con 10♥ (trump) porque no tiene ♣. El compañero declarador no tiene ♣ y juega K♥ (trump). El otro defensor sigue con Q♣. La baza la gana el 10♥, el triunfo más bajo pero el único, y el declarador recoge 10♣, 10♥, K♥ y Q♣ (puntos: 10 + 20 + 14 + 0 = 44).
2. **Segunda baza:** El ganador lidera con A♣. Ningún jugador tiene ♣, así que el segundo defensor juega J♣ (no trump). El declarador no tiene ♣ y juega 9♥ (trump). El compañero declarador juega 8♥ (trump). La baza la gana el 9♥ (trump más alto) y el declarador suma 11 + 2 + 14 + 0 = 27 puntos.
3. **Continúan las bazas** siguiendo la misma lógica. Al final de las ocho bazas, supongamos que la pareja declaradora ha capturado cartas por un valor total de 110 puntos, ha ganado la última baza (+10) y ha declarado un meld de secuencia A‑10‑K de tréboles (+20). Su puntaje de la mano es 140.
4. **Evaluación del contrato:** Como 140 > 81, la pareja declaradora cumple su contrato y anota 140 puntos. La pareja defensora anota 0 en esa mano.
5. **Acumulación:** En la siguiente mano se repite el proceso; el total acumulado se lleva a la partida hasta que uno de los equipos supera los 501 puntos.

Este ejemplo muestra cómo se combinan las bazas, los valores de las cartas y los melds para determinar el resultado de una mano y el progreso hacia la victoria.

### Términos clave
- **Palo:** Conjunto de cartas de mismo símbolo (corazones, tréboles, picas, diamantes).
- **Baza:** Conjunto de una carta jugada por cada jugador en un turno.
- **Triunfo:** Palo designado al inicio que supera a los demás en la determinación de la baza.
- **Meld (Roem):** Combinación predeclarada de cartas que otorga puntos adicionales al final de la mano.
- **Contrato:** Obligación del equipo declarador de superar la mitad de los puntos disponibles (81 de 162).

## Práctica

#### Tarea práctica individual
1. **Preparación del mazo**
   - Utilice una baraja de 32 cartas (elimine los 2‑6 de cada palo si parte de una baraja completa).
   - Baraje y reparta ocho cartas a cuatro posiciones ficticias (U, V, W, X) en el orden 3‑2‑3.
2. **Determinación del triunfo**
   - Asuma que la posición V (el "Voorhand") declara corazones como triunfo.
3. **Simulación de bazas**
   - Anote en una hoja los valores de cada carta de su mano y de la pareja imaginaria (U y W). No necesita compañeros reales; simplemente registre qué cartas jugaría según la regla de seguir palo.
   - Realice al menos cuatro bazas simuladas, describiendo paso a paso la carta liderada, la respuesta obligatoria y la carta ganadora.
   - Calcule los puntos obtenidos en esas bazas, incluya el bono de la última baza y anote cualquier posible meld que su mano permita (por ejemplo, una secuencia de tres corazones).
4. **Evaluación**
   - Sume los puntos y compare con el umbral de 81.
   - Determine si, bajo esas condiciones, la pareja declaradora cumpliría el contrato.
5. **Reflexión**
   - Escriba brevemente (3‑4 líneas) qué dificultades encontró al decidir qué carta jugar cuando no podía seguir el palo. Identifique si la regla de prioridad de triunfo le resultó intuitiva o si necesitó revisar la jerarquía.

Esta práctica permite interiorizar la mecánica de seguir palo, la valoración de triunfos y la contabilización de puntos sin necesidad de un oponente presente. Repetir la simulación con distintas combinaciones de cartas fortalecerá la capacidad de evaluar rápidamente la mejor jugada en situaciones reales.

#### Consejos iniciales
- Memorice la jerarquía de los triunfos (J > 9 > A > 10 > K > Q > 8 > 7) antes de la partida.
- Observe la composición de la mano para identificar posibles melds antes de iniciar la jugada.
- Priorice la captura de bazas que contengan cartas de alto valor (J, 9 de triunfo, A, 10).
- Cuando no pueda seguir el palo, evalúe si jugar un triunfo puede ganar la baza o si es mejor conservar triunfos para bazas posteriores.

#### Errores comunes a evitar
- Confundir la valoración de puntos de la carta con su posición en la jerarquía; por ejemplo, el 9 de triunfo vale 14 puntos pero está por debajo del J de triunfo.
- Olvidar añadir el bono de la última baza (10 puntos).
- No declarar los melds antes de que termine la mano; los puntos de Roem solo cuentan si se anuncian al cerrar la partida.

Al completar esta tarea, el alumno habrá practicado la secuencia completa de una mano de Klaverjassen y estará preparado para jugar con compañeros reales.

## Comprobaciones

1. ¿Qué carta gana una baza si el palo liderado es trébol y se juegan A♣, 10♣, J♠ (trump) y 9♣ (trump) con corazones como triunfo?
Respuesta: 9♣, porque el triunfo (corazones) no se jugó y la carta más alta del palo liderado (trébol) es el A♣; sin embargo, como se jugó un 9 de triunfo, que pertenece a un palo diferente, no cuenta como triunfo en esta baza. Por lo tanto, la baza la gana el A♣.
2. En una mano donde el equipo declarador captura cartas por 70 puntos, gana la última baza y declara un meld de 30 puntos, ¿cumple el contrato?
Respuesta: Sí, porque el total es 70 + 10 + 30 = 110 puntos, que supera los 81 requeridos para cumplir el contrato.

## Cierre

Con la comprensión de la mecánica de bazas, valores y melds, el alumno está listo para aplicar Klaverjassen en partidas reales. En la siguiente lección se abordará otro juego de bazas por parejas que comparte elementos de estrategia y cálculo de puntos, ampliando el repertorio de juegos de cartas tradicionales.
