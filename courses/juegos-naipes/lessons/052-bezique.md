---
schemaVersion: 1
id: d273971a-cbca-4b47-8724-2e23674f18b3
sequence: 52
course: juegos-naipes
stepId: bezique
title: Bezique
publishedAt: 2026-12-29T10:37:39.056Z
generationDate: 2026-12-29
summary: Reglas completas del juego de bazas Bezique para dos jugadores, con
  descripción de la ficha, preparación, desarrollo de las bazas, fases de meld,
  conteo de puntos y condiciones de victoria, acompañado de ejemplos detallados
  y notas sobre variantes regionales.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 0ed587231eabe75005896c243d773bb323878c04b928b447741407e7671d90d9
---

## Contexto y fundamentos

El juego de cartas Bezique, de origen francés del siglo XIX, se caracteriza por combinar dos mecánicas principales: la captura de bazas y la declaración de combinaciones (melds). Su popularidad se mantuvo en círculos de caballería y clubes sociales, y sigue siendo apreciado por jugadores que disfrutan de la interacción entre estrategia de bazas y cálculo de puntuación. En este paso del recorrido, el alumno conoce ya varios juegos de bazas, por lo que se asume la familiaridad con conceptos básicos como palo, baza, triunfo y orden de jerarquía. El objetivo de la lección es presentar Bezique de forma integral, sin mezclar reglas de otros juegos, y proporcionar ejemplos que permitan al lector comprender el flujo completo de una partida y el método de acumulación de puntos hasta alcanzar el umbral fijado (1 000 o 1 500 puntos).

## Desarrollo

### Ficha del juego
- **Número de jugadores**: 2.
- **Baraja**: Dos mazos estándar de 52 cartas, sin comodines. Se retiran todas las cartas de rango 2 a 6, quedando 64 cartas (A, 10, K, Q, J, 9, 8, 7) en cada mazo.
- **Objetivo**: Alcanzar 1 000 o 1 500 puntos combinando puntos por melds y por bazas con cartas de alto valor.
- **Valor de las cartas**: As = 11 puntos, 10 = 10 puntos, Rey = 4, Reina = 3, Jota = 2, 9‑7 = 0.
- **Jerarquía de cartas**: Dentro del palo liderado, la carta de mayor rango gana la baza; cualquier carta de triunfo supera a cualquier carta del palo liderado, siguiendo el mismo orden de rango.
- **Dirección de juego**: Se juega en sentido horario.
- **Quién comienza**: El no‑dealer (el que no reparte) lidera la primera baza.
- **Obligaciones**: No hay obligación de seguir palo; el jugador puede jugar cualquier carta.
- **Reposición**: Después de cada baza el ganador recoge la baza, opcionalmente declara melds y luego roba una carta del stock. Cuando el stock se agota, se juegan las últimas ocho bazas sin posibilidad de melds.
- **Excepciones y desempates**: En caso de empate de rango dentro del mismo palo, la primera carta jugada gana la baza. Si dos jugadores juegan un triunfo del mismo rango, gana la primera jugada.

### Preparación
1. Barajar los dos mazos combinados y retirar los 2‑6 de cada uno.
2. Formar el **stock** con todas las cartas restantes.
3. Voltear la primera carta del stock y colocarla visible; su palo determina el **palo de triunfo** para la partida.
4. Repartir ocho cartas a cada jugador, una a una, comenzando por el dealer.
5. El resto del stock queda boca abajo en el centro de la mesa.

### Turnos y fases de juego
El juego se divide en dos fases intercaladas: la fase de **meld** (declaración de combinaciones) y la fase de **bazas**.

#### 1. Fase preliminar (meld) después de cada baza
- El jugador que gana la baza puede declarar cualquier meld válido antes de robar. Los melds reconocidos son:
  - **Ronda**: K + Q + J del mismo palo (valor 20 puntos).
  - **Pino**: K + Q + J del mismo palo más la misma combinación del otro mazo (valor 40 puntos).
  - **Bezique**: As de tréboles + 10 de corazones (valor 40 puntos). Esta es la combinación más valiosa.
- Cada meld se anota inmediatamente y sus puntos se suman al total del jugador.
- Un mismo conjunto de cartas no puede usarse para dos melds diferentes.

#### 2. Fase de juego (bazas)
- El no‑dealer lidera la primera baza. En cada baza, el líder elige cualquier carta y la coloca boca arriba.
- El oponente responde con cualquier carta de su mano; no está obligado a seguir palo ni a jugar triunfo.
- Determinación del ganador:
  1. Si alguna carta es del **palo de triunfo**, la de mayor rango entre los triunfos gana.
  2. Si no hay triunfos, la carta de mayor rango del **palo liderado** gana.
