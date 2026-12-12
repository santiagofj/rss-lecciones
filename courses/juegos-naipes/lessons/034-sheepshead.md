---
schemaVersion: 1
id: f3ea82fe-c029-47c5-b482-f7c791555545
sequence: 34
course: juegos-naipes
stepId: sheepshead
title: Sheepshead (Schafkopf)
publishedAt: 2026-12-12T17:52:18.131Z
generationDate: 2026-12-11
summary: Juego de bazas por equipos con una baraja alemana de 32 cartas, donde
  el objetivo es capturar al menos 61 puntos de los 120 disponibles en la mano.
  Se juega con cinco jugadores, un picker que toma el blind y designa a su
  compañero mediante un dado, y cuatro defensores. El orden de triunfo, la
  obligación de seguir palo y la forma de contar los puntos definen la
  estrategia del juego.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 3c6ec6900b05c33b166365228309419b8ed7709781037305358a9cb412487cc4
---

## Por qué ahora

Sheepshead es uno de los juegos de bazas más influyentes de la tradición alemana y ha inspirado variantes en varios países europeos. Conocerlo permite ampliar el repertorio de juegos de mesa sin recurrir a cartas estándar ni a juegos de casino, lo que resulta útil para grupos que buscan experiencias estratégicas distintas. Además, el mecanismo de “picker” y compañero oculto introduce dinámicas de información parcial que contrastan con los juegos de parejas ya conocidos por el alumno, como el truco o la Escoba. Aprender Sheepshead ahora brinda una base sólida para entender otros juegos de bazas alemanes que aparecerán en pasos posteriores del curso.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 5 (un picker y cuatro defensores).
- **Baraja:** Alemana de 32 cartas (7, 8, 9, 10, J, Q, K, A de cada palo).
- **Cartas retiradas:** Ninguna, salvo el "blind" de 2 cartas que se coloca boca abajo.
- **Objetivo:** El equipo picker + compañero debe capturar ≥ 61 puntos; los defensores ganan con < 61.
- **Valores de las cartas:** A = 11, 10 = 10, K = 4, Q = 3, J = 2, 9 = 0, 8 = 0, 7 = 0.
- **Jerarquía de triunfo:** Todas las reinas (Q) > todas las jotas (J) > diamantes (♦) como triunfo permanente.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador a la izquierda del que tomó el blind lidera la primera baza.
- **Obligaciones:** Seguir el palo liderado si se posee; si no, jugar un triunfo si se tiene; si tampoco, descartar cualquier carta.
- **Reposición:** No hay reposición durante la mano.
- **Excepciones:** El picker puede decidir no coger el blind; en ese caso, el juego procede sin compañero designado y los cuatro jugadores restantes forman dos equipos fijos.
- **Desempates:** Si ambos equipos suman 60 puntos, se considera empate y la mano se repite sin cambiar la posición del repartidor.

### Preparación
1. El repartidor baraja y reparte 6 cartas a cada jugador (30 cartas en total).
2. Se colocan las 2 cartas restantes boca abajo formando el "blind".
3. Cada jugador mira sus cartas. El jugador a la izquierda del repartidor tiene la primera opción para coger el blind.
4. Si decide "pick", toma las dos cartas del blind, elige cualquier par de cartas de su mano y las descarta boca abajo. Luego lanza un dado de seis caras; el número resultante indica, en sentido horario, quién será su compañero oculto.
5. Si nadie coge el blind, se juega una partida sin picker; los cuatro jugadores forman dos parejas fijas y la partida sigue las reglas de juego sin compañero oculto.

### Turnos (bazas)
- El jugador a la izquierda del picker lidera la primera baza. Cada baza se juega con una carta por jugador en sentido horario.
- **Regla de seguir palo:** Si un jugador posee una carta del palo liderado, debe jugar una de ellas.
- **Regla de triunfo:** Si no tiene el palo liderado pero posee un triunfo (Q, J o ♦), debe jugar un triunfo.
- **Descartar:** Si no tiene ni el palo liderado ni un triunfo, puede descartar cualquier carta.
- La baza la gana la carta de mayor rango del palo liderado, salvo que se juegue un triunfo; entonces gana el triunfo de mayor rango (Q > J > ♦) según el orden especificado.
- El ganador de la baza recoge las cartas y lidera la siguiente.

### Final de mano y puntuación
- Tras 10 bazas (cada jugador habrá jugado sus 6 cartas, 2 quedan en el blind), se cuentan los puntos de las cartas ganadas por cada equipo.
- **Cálculo de puntos:** Se suman los valores de todas las cartas del equipo. El total de puntos en la baraja es 120.
- **Victoria:** Si el picker + compañero alcanzan ≥ 61 puntos, ganan la mano y reciben 1 punto de juego; los defensores pierden. Si suman < 61, los defensores ganan y reciben 2 puntos de juego (doble puntuación).

