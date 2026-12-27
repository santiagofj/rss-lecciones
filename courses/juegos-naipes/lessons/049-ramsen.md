---
schemaVersion: 1
id: 8144ae4e-b87e-4efe-9c18-2119e008dcac
sequence: 49
course: juegos-naipes
stepId: ramsen
title: Ramsen
publishedAt: 2026-12-27T09:56:34.545Z
generationDate: 2026-12-26
summary: Reglas completas para jugar Ramsen, juego de bazas de origen alemán
  para 3‑5 jugadores, con objetivo de completar dos cruces de puntuación
  mediante la captura de bazas y evitar la penalización por quedarse sin trucos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 4fa9286a5ee567b68bcadb5a7546e733b473bbc02f18f9e045481269a785a48a
---

## Contexto y fundamentos

Ramsen es un juego de bazas tradicional de la región alemana del sur, conocido también como *Rams*. Se emplea una baraja de 32 cartas (A K Q J 10 9 8 7) sin comodines. El juego está pensado para grupos de tres a cinco participantes y se caracteriza por una mecánica de obligar al jugador a seguir el palo, cortar con el triunfo y superar la carta más alta cuando sea posible. Estas obligaciones, denominadas *Farbzwang*, *Trumpfzwang* y *Stechzwang*, garantizan una dinámica estratégica donde la gestión de la mano y la anticipación de las bazas son esenciales.

El objetivo observable es ser el primero en completar dos cruces de puntuación. Cada cruce consiste en marcar cinco bazas ganadas en forma de una cruz dibujada para cada jugador; la quinta baza completa la primera cruz y la décima la segunda. Un jugador que no gane ninguna baza en una ronda recibe una cruz extra como penalización. La partida avanza hasta que algún participante completa dos cruces, declarándose vencedor.

