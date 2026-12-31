---
schemaVersion: 1
id: 0428f636-53d1-4db5-b320-0a4482e8bea1
sequence: 54
course: juegos-naipes
stepId: manille
title: Manille
publishedAt: 2026-12-31T10:24:32.424Z
generationDate: 2026-12-31
summary: Reglas completas y análisis de Manille, juego de bazas para cuatro
  jugadores con baraja de 32 cartas, incluyendo preparación, desarrollo de cada
  baza, cálculo de puntuación, ejemplos ilustrados y consideraciones de
  convenciones y variantes regionales.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 7c4c8d3ec941ac63e879064419e0c1940ad965284ff424b29c55f0c5d031f4d6
---

## Contexto y fundamentos

Manille es un juego de bazas originario de la zona occidental de Francia y del norte de España, conocido también como **Malilla**. Se juega con una baraja de 32 cartas (del 7 al As en cada uno de los cuatro palos) y está estructurado en parejas, de modo que la interacción entre los compañeros es esencial para alcanzar la puntuación objetivo. El objetivo observable del paso actual es ser la primera pareja que supere los 30 puntos en una mano sumando los valores de sus cartas ganadas.

El juego se sitúa dentro de la familia de los juegos de bazas de tipo **trump** (triunfo). A diferencia de juegos como la Escoba, la captura de la baza se decide por jerarquía de valores dentro del palo jugado o por la presencia de un triunfo. La mecánica obliga a seguir el palo si es posible, y en ausencia de esa posibilidad se debe jugar un triunfo o descartar, lo que genera una dinámica estratégica clara para los jugadores con experiencia en trucos, conga, canasta, rummy y escoba.

Para comprender Manille es necesario dominar algunos conceptos básicos que aparecen frecuentemente en la literatura de juegos de naipes:

- **Palo**: uno de los cuatro grupos de cartas (oros, copas, espadas y bastos en la baraja española, o corazones, diamantes, tréboles y picas en la baraja francesa). En Manille el palo de **triunfo** tiene preeminencia sobre los demás.
- **Baza**: conjunto de una carta jugada por cada participante en una ronda. El ganador de la baza es quien aporta la carta de mayor jerarquía dentro del palo liderado, o el triunfo más alto si se ha jugado uno.
- **Triunfo**: palo designado al inicio de la partida que supera a los demás en cualquier situación de captura.
- **Valor de carta**: en Manille cada carta tiene una jerarquía para ganar la baza (10 > A > K > Q > J > 9 > 8 > 7) y, simultáneamente, un valor en puntos (A = 5, K = 4, Q = 3, J = 2, 10 = 1, 9‑8‑7 = 0). Los dos sistemas pueden coincidir parcialmente, por lo que es crucial distinguir entre el valor para ganar la baza y el valor para la puntuación.

