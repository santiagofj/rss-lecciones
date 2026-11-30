---
schemaVersion: 1
id: 98898ee8-d40c-422d-813d-24228fb4c5a2
sequence: 23
course: juegos-naipes
stepId: go-fish
title: Go Fish
publishedAt: 2026-11-30T13:13:14.282Z
generationDate: 2026-11-30
summary: Go Fish es un juego de preguntas y captura de libros para 2‑4 jugadores
  que se juega con una baraja estándar de 52 cartas. El objetivo es reunir la
  mayor cantidad de libros de cuatro cartas del mismo rango antes de que se
  agote la baraja o la mano de algún participante.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 0a2a200c266caa7df8bdde338c77e1ad92ce66c2ccbd3e8b15f26f3fefc5b3c1
---

## Por qué ahora

Después de haber trabajado juegos de captura como Truco y Escoba, el alumno ya domina conceptos como bazas y jerarquías de cartas. Go Fish introduce la mecánica de preguntar directamente al rival por un rango, lo que refuerza la lectura de la mano contraria y la gestión de información oculta. Además, el juego se adapta a grupos pequeños y a situaciones en las que no se dispone de un número amplio de participantes, lo que lo hace útil para reuniones familiares o encuentros casuales. Aprenderlo ahora permite ampliar el repertorio sin requerir equipamiento especial y prepara al alumno para transitar sin problemas a juegos de intercambio más complejos.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 2 – 4
- **Baraja:** Baraja española o francesa de 52 cartas, sin retirar ninguna.
- **Objetivo:** Coleccionar la mayor cantidad de libros (conjunto de las cuatro cartas del mismo rango).
- **Valor de las cartas:** Sólo el rango importa; los palos son irrelevantes para la captura.
- **Dirección de juego:** En sentido horario.
- **Quién comienza:** El jugador a la izquierda del repartidor.

### Preparación
1. Se baraja la baraja completa.
2. Se reparten 7 cartas a cada jugador cuando participan 2 – 3 jugadores o 5 cartas cuando son 4.
3. Las cartas restantes forman el "estanque" (pond) boca abajo.
4. Cada jugador revisa su mano y, si posee ya un libro completo, lo coloca frente a él antes de iniciar.

### Turnos
1. El jugador activo elige a otro participante y nombra un rango (por ejemplo, "¿Tienes tres?").
2. **Respuesta afirmativa:** El jugador preguntado entrega todas las cartas del rango solicitado. El solicitante conserva esas cartas, forma posibles libros y **continúa su turno**.
3. **Respuesta negativa:** El jugador preguntado dice "Go fish". El solicitante toma la carta superior del estanque.
   - Si la carta extraída pertenece al rango pedido, el jugador la muestra, la conserva y **vuelve a jugar**.
   - En caso contrario, la carta se incorpora a su mano y el turno pasa al siguiente jugador.
4. Cada vez que un jugador completa un libro, lo coloca visible y anota un punto.

### Final de mano
El juego termina cuando se cumplen dos condiciones simultáneas:
- Un jugador se queda sin cartas en la mano, **o**
- El estanque se agota.
En cualquiera de los casos, se contabilizan los libros restantes que cada participante haya formado.

### Puntuación y victoria
- Cada libro vale **un punto**.
- El jugador con más puntos al concluir la partida es el ganador.
- En caso de empate, se considera empate; no hay desempate obligatorio, aunque pueden acordarse criterios como mayor número de libros de rangos altos.

### Términos clave
- **Libro:** Conjunto de las cuatro cartas del mismo rango.
- **Estanque (pond):** Montón de cartas sin repartir que sirve para “pescar”.
- **Pedir:** Acción de solicitar a otro jugador un rango concreto.
- **Go fish:** Respuesta estándar que indica que el jugador no posee el rango solicitado.

### Ejemplo práctico
Supongamos una partida de **3 jugadores** (Ana, Bruno y Carla) con 7 cartas cada uno.

1. **Manos iniciales (resumen):**
   - Ana: 2♥ 2♠ 5♣ 7♦ J♣ Q♠ K♥
   - Bruno: 2♦ 3♥ 4♣ 5♥ 9♠ J♦ A♣
   - Carla: 2♣ 3♦ 6♥ 7♠ 8♣ Q♥ K♣
2. **Primer turno – Ana:** pide "¿Tienes dos?" a Bruno.
   - Bruno tiene 2♦, lo entrega.
   - Ana ahora posee 2♥ 2♠ 2♦ 5♣ 7♦ J♣ Q♠ K♥ (8 cartas). Forma **un libro** de doses y lo coloca visible, anotando 1 punto. Su turno continúa.
3. **Ana sigue:** pregunta a Carla "¿Tienes siete?".
   - Carla tiene 7♠, lo entrega.
   - Ana recoge 7♠, tiene 7♦ 7♠ 5♣ J♣ Q♠ K♥ (6 cartas). No completa libro, pero sigue jugando.
4. **Ana vuelve a preguntar a Bruno "¿Tienes rey?"**
   - Bruno no tiene rey → dice "Go fish".
   - Ana saca la carta superior del estanque, resulta ser 9♥ (no es rey). La incorpora y el turno pasa a Bruno.
5. **Continuación:** Bruno repite proceso, etc.

Al final de la partida, supongamos que los libros formados son:
- Ana: 3 libros (2, 7 y Q)
- Bruno: 2 libros (5 y J)
- Carla: 2 libros (K y 8)
Ana gana con 3 puntos.

Este ejemplo muestra cómo la información se actualiza después de cada intercambio y cómo la posibilidad de volver a jugar tras una captura o una pesca exitosa acelera la partida.

**Fuentes**: [World of Card Games – Go Fish](https://worldofcardgames.com/go-fish) | [YouTube – Go Fish tutorial](https://www.youtube.com/watch?v=hRpXLSMdve0) | [Revize PDF – Go Fish rules](https://cms5.revize.com/revize/chemungcounty/go%20fish%20card%20game%20pdf.pdf)

## Práctica

1. Baraja una baraja completa y reparte 7 cartas a cada uno de tres jugadores ficticios (puedes usar papel y lápiz para anotar cada mano). 2. Elige al azar una carta de tu propia mano y anótala como "rango pedido". 3. Simula el turno de un jugador que pregunta a otro por ese rango: verifica si el jugador preguntado tiene alguna carta del rango y registra la transferencia o, en su defecto, la acción de "Go fish" tomando la carta superior del estanque. 4. Repite el proceso hasta que se forme al menos un libro y anótalo. 5. Al concluir, cuenta cuántos libros has formado y compáralos con los de los demás jugadores ficticios. Este ejercicio permite practicar la mecánica de pregunta‑respuesta y la gestión de la mano sin necesidad de un oponente real.

## Comprobaciones

1. En una partida de 4 jugadores, ¿cuántas cartas se reparten a cada jugador al iniciar?
Respuesta: Cada jugador recibe 5 cartas.
2. Si un jugador pide "séis" y el jugador consultado tiene dos cartas de ese rango, ¿qué ocurre después de la entrega?
Respuesta: El jugador que pidió recibe las dos cartas, forma posibles libros y mantiene su turno.

## Cierre

Con Go Fish se consolida la habilidad de gestionar información oculta y de planificar preguntas estratégicas. El próximo paso introducirá un juego de captura por igualdad que difiere de la suma de valores, ampliando la comprensión de los conceptos de baza y triunfo.
