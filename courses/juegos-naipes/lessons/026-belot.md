---
schemaVersion: 1
id: a7dba5a2-35f8-4af1-a0ef-32b7cca1ff82
sequence: 26
course: juegos-naipes
stepId: belot
title: Belot (Francia)
publishedAt: 2026-12-04T04:05:32.687Z
generationDate: 2026-12-03
summary: Reglas completas para jugar Belot, juego de bazas por parejas con una
  baraja de 28 cartas. Se describen la preparación, el desarrollo de los trucos,
  la valoración de combinaciones y el cómputo de puntos hasta alcanzar 500.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 21caa9cb48f305df03cc25f509764d12f545935e0a456ca65bea70138fb24320
---

## Por qué ahora

Belot es uno de los juegos de bazas más practicados en Francia y en regiones fronterizas. Tras haber cubierto juegos de origen anglosajón y suizo, resulta oportuno introducir una modalidad que combina un orden de triunfo asimétrico y la posibilidad de anotar por combinaciones (belote‑rebelote, tierces, quarte, quint). Conocer Belot amplía el repertorio de estrategias de captura y de gestión de la mano, y permite a jugadores familiarizados con el truco o el Jass enfrentar un reto estructuralmente distinto sin requerir aprendizaje de nuevas cartas ni de mecánicas de apuesta.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 4 (dos parejas, sentadas frente a frente).
- **Baraja:** 32 cartas tradicionales, pero en Belot se retiran los 2, 3 y 4 de cada palo, quedando 28 cartas (8, 9, 10, J, Q, K, A de corazones, picas, tréboles y diamantes).
- **Cartas retiradas:** 2‑4 de cada palo.
- **Objetivo:** Alcanzar 500 puntos o más mediante la captura de bazas y la declaración de combinaciones antes que la pareja rival.
- **Valores de carta en puntos:** A = 11, 10 = 10, K = 4, Q = 3, J = 2, 9 y 8 = 0.
- **Orden de triunfo:** En el palo de triunfo, la jerarquía es J > 9 > A > 10 > K > Q > 8. En los demás palos, el orden es A > 10 > K > Q > J > 9 > 8.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador que no repartió la mano (el “no‑dealer”) lidera el primer truco.
- **Obligaciones de juego:** Seguir el palo liderado si se posee, y si no, jugar una carta de triunfo si se tiene; si no se posee triunfo, se puede descartar cualquier carta.
- **Reposición:** Tras el reparto inicial de 5 cartas a cada jugador, se voltea una carta del mazo que define el palo de triunfo. El jugador que tomó esa carta recibe dos cartas adicionales, el rival recibe tres, y luego se voltea una segunda carta que sirve solo como información (no afecta el triunfo).
- **Excepciones y desempates:** Si al final de una mano ambas parejas anotan la misma cantidad de puntos, la mano se considera nula y se vuelve a jugar. En caso de empate en una baza, la primera carta jugada gana.

### Preparación
1. Barajar la baraja de 28 cartas.
2. El repartidor entrega 5 cartas a cada jugador, una a una.
3. Se voltea la sexta carta; su palo constituye el **triumfo**.
4. El jugador que tomó la carta del triunfo recibe dos cartas más; el rival recibe tres.
5. Se voltea una séptima carta que se coloca visible pero no influye en el juego.

### Turnos (desarrollo de los trucos)
1. El **no‑dealer** inicia el primer truco lanzando cualquier carta.
2. Los jugadores deben **seguir el palo** si pueden. Si no pueden, deben **jugar un triunfo** si disponen de él; de lo contrario, pueden descartar.
3. La baza la gana la carta de mayor jerarquía del palo liderado, o la de mayor jerarquía de triunfo si se jugó alguno.
4. El ganador de la baza lidera la siguiente.
5. Se repiten los pasos hasta completar 8 bazas (cada jugador jugará 8 cartas).

### Combinaciones (melds)
- **Belote‑Rebelote:** Cuando una pareja posee el rey y la dama del mismo palo de triunfo, pueden anunciar "belote" al jugar la primera de las dos cartas y "rebelote" al jugar la segunda. Esta declaración otorga 20 puntos adicionales.
- **Tierce:** Secuencia de tres cartas consecutivas del mismo palo (ej. 8‑9‑10). Vale 20 puntos.
- **Quarte:** Secuencia de cuatro cartas del mismo palo. Vale 50 puntos.
- **Quinte:** Secuencia de cinco cartas del mismo palo. Vale 100 puntos.
- **Carre de Ases, Reyes, Damas o Jotas:** Cuatro cartas del mismo rango; valen 100 puntos (As) o 40 puntos (otros).

### Final de mano y puntuación
- Cada pareja suma los puntos de las cartas capturadas en sus bazas.
- Se añaden los puntos de las combinaciones declaradas durante la mano.
- Se otorgan 10 puntos extra al equipo que captura la última baza ("capot").
- Si una pareja captura todas las bazas, recibe 100 puntos adicionales ("capot total").
- El total de la mano se registra; la partida continúa con nuevas manos hasta que una pareja alcance o supere 500 puntos.