El presente documento sigue las fuentes consultadas para la elaboración de la normativa: Wikipedia (Malilla y Manille) y Cats at Cards (Manille) [[1]](https://en.wikipedia.org/wiki/Malilla_(card_game)) [[2]](https://en.wikipedia.org/wiki/Manille) [[3]](https://www.catsatcards.com/Games/Manille.html). No se incluyen variantes adicionales ni reglas de juegos distintos.

---

## Desarrollo

### Ficha del juego

- **Número de jugadores**: 4 (dos parejas).
- **Baraja**: 32 cartas, del 7 al As de cada palo.
- **Cartas retiradas**: ninguna; el mazo completo se reparte.
- **Objetivo**: alcanzar al menos 30 puntos de diferencia respecto a 30 en la contabilización de la mano; la partida continúa hasta que una pareja alcance la puntuación total acordada (por ejemplo, 200 puntos).
- **Valores y jerarquías**:
  - Jerarquía de baza: 10 > A > K > Q > J > 9 > 8 > 7.
  - Valor en puntos: A = 5, K = 4, Q = 3, J = 2, 10 = 1, 9‑8‑7 = 0.
- **Dirección de juego**: en sentido horario.
- **Quién comienza**: el jugador a la izquierda del repartidor lidera la primera baza.
- **Obligaciones**: seguir el palo si se posee; si no, jugar un triunfo obligatoriamente; si tampoco se posee triunfo, descartar cualquier carta.
- **Reposición**: no hay reposición durante la mano; todas las cartas se juegan en ocho bazas.
- **Excepciones y desempates**: no existen empates en la captura de una baza porque la jerarquía es total. En caso de empate en la puntuación final de la mano, la pareja que haya ganado la última baza se considera vencedora de la mano.

### Preparación

1. **Selección del repartidor**: se determina al azar (por ejemplo, mediante el corte de la baraja). El repartidor baraja y reparte ocho cartas a cada jugador, una a una, en sentido horario.
2. **Declaración del triunfo**: el repartidor mira su mano y anuncia el palo de triunfo o declara "sin triunfo". Si se declara "sin triunfo", los valores de las cartas se duplican al contabilizar los puntos de la mano.
3. **Visibilidad**: cada jugador observa únicamente sus propias ocho cartas; no hay intercambio de información antes de iniciar la primera baza.

### Turnos y desarrollo de las bazas

- **Liderar una baza**: el jugador que ganó la baza anterior (o el jugador a la izquierda del repartidor en la primera) coloca una carta cualquiera como carta lider.
- **Respuesta de los demás**:
  1. **Seguir el palo**: si el jugador posee alguna carta del mismo palo que la carta lider, debe jugar una de ellas. No hay obligación de superar la carta lider; basta con jugar cualquier carta del mismo palo.
  2. **Triunfo obligatorio**: si no se tiene carta del palo lider, se debe jugar un triunfo si se posee al menos uno.
  3. **Descartar**: si ni el palo lider ni un triunfo están disponibles, el jugador puede descartar cualquier carta.
- **Determinación del ganador de la baza**:
  - Si se jugaron cartas del mismo palo que la lider, gana la de mayor jerarquía dentro de ese palo.
  - Si se introdujo al menos un triunfo, gana el triunfo de mayor jerarquía, independientemente del palo lider.
- **Recolección de la baza**: el ganador recoge las ocho cartas, las coloca frente a su pareja y se convierte en el líder de la siguiente baza.

### Final de mano y puntuación

Al concluir las ocho bazas, cada pareja suma los valores en puntos de todas las cartas que ha ganado. El total de puntos en el mazo es 60. Cada pareja calcula su puntuación de la mano como:

```
Puntuación de la pareja = 60 - puntos obtenidos por la pareja
```

La diferencia entre la puntuación de la pareja y 30 constituye los puntos de la mano que se añaden al marcador acumulado. Por ejemplo, si una pareja obtuvo 38 puntos, su puntuación de la mano será 60‑38 = 22, y la diferencia respecto a 30 es 30‑22 = 8 puntos a favor. Si la pareja supera los 30 puntos (es decir, obtiene menos de 30 puntos de la cuenta 60‑puntos), la diferencia se considera positiva y se suman al total acumulado.

En caso de que se haya jugado "sin triunfo", los valores de las cartas se duplican antes de la resta, por lo que el total del mazo pasa a ser 120 puntos.

### Ejemplo completo

Supongamos la siguiente distribución de cartas (las parejas son A‑C y B‑D, donde A es el repartidor):

- **Pareja A‑C**: 
  - A: 10♠, A♥, K♦, Q♣, J♠, 9♥, 8♣, 7♦
  - C: 10♥, A♣, K♠, Q♦, J♥, 9♣, 8♦, 7♠
- **Pareja B‑D** (contraria):
  - B: 10♦, A♠, K♥, Q♠, J♦, 9♠, 8♥, 7♣
  - D: 10♣, A♦, K♣, Q♥, J♣, 9♦, 8♠, 7♥

El repartidor (A) declara **palo de triunfo = oros** (♣). La primera baza la lidera A con **10♠** (no es triunfo). B sigue con **10♦** (no tiene ♠, juega un triunfo ♣ — 10♣). C, obligada a seguir el palo, no posee ♠, pero tiene un triunfo (A♣) y lo juega. D también carece de ♠ y tiene un triunfo (A♦) que juega.

- Baza ganada por **B** con el **10♣**, que es el triunfo más alto (10 > A en la jerarquía de triunfos). Las cartas capturadas son 10♠, 10♦, A♣, A♦.

Puntuación de la baza: 10♠ = 1, 10♦ = 1, A♣ = 5, A♦ = 5 → **12 puntos** para la pareja B‑D.

Se repite el proceso para las siete bazas restantes. Al final, supongamos que la pareja B‑D ha acumulado **38 puntos** y la pareja A‑C **22 puntos**.

Cálculo de la puntuación de la mano:

- Pareja B‑D: 60‑38 = 22 → diferencia respecto a 30 = **8 puntos** a favor de B‑D.
- Pareja A‑C: 60‑22 = 38 → diferencia respecto a 30 = **‑8 puntos** (pierde 8).

Los 8 puntos se suman al marcador acumulado de B‑D. Si el objetivo de la partida es 200 puntos, la partida continuará con nuevas manos.

### Errores comunes y decisiones críticas

1. **Olvidar seguir el palo**: al no jugar una carta del mismo palo cuando está disponible, se infringe la regla obligatoria y se pierde la baza potencialmente.
2. **Descartar cuando se posee triunfo**: la normativa exige jugar un triunfo si no se puede seguir el palo. Descuidar este paso permite al adversario ganar la baza con un triunfo inferior.
3. **Confundir jerarquía de baza con valor en puntos**: un 10 es la carta más alta para ganar la baza, pero solo aporta 1 punto; el As, aunque es segunda en jerarquía, aporta 5 puntos. Subestimar esta diferencia lleva a decisiones de juego subóptimas.
4. **No contabilizar la duplicación en "sin triunfo"**: cuando el repartidor declara "sin triunfo", los valores de todas las cartas se duplican. No aplicar la duplicación genera errores en el cálculo final.

### Convenciones de mesa

- **Anuncio del triunfo**: el repartidor lo declara claramente antes de la primera baza.
- **Comunicación entre compañeros**: no se permite señalizar ni acordar jugadas; la colaboración se basa en la inferencia a partir de las cartas jugadas.
- **Recuento de puntos**: al terminar la mano, cada pareja revisa las cartas ganadas y suma los valores en presencia de todos los jugadores para evitar discrepancias.

### Diferencias regionales principales

- En algunas regiones de Francia se utiliza la denominación *Manille* y se permite declarar "sin triunfo" con la regla de duplicación; en el norte de España la variante conocida como *Malilla* a veces omite la duplicación y mantiene los valores originales.
- Algunas versiones locales modifican la jerarquía de la baza colocando el As por encima del 10; sin embargo, la normativa adoptada aquí sigue la jerarquía 10 > A, tal como se indica en las fuentes citadas.

---

## Cierre

En síntesis, Manille combina una mecánica de seguimiento de palo obligatoria, la preeminencia del triunfo y una valoración de cartas que separa la capacidad de captura de la puntuación. El análisis de la estructura de la mano, la correcta aplicación de la jerarquía y el cálculo riguroso de los puntos son esenciales para lograr la ventaja competitiva requerida por el objetivo de superar los 30 puntos por mano. La comprensión profunda de estos elementos permite al jugador adulto, familiarizado con otros juegos de bazas, integrar Manille sin ambigüedades y respetar las convenciones de mesa establecidas. El recorrido del curso avanza de forma automática hacia el siguiente juego, manteniendo la coherencia metodológica y sin introducir apuestas ni variantes de solitario.
