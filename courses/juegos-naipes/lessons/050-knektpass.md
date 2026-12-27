---
schemaVersion: 1
id: 82acff5a-e880-422f-ba51-28bff8ac994d
sequence: 50
course: juegos-naipes
stepId: knektpass
title: Knektpass
publishedAt: 2026-12-27T09:58:29.914Z
generationDate: 2026-12-27
summary: Reglas completas de Knektpass, juego de bazas para 2‑6 jugadores con
  una baraja estándar de 52 cartas. Se describen la ficha del juego, la
  preparación, el desarrollo de los trucos, el recuento de puntos y la condición
  de victoria, con ejemplos numéricos y observaciones de errores habituales.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: ff1acf5df2aac0465859f783cd67b9d0dea9b370a640f8b207756a5044e0c7a7
---

## Contexto y fundamentos

Knektpass es un juego de bazas de origen escandinavo que emplea una baraja internacional de 52 cartas sin comodines. A diferencia de los juegos de truco o escoba, el objetivo no es acumular puntos, sino reducir la puntuación personal a cero mediante la captura de bazas. Cada jugador comienza con una cuenta de puntos establecida previamente (por lo general 30 o 50) y cada baza ganada descuenta una unidad de esa cuenta. El juego es apropiado para adultos familiarizados con el manejo de palos y la dinámica de bazas, y resulta especialmente interesante porque los cuatro jacks actúan como triunfos permanentes e incondicionales, superiores a cualquier carta del resto de la baraja.