### Ejemplo completo
Supongamos que la carta de triunfo es **corazones**. Las manos iniciales (después de la reposición) son:
- **Pareja A (jugador 1 y 3):**  A♥, 10♥, K♣, Q♦, J♠, 9♥, 8♣, 9♦
- **Pareja B (jugador 2 y 4):**  K♥, Q♥, J♥, 10♣, A♠, 8♦, 9♠, 8♥

1. **Primer truco** – Jugador 2 lidera con K♥ (triunfo). Jugador 3 sigue con 9♥ (triunfo, pero menor), jugador 4 juega 8♥ (triunfo, menor), jugador 1 responde con A♥ (triunfo superior). **Gana la baza** la A♥ (jugador 1). Se anotan 11 + 2 + 0 + 0 = 13 puntos de cartas.
2. **Segundo truco** – Jugador 1 lidera con 10♥ (triunfo). Jugador 2 responde con Q♥ (triunfo inferior), jugador 3 juega 8♣ (no puede seguir corazón, juega triunfo? no tiene, descarta 8♣), jugador 4 juega 8♥ (triunfo). **Gana la baza** la 10♥ (jugador 1). Puntos: 10 + 3 + 0 + 0 = 13.
3. **Tercer truco** – Jugador 1 lidera con J♥ (triunfo). Jugador 2 tiene J♥? ya jugada, no, juega J♠ (no es triunfo, descarta). Jugador 3 no tiene corazones, descarta K♣. Jugador 4 juega J♥ (triunfo). **Gana la baza** la J♥ (jugador 4). Puntos: 2 + 2 + 4 + 2 = 10.
4. Continuando de forma similar, supongamos que al final de la mano la pareja A ha capturado bazas con un total de 150 puntos en cartas, ha anunciado **belote‑rebelote** (20 puntos) y ha formado una **quarte** de corazones (50 puntos). Además, ganó la última baza (+10 puntos). Su puntuación de la mano será 150 + 20 + 50 + 10 = 230 puntos.
5. La pareja B, por contraste, ha acumulado 120 puntos en cartas, sin combinaciones y sin la última baza. Su total es 120 puntos.

**Resultado de la mano:** Pareja A 230 puntos, Pareja B 120 puntos. La partida continúa; la pareja A necesita 270 puntos más para alcanzar 500.

**Fuentes**: [cs.montana.edu – Belot tutorial](https://www.cs.montana.edu/paxton/tutorial/belot.htm), [nhfournier.es – Cómo jugar al Belote](https://www.nhfournier.es/en/como-jugar/belote).

### Diferencias regionales principales
- En el norte de Francia el orden de triunfo es J > 9 > A > 10 > K > Q > 8, mientras que en el sur se prefiere A > 10 > K > Q > J > 9 > 8 para los palos no triunfos.
- Algunas variantes otorgan 20 puntos adicionales por el “capot total” (capturar todas las bazas), mientras que otras sólo conceden 100 puntos.
- En ciertas regiones se juega sin la segunda carta visible después de la reposición, considerándola parte del mazo.

## Práctica

#### Tarea práctica para hoy
1. Reúna una baraja de 28 cartas (retire los 2, 3 y 4). Distribuya las cartas siguiendo el procedimiento de preparación descrito: cinco cartas a cada jugador, voltee la sexta para definir el triunfo, entregue dos cartas al jugador que tomó la carta de triunfo y tres al rival, y voltee una carta adicional.
2. Anote en una hoja los valores de cada carta y el orden de triunfo del palo seleccionado.
3. Realice una partida completa con un compañero o, si no dispone de un segundo jugador, simule la partida anotando las decisiones que cada jugador hipotético tomaría según las obligaciones de seguir el palo y triunfar.
4. Registre al final de la mano:
   - Puntos de cartas capturadas por cada pareja.
   - Cualquier combinación declarada (belote‑rebelote, tierce, quarte, quinte, carre).
   - Si se obtuvo la última baza.
5. Compare el total obtenido con el objetivo de 500 puntos y determine cuántas manos adicionales serían necesarias para alcanzar la victoria bajo las puntuaciones obtenidas.

Este ejercicio permite interiorizar la mecánica de la reposición, la jerarquía de triunfos y la contabilización de puntos sin necesidad de varias partidas reales.

## Comprobaciones

1. En una mano donde la pareja A captura bazas por un total de 140 puntos en cartas, declara belote‑rebelote y una quarte, y gana la última baza, ¿cuál es su puntuación total para esa mano?
Respuesta: 140 (cartas) + 20 (belote‑rebelote) + 50 (quarte) + 10 (última baza) = 220 puntos.
2. Si el palo de triunfo es picas y la carta más alta del triunfo es el J, ¿qué carta vencerá a un 9 de picas jugado en la misma baza?
Respuesta: El J de picas, porque en el orden de triunfo J > 9 > A > 10 > K > Q > 8.

## Cierre

La siguiente lección abordará el juego de *Scopa*, una variante italiana que comparte el concepto de captura por igualdad pero emplea un mazo diferente y reglas de puntuación propias. Se profundizará en la dinámica de la mesa y en la estrategia de captura.
