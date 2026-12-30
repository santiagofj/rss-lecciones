---
schemaVersion: 1
id: 264879ca-dad7-4f1c-8741-e05b04515029
sequence: 53
course: juegos-naipes
stepId: doppelkopf
title: Doppelkopf
publishedAt: 2026-12-30T10:26:12.599Z
generationDate: 2026-12-30
summary: Doppelkopf es un juego de bazas para cuatro jugadores que utiliza una
  baraja de 48 cartas (dos copias de cada As, 10, Rey, Reina, Jota y 9). El
  objetivo es acumular al menos 121 puntos de carta en las bazas obtenidas, ya
  sea como parte de una pareja o como solista en un contrato individual. El
  juego combina una mecánica de alianzas ocultas, un palo de triunfo amplio y un
  sistema de puntuación basado en valores de carta tradicionales.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: f111b8d027c4a1fce2f00470e69b27c7eab08ab3ff01ac0505c2087f61f1a938
---

## Contexto y fundamentos

Doppelkopf pertenece a la familia de los juegos de bazas de origen germano‑suizo, difundido principalmente en el norte de Alemania. A diferencia de los juegos de bazas en los que las alianzas son fijas (por ejemplo, Bridge), en Doppelkopf la composición de la pareja se determina durante la partida mediante la posesión de las dos **reinas de trébol** (las llamadas *Elderly*). Este aspecto introduce una dimensión de información parcial que obliga a los jugadores a deducir la distribución de alianzas a partir de las cartas jugadas.

El juego se juega con una baraja de 48 cartas: se emplean dos copias de cada rango (As, 10, Rey, Reina, Jota, 9) de los cuatro palos tradicionales (corazones, diamantes, tréboles y picas). No se retiran cartas. Cada mano consta de 12 bazas, ya que cada jugador recibe 12 cartas. El punto de corte de 121 puntos proviene del total de 240 puntos disponibles en la baraja; al alcanzar la mitad más una unidad, el equipo o el solista asegura la victoria de la mano.

