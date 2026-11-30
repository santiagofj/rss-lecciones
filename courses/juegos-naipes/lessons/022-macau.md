---
schemaVersion: 1
id: fb6aa9c3-f3c6-45d5-bacf-506117034fb9
sequence: 22
course: juegos-naipes
stepId: macau
title: Macau
publishedAt: 2026-11-30T13:12:33.746Z
generationDate: 2026-11-29
summary: Reglas completas del juego de cartas Macau, un juego de descarte y
  penalización para 2‑10 jugadores que combina estrategia y gestión de la mano
  hasta alcanzar 500 puntos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 31695a1d76dd1306ab4b8f4a3f65bfc87fc5aaea3a0fd3c99120bdd89edc02ed
---

## Por qué ahora

Macau introduce mecánicas de acción y reacción que amplían la experiencia de juegos de descarte como Old Maid, pero con un objetivo acumulativo de puntuación. Después de haber trabajado con juegos de captura y de apuesta, es útil practicar la gestión de penalizaciones y la planificación a medio plazo antes de abordar juegos de mayor complejidad estratégica.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 2‑10 (2‑4 con un solo mazo, más jugadores pueden añadir mazos idénticos).
- **Baraja:** 52 cartas estándar, sin comodines. No se retiran cartas.
- **Objetivo:** ser el primer jugador en acumular ≥ 500 puntos mediante la eliminación de cartas de la mano y la captura de puntos de penalización de los oponentes.
- **Valores de cartas:**
  - 4‑9 = 5 puntos cada una.
  - 10, J, Q, K = 10 puntos cada una.
  - 2 = 20 puntos.
  - 3 = 30 puntos.
  - As = 50 puntos.
  - Rey de corazones = 150 puntos.
- **Jerarquía:** No influye en la captura de bazas; las cartas se usan principalmente para generar penalizaciones.
- **Dirección de juego:** Horaria.
- **Quién comienza:** El jugador a la izquierda del repartidor.

### Preparación
1. Barajar el mazo (o mazos) y colocar la pila de descarte vacía.
2. Repartir 5 cartas a cada jugador cuando se juega con 2‑4 jugadores; con más jugadores se pueden repartir 5 cartas y, si se usan varios mazos, se aumenta la mano según lo acuerde el grupo.
3. Voltear la carta superior del mazo restante y colocarla boca arriba como inicio de la pila de descarte. Si la carta es una de acción (2, 3, 5, Rey de corazones, As o Reina) se vuelve a colocar bajo el mazo y se vuelve a voltear la siguiente carta.

### Turnos
- En su turno, el jugador debe **jugar una carta** de su mano sobre la pila de descarte.
- **Carta 5:** permite jugar inmediatamente una segunda carta encima de la 5.
- **Reina (Q):** cambia el palo actual a su propio palo; se considera una carta de acción que afecta solo al palo.
- **As:** actúa como comodín y permite declarar cualquier palo para la pila de descarte.
- **Penalizaciones:**
  - **2:** obliga al siguiente jugador a robar 2 cartas, salvo que este también juegue un 2, transmitiendo la penalización acumulada.
  - **3:** obliga a robar 3 cartas bajo la misma regla de transmisión.
  - **Rey de corazones (KH):** obliga a robar 5 cartas.
- Después de jugar, el jugador puede **descartar una carta del mismo palo** que la carta superior de la pila si la posee; si no, debe robar una carta del mazo.

### Final de mano
Una mano termina cuando el mazo se agota y ningún jugador puede jugar más cartas. En ese momento se procede al recuento de puntos.

### Puntuación y victoria
1. Cada jugador suma los puntos de las cartas que **permanezcan en su mano** según la tabla de valores.
2. Los puntos obtenidos se **añaden** al total acumulado del jugador.
3. El primer jugador cuyo total alcance o supere los 500 puntos gana la partida.

### Términos clave
- **Palo:** uno de los cuatro colores tradicionales (picas, corazones, diamantes, tréboles). En Macau el palo solo es relevante para la regla de descarte adicional y para las cartas Reina y As que pueden cambiarlo.
- **Baza:** No se forman bazas en este juego; las cartas se juegan sobre una pila común.
- **Triunfo:** No existe un palo de triunfo permanente; el palo activo es el de la carta superior de la pila de descarte y puede ser alterado por Reina o As.

