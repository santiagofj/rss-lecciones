---
schemaVersion: 1
id: 19770559-1739-4e3f-b8dc-1d53fd095ada
sequence: 56
course: juegos-naipes
stepId: barbu
title: Barbu – Reglas completas y ejemplos
publishedAt: 2027-01-02T10:00:38.353Z
generationDate: 2027-01-02
summary: Barbu es un juego de bazas para cuatro jugadores sin parejas que
  alterna siete contratos distintos. Cada contrato impone una forma específica
  de evitar bazas o cartas, o de capturar valores, y la partida completa consta
  de 28 manos, una por cada jugador como declarador siete veces. La lección
  presenta la ficha del juego, la preparación, el desarrollo de las bazas, la
  puntuación y un ejemplo completo, con referencias a las fuentes consultadas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: f5adf1460e95d43ffd9ebc2a29a83d966f0487a9b23f76381d18700d5fdee4b6
---

## Contexto y fundamentos

En el repertorio de juegos de bazas, Barbu destaca por combinar contratos de evitación y de captura en una partida de 28 manos. Cada mano se rige por un contrato distinto que determina qué cartas o cuántas bazas deben ser evitadas o acumuladas. El juego se juega con cuatro jugadores sin parejas, usando la baraja francesa estándar de 52 cartas, sin comodines. Conocer las bases de la mecánica de bazas – seguir el palo liderado y superar la carta más alta – es requisito previo. Además, es necesario entender conceptos como **palo** (categoría de la carta), **baza** (conjunto de una carta jugada por cada jugador en una ronda) y **triunfo** (palo que supera a los demás cuando está presente). Estos conceptos se aplican de forma particular en cada contrato, lo que convierte a Barbu en un ejercicio de adaptación constante y de gestión de riesgos.

## Desarrollo

### Ficha del juego
- **Número de jugadores:** 4
- **Baraja:** Baraja francesa de 52 cartas, sin jokers.
- **Cartas retiradas:** Ninguna.
- **Objetivo:** Acumular la mayor cantidad de puntos al final de las 28 manos, evitando penalizaciones impuestas por los contratos negativos y cumpliendo los requisitos de los contratos positivos.
- **Valores y jerarquías:** En cada baza, el orden de fuerza es A > K > Q > J > 10 > 9 > 8 > 7 > 6 > 5 > 4 > 3 > 2, dentro del mismo palo. El triunfo, cuando está presente, sigue la misma jerarquía pero supera cualquier carta de otro palo.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador a la izquierda del repartidor inicia la primera baza.
- **Obligaciones:** Seguir el palo liderado si se posee; si no, se puede jugar cualquier carta, incluyendo triunfo.
- **Reposición:** No hay reposición de cartas durante la mano.
- **Excepciones y desempates:** En caso de empate de valor (imposible con la jerarquía única), la baza la gana la carta jugada primero.

### Preparación
1. **Barajar y cortar:** El repartidor baraja la baraja completa y permite a otro jugador cortar.
2. **Reparto:** Se reparten 13 cartas a cada jugador, una a una, en sentido horario.
3. **Declaración del contrato:** El repartidor declara el contrato para esa mano. Los siete contratos son rotativos: 
   - Sin bazas (el objetivo es no ganar ninguna baza).
   - Sin corazones (evitar cualquier corazón).
   - Sin reinas (evitar capturar reinas).
   - Barbu – sin rey de corazones (evitar el rey de corazones).
   - Misere (evitar todas las bazas, similar a Sin bazas pero con penalización distinta).
   - Cientos (capturar cartas de valor alto para sumar puntos positivos).
   - Juego (capturar cartas específicas con valores asignados).
   Cada jugador será repartidor siete veces, garantizando que cada contrato se juegue cuatro veces en una partida completa.

### Turnos (desarrollo de las bazas)
1. **Liderar la baza:** El jugador a la izquierda del repartidor juega la primera carta.
2. **Seguir el palo:** Cada jugador, en sentido horario, debe jugar una carta del mismo palo si la posee. Si no la tiene, puede jugar cualquier carta, incluido un triunfo.
3. **Determinar la baza ganadora:** La baza la gana la carta más alta del palo liderado, salvo que se haya jugado un triunfo; en ese caso, gana el triunfo más alto.
4. **Recoger la baza:** El ganador de la baza recoge las cartas y comienza la siguiente ronda.
5. **Repetir** hasta que se jueguen las 13 bazas de la mano.