### Ejemplo de partida
Supongamos que el jugador C es el picker y, tras lanzar el dado, el jugador E queda como compañero. Las cartas ganadas al final son:
- **Picker‑compañero:** A♦ (11), 10♦ (10), Q♣ (3), J♥ (2), 9♠ (0), 8♥ (0) → 26 puntos.
- **Defensores:** A♣ (11), 10♣ (10), K♠ (4), Q♥ (3), J♣ (2), 7♦ (0) → 30 puntos.
- **Resto de bazas:** Otros puntos distribuidos entre los equipos completan 120.
En este caso, los defensores suman 64 puntos, superando los 61 requeridos; por lo tanto, los defensores ganan y obtienen 2 puntos de juego.

### Términos clave
- **Triunfo:** Carta que supera a cualquier carta del palo liderado. En Sheepshead, todas las Q, luego todas las J y, por último, los diamantes actúan como triunfos.
- **Baza:** Conjunto de una carta jugada por cada participante en una ronda.
- **Blind:** Las dos cartas boca abajo que el picker puede tomar.
- **Picker:** Jugador que decide tomar el blind y designar a un compañero oculto.
- **Compañero oculto:** Jugador asignado por el dado; su identidad se revela sólo al picker.

### Fuentes
- [Sheepshead Rules – Thespiel](https://www.thespiel.net/files/sheepshead.pdf)
- [Pagat – Sheepshead](https://www.pagat.com/schafkopf/shep.html)
- [Cool Old Games – Sheepshead](https://www.coololdgames.com/card-games/trick-taking/sheepshead)

### Diferencias regionales principales
En Baviera y en el suroeste de Alemania el juego se conoce como "Schafkopf" y se juegan variantes con 4 jugadores y sin blind. En el norte de Alemania la versión de 5 jugadores con blind y dado es la más extendida. En algunas regiones de los Países Bajos se utiliza la baraja francesa y el palo de corazones como triunfo permanente en lugar de los diamantes.

## Práctica

**Objetivo de la práctica**
Recrear la fase de "pick" y el reparto de bazas utilizando una baraja de 32 cartas (puede improvisarse con una baraja estándar retirando los 2‑6). La actividad se realiza sin compañeros reales; el alumno jugará contra sí mismo, anotando cada movimiento en una hoja.

**Pasos**
1. Barajar y repartir 6 cartas a cinco posiciones marcadas en la mesa (A, B, C, D, E). Dejar dos cartas boca abajo en el centro (blind).
2. Seleccionar la posición que actuará como picker (por ejemplo, C). Tomar las dos cartas del blind, mezclar con la mano y descartar dos cartas cualquiera boca abajo.
3. Lanzar un dado y contar en sentido horario a partir del picker para determinar el compañero oculto. Anotar la posición del compañero.
4. Simular la primera baza: elegir una carta para liderar (por ejemplo, el 10 de tréboles) y, siguiendo las reglas de obligación de seguir palo y de triunfo, registrar la carta que cada posición jugaría. Repetir el proceso para al menos tres bazas consecutivas.
5. Al finalizar las bazas simuladas, sumar los valores de las cartas ganadas por el equipo picker‑compañero y por los defensores. Verificar si el total supera 61 puntos.
6. Reflexionar sobre las decisiones tomadas: ¿Se respetó la obligación de seguir palo? ¿Se emplearon triunfos de forma óptima? ¿El dado asignó un compañero que favoreció al picker?

**Resultado esperado**
El alumno debe producir una tabla con las cartas jugadas, identificar al ganador de cada baza y calcular los puntos obtenidos por cada equipo. Esta evidencia mostrará la comprensión de la mecánica de reparto, la designación de compañero y la contabilización de puntos.

## Comprobaciones

1. En Sheepshead, ¿qué cartas forman el conjunto de triunfos y cuál es su orden de rango?
Respuesta: Todas las reinas (Q) son los triunfos más altos, seguidas por todas las jotas (J), y finalmente los diamantes (♦) que actúan como triunfo permanente.
2. Si el picker y su compañero suman 58 puntos en una mano, ¿quién gana la partida y cuántos puntos de juego recibe cada equipo?
Respuesta: Los defensores ganan la partida y reciben 2 puntos de juego; el equipo picker‑compañero no recibe puntos.

## Cierre

Esta lección ha cubierto todas las reglas necesarias para jugar una mano completa de Sheepshead, incluida la fase de pick, la dinámica de los triunfos y el cálculo de la puntuación. En la siguiente entrega se presentará un juego de bazas de origen francés que emplea una baraja de 32 cartas y un sistema de contrato diferente. Mantenga la práctica de los conceptos aprendidos y prepárese para comparar las mecánicas de equipo y triunfo en el nuevo juego.