### Ejemplo completo
Supongamos una partida de 4 jugadores (A, B, C, D) con un solo mazo.
1. **Reparto:** Cada jugador recibe 5 cartas.
   - A: 2♣, 7♦, Q♥, 5♠, K♥
   - B: 3♥, 9♣, A♠, 4♦, 8♥
   - C: 5♦, J♠, 2♥, 6♣, 10♥
   - D: K♣, 3♣, Q♦, 8♠, 9♥
2. **Carta inicial de la pila:** 9♠ (palo picas).
3. **Turno A:** Juega 5♠. Como es 5, A puede jugar inmediatamente otra carta del mismo palo; juega 2♣ sobre la 5♠. La pila ahora muestra 2♣.
   - Penalización: 2 obliga a B a robar 2 cartas a menos que juegue otro 2.
4. **Turno B:** B no tiene 2, decide jugar A♠ (comodín). Declara el palo de **corazones**. La pila muestra A♠ (palo corazones).
5. **Turno C:** C juega 2♥ sobre el As, transmitiendo la penalización de 2 a D.
6. **Turno D:** D responde con 2♣, cancelando la penalización y pasando la carga a A (el siguiente jugador). La pila muestra 2♣.
7. **Turno A:** A no posee 2, debe robar 2 cartas del mazo: recibe 4♠ y J♦.
   - Además, como la carta superior es 2♣, A puede descartar una carta del mismo palo si la tiene; no la tiene, por lo que termina su turno.
8. El juego continúa siguiendo las mismas reglas hasta que el mazo se agota.
9. **Recuento final:** Supongamos que al agotarse el mazo quedan en mano:
   - A: 7♦, Q♥, K♥, 4♠, J♦ (puntos: 5+10+150+5+10 = 180)
   - B: 9♣, 8♥, 3♥ (puntos: 5+5+30 = 40)
   - C: J♠, 6♣, 10♥ (puntos: 10+5+10 = 25)
   - D: K♣, 3♣, Q♦, 8♠, 9♥ (puntos: 10+30+10+5+5 = 60)
10. Cada jugador suma estos puntos a su total acumulado. Si A ya tenía 350 puntos, ahora pasa a 530 y gana la partida.

### Fuentes
- [Wikipedia – Macau (juego de cartas)](https://en.wikipedia.org/wiki/Macau_(card_game))
- [Gambiter – Macau Card Game Rules](https://gambiter.com/cards/Macau_card_game.html)

Esta explicación mantiene la integridad del reglamento sin mezclar variantes externas y detalla cada paso necesario para jugar una partida completa.

## Práctica

#### Tarea práctica
1. Reúne a 3‑5 personas y forma una partida con un mazo completo.
2. Distribuye 5 cartas a cada jugador y coloca la carta inicial siguiendo la regla de descarte de acción.
3. Juega una mano completa siguiendo estrictamente las reglas de acción de 2, 3, 5, Reina, As y Rey de corazones.
4. Al agotarse el mazo, cuenta los puntos de cada mano y registra el total acumulado.
5. Repite la mano hasta que algún jugador alcance o supere los 500 puntos.
6. Anota cualquier situación en la que una penalización se haya transmitido varias veces y reflexiona sobre la ventaja de romper la cadena jugando la misma carta de penalización.

#### Simulación en solitario
Si no dispones de compañeros, baraja y reparte una mano de 5 cartas para ti. Simula los turnos de los demás jugadores colocando cartas aleatorias que respeten las reglas de acción. Lleva un registro de los puntos que quedarían en tu mano al final del mazo y verifica que el cálculo coincida con la tabla de valores.

Esta práctica permite interiorizar la mecánica de transmisión de penalizaciones y la importancia de conservar cartas de bajo valor para evitar acumulaciones de puntos al final de la mano.

## Comprobaciones

1. ¿Qué carta permite al jugador cambiar el palo activo de la pila de descarte?
Respuesta: La Reina (Q) cambia el palo al de su propio palo.
2. Si un jugador termina su turno sin poder descartar una carta del mismo palo que la carta superior, ¿qué acción debe realizar?
Respuesta: Debe robar una carta del mazo.

## Cierre

La partida de Macau refuerza la gestión de penalizaciones y la planificación a medio plazo. En la siguiente lección se abordará Brisca, un juego de bazas y triunfos que introduce la captura de cartas según su valor y jerarquía.