El contexto del alumno implica conocimiento previo de juegos de bazas como truco, conga, canasta, rummy y escoba, por lo que los conceptos de palo, baza y triunfo no requieren definiciones extensas, aunque se aclararán las particularidades de Ramsen. La normativa sigue la variante descrita en la fuente consultada: [Wikipedia – Ramsen](https://en.wikipedia.org/wiki/Ramsen_(card_game)). No se mezclarán reglas de otros juegos ni se introducirán variantes adicionales.

Esta lección se plantea como una exposición autónoma, apta para ser leída en un lector RSS y aplicable de forma inmediata en la mesa de juego.

## Desarrollo

### Ficha del juego

- **Nombre**: Ramsen
- **Número de jugadores**: 3‑5
- **Baraja**: 32 cartas (A K Q J 10 9 8 7) de los cuatro palos tradicionales (corazones, diamantes, tréboles, picas).
- **Cartas retiradas**: Ninguna; se utiliza la baraja completa.
- **Objetivo**: Completar dos cruces de puntuación mediante la captura de bazas; evitar la penalización por no ganar bazas.
- **Valores de las cartas**: En orden de fuerza para ganar una baza: A > K > Q > J > 10 > 9 > 8 > 7.
- **Jerarquía del triunfo**: El palo designado como triunfo supera a cualquier carta de los demás palos, siguiendo el mismo orden de fuerza.
- **Dirección de juego**: Horaria.
- **Quién comienza**: El jugador a la derecha del repartidor (forehand) lidera la primera baza; si ha pasado, el siguiente jugador activo lo hace.
- **Obligaciones**: *Farbzwang* (seguir el palo), *Trumpfzwang* (cortar con triunfo si no se puede seguir), *Stechzwang* (superar la carta más alta del palo o triunfo si es posible).
- **Reposición**: No hay reposición de cartas durante la partida.
- **Excepciones**: Un jugador que no pueda cumplir ninguna obligación puede jugar cualquier carta.
- **Desempates**: En caso de que dos bazas se ganen simultáneamente por igualdad de valor (imposible bajo la jerarquía establecida), la baza la gana el jugador que lideró la jugada.

### Preparación

1. Se baraja la baraja completa y se reparte **cinco cartas** a cada jugador.
2. La carta siguiente del mazo se coloca descubierta para determinar el **palo de triunfo**. Si la carta es un 7, se vuelve a barajar y volver a repartir.
3. El resto del mazo se coloca boca abajo como **pozo**.
4. Cada jugador examina su mano y decide **pasar** (renunciar a jugar la ronda) o **anunciar "jugar"**. El jugador que haya tomado la **viuda** (la carta de triunfo) está obligado a jugar.
5. Los jugadores que pasaron quedan fuera de la ronda; el juego continúa solo con los que anunciaron.

### Turnos (Desarrollo de la ronda)

1. **Liderar la baza**: El forehand (jugador a la derecha del repartidor) lidera la primera baza. Si el forehand ha pasado, el siguiente jugador activo asume el liderazgo.
2. **Obligaciones de la jugada**:
   - Si el jugador posee cartas del palo liderado, debe jugar una de ellas (*Farbzwang*).
   - Si no posee cartas del palo liderado pero tiene cartas del triunfo, debe jugar una de ellas (*Trumpfzwang*).
   - Si puede seguir el palo o cortar, debe intentar **superar** la carta más alta jugada hasta el momento (*Stechzwang*). Sólo si no dispone de una carta superior puede jugar la más alta disponible.
3. **Carta libre**: Cuando el jugador no pueda cumplir ninguna de las obligaciones anteriores, puede descartar cualquier carta de su mano.
4. **Determinación del ganador de la baza**: Se compara la carta más alta del palo liderado; si se ha jugado un triunfo, el triunfo más alto gana. El ganador de la baza recoge la carta y la coloca frente a sí, marcando una posición en su cruz.
5. El ganador de la baza lidera la siguiente ronda.

### Final de mano

Una **mano** termina cuando se han jugado las cinco bazas (una por cada carta de la mano). Cada jugador cuenta cuántas bazas ha ganado y marca las correspondientes posiciones en su cruz. Si un jugador ha completado la quinta baza, su cruz se considera **cerrada**. La partida continúa con una nueva distribución de cartas y una nueva carta de triunfo.

### Puntuación y victoria

- Cada baza ganada se representa con una marca en la cruz del jugador.
- **Cruz completa**: Cinco marcas forman la primera cruz; la siguiente serie de cinco marcas forma la segunda cruz.
- **Victoria**: El primer jugador que complete **dos cruces** (diez bazas) gana la partida.
- **Penalización**: Un jugador que no haya ganado ninguna baza en una ronda recibe una cruz extra (una marca adicional) que se suma a su cuenta de cruces.

### Ejemplo completo

Supongamos una partida con **4 jugadores** (A, B, C, D). La carta de triunfo es **Picas**.

1. **Reparto**: Cada jugador recibe 5 cartas. Jugador A tiene: A♣, K♣, 10♠, 9♦, 8♥. Jugador B: Q♠, J♠, 7♠, 8♣, 9♣. Jugador C: A♠, K♠, Q♣, 10♦, 7♥. Jugador D: K♥, J♦, 10♥, 9♠, 8♠.
2. **Anuncios**: Todos deciden jugar.
3. **Primera baza**: Forehand (A) lidera con **A♣**. B sigue con **8♣** (obligado a seguir el palo). C no tiene ♣, pero tiene **Q♣** y la juega (corte permitido pero no obligatorio). D tampoco tiene ♣, pero posee **9♠** (carta libre). La carta más alta del palo ♣ es A♣, por lo que A gana la baza y marca la primera posición de su cruz.
4. **Segunda baza**: A lidera con **K♣**. B no tiene ♣, pero tiene **J♠** (trump) y debe jugarlo (*Trumpfzwang*). C tampoco tiene ♣, pero posee **A♠** (trump) y, al poder superar J♠, debe jugar A♠ (*Stechzwang*). D tampoco tiene ♣ ni trump, juega **10♥** (carta libre). El triunfo más alto es A♠, por lo que C gana la baza y marca la primera posición de su cruz.
5. **Tercera baza**: C lidera con **K♠** (trump). A no tiene ♠, pero tiene **10♠**, que debe jugar (*Trumpfzwang*). B tiene **7♠**, también trump, y debe superar 10♠; juega **7♠** (no supera, pero es la única opción). D tiene **9♠**, supera 10♠, por lo que debe jugar 9♠ (*Stechzwang*). El triunfo más alto es 9♠, gana D y marca su primera posición.
6. **Cuarta baza**: D lidera con **K♥**. A tiene **8♥**, debe jugarla (*Farbzwang*). B no tiene ♥, juega **7♥** (carta libre). C tiene **7♥**, debe seguir (*Farbzwang*) y jugarla. La carta más alta de ♥ es K♥, por lo que D gana otra baza (dos marcas).
7. **Quinta baza**: D lidera con **J♦**. A no tiene ♦, juega **9♦** (carta libre). B no tiene ♦, juega **9♣** (carta libre). C tiene **10♦**, debe jugarla (*Farbzwang*). La carta más alta de ♦ es 10♦, gana C (dos marcas).

Al final de la mano, los marcadores son:
- A: 1 baza
- B: 0 bazas (recibe una cruz extra por penalización)
- C: 2 bazas
- D: 2 bazas

Ningún jugador ha completado una cruz completa; la partida continúa con una nueva distribución. El ejemplo ilustra cómo se aplican *Farbzwang*, *Trumpfzwang* y *Stechzwang* y cómo se registran las bazas en la cruz.

### Diferencias regionales principales

En algunas variantes de Baviera se permite que el jugador que no pueda seguir ni cortar juegue una carta del mismo palo aunque sea de menor valor, mientras que en la versión estándar descrita aquí se permite cualquier carta. Otras regiones pueden usar una baraja de 24 cartas (quitando los 8 y 7), reduciendo la duración de la partida pero manteniendo la mecánica de cruces.

## Cierre

Ramsen consolida los conceptos de obligar al jugador a seguir el palo, cortar con el triunfo y superar la carta más alta, proporcionando una estructura de juego que favorece la planificación y el control de la mano. La mecánica de las cruces de puntuación introduce un objetivo de progreso visible, facilitando la evaluación del rendimiento sin recurrir a apuestas. Al completar esta lección, el alumno posee los conocimientos necesarios para organizar y dirigir una partida de Ramsen, comprendiendo tanto la teoría como la práctica de las reglas, y está preparado para integrar este juego en el recorrido de cartas diarias propuesto.
