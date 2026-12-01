---
schemaVersion: 1
id: 9e628d14-b1b7-4d84-b922-6910c5756c5f
sequence: 24
course: juegos-naipes
stepId: euchre
title: Euchre
publishedAt: 2026-12-01T20:42:50.832Z
generationDate: 2026-12-01
summary: Juego de bazas para cuatro jugadores en parejas, con un mazo reducido
  de 24 cartas y un orden de triunfo que gira en torno a los jotas. El objetivo
  es ganar al menos tres de las cinco bazas de una mano para anotar puntos y
  alcanzar la puntuación meta antes del equipo rival.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: de59bf06876c7bc128196ba58b20d485e728912a82fe0aba956c61a73cef428b
---

## Por qué ahora

Después de haber trabajado juegos de descarte y de captura, el Euchre introduce un esquema de triunfo y jerarquía de cartas que difiere de la mayoría de los juegos de la familia del truco. La mecánica de “ordenar” la carta del volteado y la posibilidad de jugar “solo” añaden decisiones estratégicas que complementan las habilidades ya desarrolladas. Aprender este juego ahora permite al alumno explorar la interacción de alianzas y la gestión de información parcial, conceptos esenciales antes de abordar juegos con rondas más extensas o con mayor número de jugadores.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 4, formados en dos parejas sentadas frente a frente.
- **Baraja:** 24 cartas (9, 10, J, Q, K, A de cada uno de los cuatro palos). Se retiran los valores 2‑8.
- **Cartas retiradas:** Ninguna adicional; el mazo se reduce a 24 cartas.
- **Objetivo:** El equipo que declara triunfo (el "hacedor") debe ganar al menos 3 bazas de las 5 disponibles. Cada mano otorga puntos según el número de bazas conseguidas y si se juega solo.
- **Valores y jerarquía:** En el palo de triunfo, el orden es: *Right Bower* (Jota del palo de triunfo), *Left Bower* (Jota del mismo color que el triunfo), A, K, Q, 10, 9. En los palos no triunfos el orden es A > K > Q > J > 10 > 9.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador a la izquierda del repartidor inicia la primera baza.
- **Obligaciones:** Cada jugador debe seguir el palo liderado si posee alguna carta de ese palo; si no, puede jugar cualquier carta, incluida una de triunfo.
- **Reposición:** Después de cada mano, el reparto pasa al siguiente jugador a la derecha.
- **Excepciones y desempates:** No hay desempates de bazas; la carta más alta según la jerarquía gana. En caso de empate de puntos al final de la partida, se juega una mano adicional.

### Preparación
1. El repartidor baraja y ofrece el mazo al jugador a su derecha para que lo corte.
2. Se reparten 5 cartas a cada jugador en dos lotes (3‑2 o 2‑3, según la variante local). Las cuatro cartas restantes forman el *kitty*; la carta superior del kitty se coloca boca arriba como candidato a triunfo.
3. Se inicia la fase de ordenación. Cada jugador, empezando por el que está a la izquierda del repartidor, puede **ordenar** la carta volteada aceptándola como triunfo. Si lo hace, el repartidor recoge esa carta y descarta una de su mano al kitty, boca abajo. Si todos pasan, se inicia una segunda ronda de llamado de triunfo donde cualquier palo puede ser nombrado o la mano puede ser descartada nuevamente (regla opcional "stick the dealer").

### Turnos y desarrollo de la mano
- El líder de la primera baza juega cualquier carta.
- Los jugadores siguientes deben **seguir palo** si pueden; si no, pueden jugar cualquier carta, incluida una de triunfo.
- La **baza** la gana la carta más alta del palo liderado, a menos que se haya jugado alguna carta de triunfo; en ese caso gana la carta de triunfo más alta.
- El ganador de la baza lidera la siguiente.
- Si un jugador declara **ir solo**, su pareja descarta su mano y no participa en esa mano; el jugador solo sigue las mismas obligaciones de juego.

### Final de mano
Después de jugar las cinco bazas se contabilizan los resultados:
- Si el equipo hacedor gana 3 o 4 bazas, anota 1 punto.
- Si gana las 5 bazas, anota 2 puntos.
- Si el hacedor jugó solo y ganó las 5 bazas, anota 4 puntos.
- Si el hacedor no alcanza 3 bazas, es *euchred*; el equipo defensor anota 2 puntos (o 1 punto cada uno si la partida está empatada 2‑2).
- El juego continúa hasta que un equipo alcance la puntuación objetivo (usualmente 10 puntos, aunque algunas variantes usan 11).