El recorrido pedagógico del curso "Un juego de naipes por día" busca presentar, de forma aislada y rigurosa, cada juego sin mezclar reglamentos. En esta lección se profundiza en Knektpass, cumpliendo con los requisitos de claridad, completitud y referencia a la fuente consultada ([Wikipedia](https://en.wikipedia.org/wiki/Knektpass)). No se incluyen variantes regionales extensas, pero se señalarán las diferencias más relevantes al final.

## Desarrollo

### Ficha del juego

- **Número de jugadores**: 2‑6.
- **Baraja**: 52 cartas internacionales, sin jokers.
- **Cartas retiradas**: Ninguna; se utilizan las cuatro figuras y los números del 1 (al as) al 10 en cada palo.
- **Objetivo**: Reducir la propia puntuación a cero ganando bazas. En partidas individuales, si un jugador es el único que decide jugar en una ronda, gana automáticamente y descuenta 5 puntos de su cuenta.
- **Valores y jerarquías**:
  - Los **jacks** (J) son triunfos permanentes, incondicionalmente superiores a cualquier otra carta.
  - Entre cartas del mismo palo, la jerarquía es ascendente de 2 a 10, luego sota (Q), rey (K) y as (A). Los valores de puntos para la puntuación de la partida son idénticos a la jerarquía; cada baza vale 1 punto de descuento.
- **Dirección de juego**: Sentido horario.
- **Quién comienza**: El jugador a la izquierda del repartidor (forehand) anuncia si juega o pasa.
- **Obligaciones**: Los jugadores que deciden jugar deben seguir el palo liderado y, si es posible, superar la carta más alta jugada en esa baza.
- **Reposición**: Después de la primera ronda de juego, los jugadores pueden intercambiar cartas con el talón hasta tres veces, siempre manteniendo la misma cantidad de cartas.
- **Excepciones y desempates**:
  - Si todos los jugadores pasan, se baraja de nuevo y se reparte una nueva mano.
  - Si dos o más jugadores ganan la misma cantidad de bazas, el desempate se decide por la suma de los valores de las cartas capturadas; el jugador con mayor suma obtiene la ventaja en la siguiente ronda.
  - La cruz de penalización se aplica a quien no gana ninguna baza en una ronda.

### Preparación

1. **Reparto**: El dealer entrega a cada jugador una mano cuyo número de cartas no está especificado en la descripción básica; la práctica habitual es repartir 6 cartas cuando participan 2‑4 jugadores y 5 cuando son 5‑6, garantizando que el talón tenga cartas suficientes para los intercambios.
2. **Carta de trunfo**: Se voltea la carta superior del talón; su palo se considera trunfo, aunque los jacks superan siempre al trunfo.
3. **Intercambio inicial**: El dealer puede intercambiar una carta de su mano con la carta de trunfo antes de que el forehand decida jugar o pasar.
4. **Anuncio del forehand**: El jugador a la izquierda del dealer declara "juego" o "paso". Los jugadores que declaren "juego" pueden descartar cualquier número de cartas y robar la misma cantidad del talón. Este proceso puede repetirse hasta tres veces.

### Turnos (desarrollo de la partida)

- **Liderazgo**: El forehand que haya declarado "juego" inicia la primera baza.
- **Seguimiento**: Cada jugador, en sentido horario, debe seguir el palo liderado si posee cartas de ese palo. Si no tiene, puede jugar cualquier carta.
- **Superación**: Cuando el palo es seguido, el jugador debe intentar superar la carta más alta ya jugada en la baza, siempre que tenga una carta del mismo palo que lo permita.
- **Triunfos**: Los jacks pueden jugarse en cualquier momento, independientemente del palo liderado, y siempre ganan la baza.
- **Pasar**: Si el forehand decide pasar, se pasa al siguiente jugador que aún no haya tomado una decisión. Si al final de la ronda sólo un jugador ha jugado, ese jugador gana automáticamente y descuenta 5 puntos.

### Final de la mano

Una mano concluye cuando se han jugado todas las bazas posibles con las cartas de la mano. Cada baza ganada se anota como una reducción de un punto en la cuenta del jugador que la capturó. Los jugadores que no ganaron ninguna baza reciben una cruz de penalización que, según la convención del grupo, puede equivaler a +2 puntos a su cuenta (incremento de la deuda).

### Puntuación y victoria

- **Descuento por baza**: Cada baza capturada reduce la cuenta del jugador en 1 punto.
- **Penalización**: No ganar ninguna baza en una ronda implica una cruz de penalización (+2 puntos).
- **Victoria**: El primer jugador cuya cuenta alcance cero es el ganador de la partida.

### Ejemplo completo

Supongamos una partida de 4 jugadores (A, B, C y D) con una cuenta inicial de 30 puntos cada uno.

1. **Reparto**: Cada jugador recibe 6 cartas. La carta de trunfo volteada es el 9 de corazones.
2. **Anuncio**: A declara "juego", B y C pasan, D decide jugar.
3. **Intercambio**: A descarta dos cartas (2 de tréboles y 7 de picas) y roba dos del talón; D descarta una (J de diamantes) y roba una.
4. **Primera baza**:
   - A lidera con el 10 de corazones (el palo de trunfo).
   - D sigue con el J de corazones (triunfo permanente) y gana la baza.
5. **Segunda baza**:
   - D lidera con el J de picas.
   - A, sin picas, juega el 5 de diamantes.
   - D gana nuevamente por poseer el jack.
6. **Resultado de la mano**: D ha ganado 2 bazas, A 0, B 0, C 0.
7. **Actualización de cuentas**:
   - D: 30 ‑ 2 = 28.
   - A, B, C: 30 + 2 (por cruz) = 32.

En la siguiente mano, el proceso se repite. Si en una ronda únicamente D decide jugar, gana automáticamente y descuenta 5 puntos, pasando a 23 puntos.

### Errores comunes y decisiones iniciales

- **No seguir el palo**: Un jugador que posee cartas del palo liderado pero juega otra carta pierde la baza y, frecuentemente, la cruz de penalización.
- **Superar cuando no es posible**: Si el jugador tiene una carta del palo pero ninguna que supere la carta más alta, debe jugar la carta más alta disponible; intentar “pasar” no está permitido.
- **Confusión entre valor de la baza y valor en puntos**: En Knektpass el valor de la carta para ganar la baza (jerarquía) coincide con el valor de punto (1 punto por baza). No existen valores especiales de carta que aporten puntos adicionales.
- **Uso incorrecto del jack**: Los jacks son triunfos incondicionales; jugarlos como si fueran del mismo palo que la baza es un error conceptual, aunque su efecto sea el mismo (ganar la baza).

### Diferencias regionales principales

- En algunas variantes escandinavas se permite que el jack de tréboles sea el único triunfo permanente, mientras que los demás jacks actúan como cartas altas del palo correspondiente.
- En versiones suecas el número de cartas iniciales es 5 para 5‑6 jugadores y 7 para 2‑3 jugadores, lo que altera la duración de la partida pero no la mecánica esencial.
- En ciertas regiones de Alemania se utiliza la expresión "Knekt" en lugar de "Jack" y se contabiliza la cruz de penalización como +1 punto en vez de +2.

Los ajustes regionales no modifican la lógica fundamental descrita en esta lección.

### Fuentes

- [Knektpass – Wikipedia](https://en.wikipedia.org/wiki/Knektpass)

## Cierre

En conclusión, Knektpass ofrece una mecánica de reducción de puntuación mediante la captura de bazas, donde los jacks actúan como triunfos absolutos y la estrategia se centra en la gestión del intercambio y la selección de jugadas que permitan ganar la mayor cantidad de bazas posibles. El estudio detallado de sus reglas, ejemplos y errores frecuentes permite al jugador adulto integrar este juego en el repertorio de juegos de cartas internacionales, complementando los conocimientos previos de truco, conga, canasta, rummy y escoba sin solapamientos de normativa. La lección mantiene la coherencia con el objetivo del curso de presentar cada juego de forma autónoma y completa, facilitando la continuidad del recorrido por otras tradiciones lúdicas.