- El ganador recoge la baza, la coloca en su montón de capturas y, antes de robar, puede declarar melds adicionales.
- Después de declarar (o decidir no hacerlo), el ganador toma la carta superior del stock. El perdedor no roba en esa ronda.
- El juego continúa hasta que el stock se agota. En ese momento, cada jugador conserva las ocho cartas que le quedaron y se juegan ocho bazas más sin posibilidad de melds; en estas bazas el ganador simplemente recoge la baza sin robar.

### Final de mano y puntuación
Al concluir la partida (cuando se han jugado todas las bazas), se efectúa el recuento de puntos:
1. **Puntos por bazas**: Se suman los valores de todas las cartas capturadas (según la tabla de valores). Cada as y cada diez capturado se contabiliza como 10 puntos adicionales, conocidos como *brisques*.
2. **Puntos por melds**: Se añaden los puntos declarados durante la partida.
3. **Total**: La suma de ambos conceptos constituye el puntaje de la mano.

#### Ejemplo completo
Supongamos una partida en la que el palo de triunfo es **corazones**.
- **Baza 1**: El no‑dealer juega **K de tréboles**. El oponente responde con **A de corazones** (triunfo). El triunfo gana la baza. El ganador (oponente) recoge K♣ y A♥, declara un **Ronda** (K♣ Q♣ J♣) usando cartas de su mano y anota 20 puntos, y luego roba del stock.
- **Baza 2**: El mismo jugador lidera con **10 de corazones** (triunfo). El rival juega **Q de diamantes**. El 10♥ gana porque es triunfo. El ganador (líder) captura 10♥ y Q♦, no tiene melds y roba.
- ... (se omiten bazas intermedias para brevedad) ...
- **Últimas ocho bazas**: Después de agotar el stock, cada jugador conserva ocho cartas. Se juegan las bazas sin melds. Supongamos que el jugador A captura cartas cuyo valor total es 78 puntos y contiene 2 ases y 1 diez; el jugador B captura 66 puntos con 1 as y 2 dieces.
- **Cálculo de puntos**:
  - Jugador A: Valor de cartas = 78, brisques = (2 ases × 10) + (1 diez × 10) = 30, melds declarados = 20 (una ronda). Total = 78 + 30 + 20 = 128 puntos.
  - Jugador B: Valor de cartas = 66, brisques = (1 as × 10) + (2 dieces × 10) = 30, melds = 0. Total = 66 + 30 + 0 = 96 puntos.
El jugador A gana la mano con 128 puntos.

### Victoria
- La partida continúa con nuevas manos hasta que uno de los jugadores alcanza o supera el objetivo acordado (1 000 o 1 500 puntos). Si el stock se agota y ninguno ha alcanzado el objetivo, se comparan los totales; el jugador con mayor puntuación es declarado ganador de la partida.
- En caso de empate exacto al final de una mano, el desempate se resuelve por la mayor cantidad de *brisques* (ases y dieces). Si persiste el empate, la partida se prolonga con una mano adicional.

### Fuentes
- [Official Game Rules – Bezique](https://officialgamerules.org?p=4500)
- [White Knuckle Cards – Bezique](https://whiteknucklecards.com/games/bezique.html)
- [Britannica – Bezique](https://www.britannica.com/topic/bezique)

### Diferencias regionales principales
- En algunas regiones de Europa Central, el **palo de triunfo** se determina por la última carta del stock en vez de la primera; la mecánica de melds permanece idéntica.
- En variantes americanas, el **valor del diez** se considera 10 puntos en lugar de 0, lo que incrementa la puntuación de los brisques.
- En versiones de juego de club, se permite la declaración de **doble Bezique** (dos pares As de tréboles + 10 de corazones) con un valor de 80 puntos, aunque esta regla no está incluida en la presente lección.

## Cierre

Bezique combina la precisión del cálculo de puntos con la flexibilidad de la selección de cartas, ofreciendo a jugadores experimentados una experiencia de juego profunda y estructurada. La comprensión de las fases de meld y de la dinámica de bazas, así como la correcta contabilización de los brisques, permite alcanzar de manera sistemática el objetivo de puntuación. Esta lección completa el estudio del juego actual y prepara al alumno para abordar los próximos títulos del recorrido sin interrupciones conceptuales.