### Final de mano
Al terminar las 13 bazas, cada jugador cuenta los elementos relevantes según el contrato declarado:
- En contratos de evitación, se contabilizan las bazas ganadas o las cartas prohibidas capturadas.
- En contratos de captura, se suman los valores de las cartas específicas.
Los puntos se anotan inmediatamente según la tabla de puntuación del contrato.

### Puntuación y victoria
| Contrato | Penalización / Recompensa | Comentario |
|----------|---------------------------|------------|
| Sin bazas | −2 puntos por cada baza ganada | Evitar cualquier baza. |
| Sin corazones | −6 puntos por cada corazón capturado | Cada corazón vale 6 puntos negativos. |
| Sin reinas | −25 puntos por cada reina capturada | Valor alto para desalentar su captura. |
| Barbu (sin rey de corazones) | −50 puntos si se captura el rey de corazones | Penalización única y severa. |
| Misere | −5 puntos por cada baza ganada | Similar a Sin bazas, pero con mayor penalización. |
| Cientos | +1 punto por cada carta de valor 10 o superior (10, J, Q, K, A) | Se premian cartas altas. |
| Juego | +1 punto por cada carta de 10 al as, +2 por cada 10 de triunfo | Recompensa por capturar cartas de alto valor y triunfos. |

Al finalizar las 28 manos, se suman los puntos obtenidos en cada contrato. El jugador con la mayor puntuación total es el vencedor.

### Ejemplo completo
**Situación:** Se juega la mano bajo el contrato *Sin corazones*. El repartidor declara el contrato y reparte las cartas. El jugador A inicia la primera baza con el 9 de tréboles. Los jugadores responden:
- B tiene 10 de tréboles y lo juega (supera al 9).
- C no posee tréboles y juega el 7 de diamantes.
- D no posee tréboles y juega el rey de corazones (un corazón).
El triunfo está ausente; la baza la gana B con el 10 de tréboles, quien recoge las cartas y lidera la siguiente baza.

**Desarrollo de la mano:** Supongamos que al final de la mano, los jugadores han capturado los siguientes corazones:
- A: 2 corazones (3 de corazones y 8 de corazones)
- B: 1 corazón (J de corazones)
- C: 0 corazones
- D: 0 corazones
Según la regla del contrato, cada corazón vale −6 puntos. Los cálculos son:
- A: 2 × (−6) = −12 puntos
- B: 1 × (−6) = −6 puntos
- C: 0 × (−6) = 0 puntos
- D: 0 × (−6) = 0 puntos
Los puntos se anotan en la hoja de puntuación. En este ejemplo, A incurre en la mayor penalización por capturar más corazones, lo que ilustra la importancia de desechar corazones cuando se está sin poder seguir el palo.

**Errores comunes y decisiones iniciales:**
- **Error:** Jugar un corazón cuando se posee un trébol y el palo liderado es trébol. La regla de obligación obliga a seguir el palo; jugar un corazón sería una infracción que, según la costumbre, se penaliza con la pérdida de la baza y posibles puntos adicionales.
- **Decisión correcta:** Descartar un corazón sólo cuando no se puede seguir el palo liderado. En la baza anterior, C y D descartaron corazones porque carecían de tréboles, lo cual es legal y estratégico bajo este contrato.

**Fuentes:** [Wikipedia – Barbu (game)](https://en.wikipedia.org/wiki/Barbu_(game)); [Wikipedia – Barbu (card game)](https://en.wikipedia.org/wiki/Barbu_(card_game)).

### Diferencias regionales principales
En algunas regiones de Francia, el contrato llamado *Barbu* se sustituye por *Rambo*, que asigna valores diferentes a las reinas. En otras variantes, el número de contratos puede variar, pero la mecánica básica de rotación y de evitar cartas específicas se mantiene. Estas diferencias no alteran las reglas aquí presentadas, que corresponden a la versión estándar descrita en las fuentes citadas.

## Cierre

Barbu combina la gestión de riesgos propia de los contratos de evitación con la necesidad de capturar valores positivos en los contratos de juego, ofreciendo una experiencia de juego que exige atención constante al contenido de la mano y a la evolución de la partida. El dominio de los conceptos de palo, baza y triunfo, junto con la disciplina para seguir las obligaciones de seguir el palo, constituye la base para una ejecución exitada. Al comprender la puntuación específica de cada contrato y al evitar errores comunes, el jugador puede maximizar su puntuación total al término de las 28 manos. Esta lección completa permite integrar Barbu dentro del recorrido de juegos de naipes, ampliando el repertorio del estudiante con un juego estructurado y estratégico.