### Ejemplo completo
Supongamos una partida entre los equipos Norte‑Sur (pareja A) y Este‑Oeste (pareja B). El repartidor es el jugador Este.
1. **Reparto y kitty**: Cada jugador recibe 5 cartas. El kitty muestra un 9 de tréboles (candidato a triunfo).
2. **Ordenación**: Norte pasa, Sur pasa, Oeste pasa, Este (repartidor) también pasa. Se inicia la segunda ronda; Norte declara **tréboles** como triunfo.
3. **Jugada inicial**: Sur, como líder, juega el As de corazones (no triunfo). Norte sigue con el K de corazones. Oeste no tiene corazones, juega el J de tréboles (right bower, máximo triunfo). Este juega 10 de tréboles.
   - La baza la gana Oeste por jugar el right bower.
4. **Baza 2**: Oeste lidera con Q de tréboles (segundo triunfo). Norte sigue con 9 de tréboles. Sur, sin tréboles, juega 9 de diamantes. Este juega A de diamantes.
   - Gana Oeste (Q de tréboles).
5. **Baza 3**: Oeste lidera con J de diamantes (left bower, segundo triunfo). Norte juega 10 de diamantes. Sur juega 9 de diamantes. Este, sin diamantes, juega 9 de picas.
   - Gana Oeste (J de diamantes).
6. **Baza 4**: Oeste lidera con A de tréboles (trío de triunfo). Norte, sin tréboles, juega Q de corazones. Sur juega K de picas. Este juega 10 de corazones.
   - Gana Oeste (A de tréboles).
7. **Baza 5**: Oeste lidera con 9 de tréboles (último triunfo). Norte juega 9 de corazones. Sur juega 10 de picas. Este juega K de corazones.
   - Gana Oeste (9 de tréboles).
Resultado: Oeste (equipo hacedor) ganó las 5 bazas. No declararon ir solos, por lo que anotan 2 puntos.

### Puntuación y victoria
- Cada mano aporta entre 0 y 4 puntos.
- El marcador se lleva en una hoja o en la tabla de puntuación del juego.
- Cuando un equipo llega a 10 puntos, la partida finaliza y ese equipo es el ganador.

### Términos clave
- **Bower**: Nombre dado a los jotas cuando actúan como triunfos. *Right bower* es la jota del palo de triunfo; *left bower* es la jota del mismo color que el triunfo.
- **Truco**: En este contexto, la bazas ganadas en una mano.
- **Kitty**: Las cuatro cartas sobrantes después del reparto; una se muestra como candidato a triunfo.
- **Ir solo**: Declaración de un jugador de jugar sin la ayuda de su pareja, aumentando la posible puntuación.

Fuentes consultadas: [World Euchre Federation](https://www.worldeuchrefederation.com/how-to-play-euchre), [Chicago Social](https://chicagosocial.com/euchre-rules), [Wikipedia – Euchre](https://en.wikipedia.org/wiki/Euchre).

### Diferencias regionales principales
- En algunas regiones de Australia se usa la regla "stick the dealer", que obliga al repartidor a declarar triunfo si todos pasan.
- En partes de los Estados Unidos la puntuación objetivo es 11 en vez de 10.
- Algunas variantes permiten que el jugador que ordenó el triunfo descarte la carta más alta de su mano antes de la primera baza.

## Práctica

1. Reúne a tres compañeros o simula a los demás jugadores con una baraja de 24 cartas. Baraja y reparte cinco cartas a cada participante, dejando el kitty visible.
2. Registra cuál es la carta volteada y realiza la ronda de ordenación siguiendo las reglas descritas. Anota quién declara el triunfo y si algún jugador decide ir solo.
3. Juega las cinco bazas respetando la obligación de seguir palo y anotando el ganador de cada baza. Utiliza papel o una hoja de cálculo para marcar las bazas ganadas por cada equipo.
4. Al finalizar la mano, calcula la puntuación según el número de bazas obtenidas y registra el total en un marcador. Repite el proceso al menos tres manos para observar cómo varía la puntuación y cómo la elección del triunfo influye en el resultado.
5. Reflexiona sobre las decisiones críticas: ¿Hubo momentos en que seguir un palo fue desfavorable? ¿Qué impacto tuvo la elección del left bower como triunfo? Documenta tus observaciones para comparar con la teoría.

## Comprobaciones

1. En una mano donde el equipo hacedor gana 4 bazas, ¿cuántos puntos se anotan?
Respuesta: 1 punto.
2. Si el equipo defensor gana 3 bazas y el equipo hacedor solo consigue 2, ¿cuántos puntos recibe el defensor?
Respuesta: 2 puntos.

## Cierre

La práctica de Euchre fortalece la comprensión del orden de triunfo y la coordinación en pareja. En la próxima lección se abordará un juego de captura con valores fijos, ampliando la visión de estrategias de bazas y puntuación sin introducir nuevas mecánicas de ordenación.