Este documento presenta las reglas completas del juego, sin incorporar variantes adicionales ni reglas de otros juegos. Se citan las fuentes consultadas para la redacción: [Deckforged](https://deckforged.com/card-games/doppelkopf), [White Knuckle Cards](https://whiteknucklecards.com/games/doppelkopf.html) y [Deck‑of‑Cards.com](https://www.deck-of-cards.com/doppelkopf.html).

## Desarrollo

### Ficha del juego

- **Número de jugadores:** 4 (sentados en sentido horario).
- **Baraja:** 48 cartas (dos copias de As, 10, Rey, Reina, Jota y 9 de cada palo).
- **Cartas retiradas:** ninguna.
- **Objetivo:** alcanzar 121 puntos de carta en las bazas ganadas, ya sea como pareja o como solista.
- **Valores de carta:** As = 11, 10 = 10, Rey = 4, Reina = 3, Jota = 2, 9 = 0.
- **Orden natural (no triunfo):** As > 10 > Rey > Reina > Jota > 9.
- **Dirección de juego:** horario.
- **Quién comienza:** el jugador a la izquierda del repartidor, salvo que haya un contrato solista, en cuyo caso el solista inicia.
- **Obligaciones:** seguir el palo liderado si se posee; si no, se puede jugar cualquier carta.
- **Reposición:** no hay reposición durante la mano.
- **Excepciones y desempates:** en caso de empate en puntos al final de una mano, gana el equipo o solista que haya tomado la última baza.

### Preparación

1. El repartidor baraja la baraja completa y reparte 12 cartas a cada jugador en grupos de tres, en sentido horario.
2. Cada jugador revisa su mano y determina si posee alguna de las **reinas de trébol** (Q♣). La posesión de una o ambas determina la posible alianza.
3. Se decide si se jugará una partida estándar (pareja) o un **contrato solista** (por ejemplo, *Solo* o *Herrensolo*). En una partida estándar, la alianza se forma automáticamente cuando ambos jugadores con Q♣ revelan su carta en el transcurso de la partida.

### Turnos y desarrollo de la partida

1. **Liderazgo inicial:** el jugador a la izquierda del repartidor lidera la primera baza. Si hay un contrato solista, el solista lidera.
2. **Orden de juego:** cada jugador, en sentido horario, juega una carta.
3. **Regla de seguir palo:** si el jugador posee alguna carta del palo liderado, debe jugar una de ellas. Si no, puede jugar cualquier carta, incluyendo triunfos.
4. **Triunfos:** el palo de triunfo está compuesto por:
   - Todas las **reinas** (Q♣, Q♠, Q♥, Q♦),
   - Todas las **jotas** (J♣, J♠, J♥, J♦),
   - Todas las **diamantes** (A♦, 10♦, K♦, Q♦, J♦, 9♦).
   El orden de los triunfos, de mayor a menor, es:
   1. 10♥ (la llamada *Daus*),
   2. Q♣,
   3. Q♠,
   4. Q♥,
   5. Q♦,
   6. J♣,
   7. J♠,
   8. J♥,
   9. J♦,
   10. A♦,
   11. 10♦,
   12. K♦,
   13. 9♦.
5. **Determinación de la baza ganadora:** si se ha jugado al menos un triunfo, la baza la gana el triunfo de mayor rango. Si no hay triunfos, la baza la gana la carta más alta del palo liderado.
6. **Recogida de la baza:** el ganador de la baza recoge las cartas, anota mentalmente los puntos y lidera la siguiente baza.

### Final de mano y puntuación

Después de 12 bazas, se suman los valores de carta obtenidos por cada equipo (o por el solista). La distribución de puntos es la siguiente:

- **Equipo A** (jugadores 1 y 3, por ejemplo) obtiene X puntos.
- **Equipo B** (jugadores 2 y 4) obtiene 240 − X puntos.

Si un equipo alcanza **≥ 121 puntos**, gana la mano y el equipo contrario anota los puntos restantes (240 − X). En caso de contrato solista, el solista necesita también 121 puntos para ganar; si no los alcanza, el equipo contrario suma los puntos del solista.

#### Ejemplo completo

Supongamos la siguiente distribución de puntos al final de la mano:
- Jugador 1: 30 puntos
- Jugador 2: 45 puntos
- Jugador 3: 35 puntos
- Jugador 4: 130 puntos

Los jugadores 1 y 3 forman una pareja (total 65 puntos). Los jugadores 2 y 4 forman la otra pareja (total 175 puntos). Como 175 ≥ 121, el equipo de los jugadores 2 y 4 gana la mano. El equipo perdedor registra los 65 puntos como **puntos perdidos**.

En caso de **solo** (por ejemplo, el jugador 4 declara *Solo* y juega contra los otros tres), los puntos del solista se comparan directamente con 121. Si el solista acumula 121 o más, gana; de lo contrario, el equipo de los tres jugadores suma los puntos del solista y gana la mano.

### Errores habituales y decisiones críticas

- **No seguir el palo:** jugar un triunfo cuando se dispone de carta del palo liderado invalida la baza; la regla obliga a seguir el palo.
- **Confusión de valores:** el 10 vale 10 puntos, mientras que el As vale 11. En algunos juegos de bazas el diez tiene valor bajo; aquí su peso es alto y afecta directamente al objetivo de 121 puntos.
- **Identificación tardía de la alianza:** esperar a que ambas Q♣ se jueguen antes de coordinar la estrategia puede costar bazas clave. Los jugadores deben observar el patrón de juego para inferir la pareja lo antes posible.
- **Desperdicio de triunfos menores:** usar un 9♦ (trump bajo) cuando se posee un triunfo superior reduce la capacidad de capturar bazas posteriores.

### Convenciones de mesa

- **Anuncio de contrato:** antes de la primera baza, cualquier jugador puede declarar *Solo*; este anuncio es irrevocable.
- **Comunicación limitada:** no se permite hablar del contenido de la mano, pero señalar la jugada de la Q♣ al ganar una baza es aceptado como confirmación de alianza.
- **Desempate:** si al final de la mano ambos equipos llegan a 120 puntos (imposible con la baraja completa, pero teóricamente), el equipo que haya tomado la última baza se declara ganador.

### Fuentes

- [Deckforged – Doppelkopf](https://deckforged.com/card-games/doppelkopf)
- [White Knuckle Cards – Doppelkopf](https://whiteknucklecards.com/games/doppelkopf.html)
- [Deck‑of‑Cards.com – Doppelkopf](https://www.deck-of-cards.com/doppelkopf.html)

## Cierre

Esta lección ha presentado el juego de Doppelkopf con un enfoque académico, describiendo su estructura de baraja, alianzas ocultas, reglas de juego, sistema de puntuación y los errores comunes que pueden surgir durante la partida. El conocimiento de estos elementos permite al alumno, ya familiarizado con otros juegos de bazas, incorporar rápidamente Doppelkopf a su repertorio y comprender la interacción estratégica que emerge de la combinación de información parcial y valores de carta. La continuidad del curso seguirá introduciendo juegos de distintas tradiciones, manteniendo la profundidad analítica y la claridad normativa requerida para el aprendizaje autónomo.
