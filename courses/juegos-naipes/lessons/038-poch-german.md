---
schemaVersion: 1
id: e097a7a8-2ebb-43e1-9a8b-f5851fc1d097
sequence: 38
course: juegos-naipes
stepId: poch-german
title: Poch (German Pochen)
publishedAt: 2026-12-15T22:48:23.576Z
generationDate: 2026-12-15
summary: Poch es un juego de mesa de origen alemán que combina tres fases
  distintas – meld, póker y shedding – y utiliza una baraja francesa completa.
  El objetivo es ganar la mayor cantidad de fichas al obtener combinaciones de
  cartas y al descartar todas las cartas antes que los oponentes. Se juega entre
  dos y seis jugadores, aunque la variante clásica emplea cuatro. Cada partida
  se desarrolla en rondas estructuradas, lo que permite practicar tanto la
  valoración de manos como la gestión de recursos en tiempo real.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 00cee6754a330ec58089500ad14861eb61b8025018869378e25f7baae2f84d57
---

## Por qué ahora

El juego de Poch combina mecánicas de meld, póker y descarte, ofreciendo una experiencia completa en una sola partida. Después de haber estudiado juegos de bazas como el Tarot, es conveniente introducir ahora un juego que integra apuestas de fichas y decisiones estratégicas en tres fases distintas. Esta integración refuerza la comprensión de la jerarquía de manos y del valor del triunfo, mientras que la fase de shedding obliga al jugador a planificar la gestión de su mano. Además, Poch utiliza una baraja estándar, lo que facilita su puesta en marcha en cualquier entorno y permite al alumno aplicar conocimientos previos sin necesidad de componentes adicionales. La variedad de fases mantiene el interés y favorece la transferencia de habilidades a otros juegos de naipes con estructuras múltiples.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores**: 2‑6 (versión clásica = 4).
- **Baraja**: 52 cartas francesas sin exclusiones.
- **Cartas retiradas**: ninguna.
- **Objetivo**: obtener la mayor cantidad de fichas al ganar rondas de meld, póker y shedding.
- **Valores y jerarquías**: en la fase de meld se consideran sólo los valores del palo de pago (As, Rey, Reina, Jota y Diez). En la fase de póker se aplican las combinaciones tradicionales – pareja, doble pareja, trío, escalera, color, full, póker, escalera de color – con el orden de mayor a menor según la jerarquía estándar. En shedding el valor de la carta solo determina la posibilidad de seguir el palo, no el puntaje.
- **Dirección de juego**: sentido horario.
- **Quién comienza**: el repartidor (dealer) reparte y la carta volteada del mazo determina el palo de pago; el jugador a su izquierda inicia la fase de meld.
- **Obligaciones**: en meld, cada jugador revela cartas del palo de pago que posea; en póker, se realiza una ronda de apuestas de fichas; en shedding, el jugador debe seguir el palo jugado si posee alguna carta del mismo, de lo contrario puede descartar cualquier carta.
- **Reposición**: no hay robar cartas durante la partida; la mano se mantiene constante hasta la fase de shedding.
- **Excepciones y desempates**: si dos o más jugadores obtienen la misma combinación en póker, el desempate se decide por el valor de la carta más alta de la combinación (As > Rey > … > 2). En shedding, el desempate se resuelve por la prioridad del palo de pago (palo de pago > resto) cuando dos jugadores se quedan sin cartas simultáneamente.
- **Términos**: *palo* es el conjunto de cartas de un mismo símbolo (corazones, diamantes, tréboles, picas). *Baza* es el conjunto de cartas jugadas en una ronda de shedding; la carta más alta del palo liderado gana la baza, salvo que se juegue un triunfo. *Triunfo* es el palo de pago designado al inicio; cualquier carta de ese palo supera a cualquier carta de otro palo, independientemente de su rango numérico.

### Preparación
1. Se baraja la baraja completa y se reparte cinco cartas a cada jugador, una a una, en sentido horario.
2. Se coloca la carta superior del mazo restante boca arriba; su palo se convierte en el **palo de pago** (triunfo) y define los botes de meld.
3. Se dejan a mano los **botes**: As, Rey, Reina, Jota, Diez y Matrimonio (Rey + Reina del mismo palo). Cada bote contiene una ficha de valor acordado (por ejemplo, una ficha de 1 punto).

### Fase 1 – Meld (reclamo de botes)
- Cada jugador, empezando por el que está a la izquierda del dealer, mira su mano y revela cualquier carta que pertenezca al palo de pago.
- Por cada carta revelada, el jugador recoge el bote correspondiente. Si tiene tanto el Rey como la Reina del palo de pago, también recoge el bote de Matrimonio.
- Las cartas reveladas permanecen visibles durante el resto de la partida.

### Fase 2 – Póker (apuesta y comparación)
1. Se abre una ronda de apuestas; cada jugador coloca una cantidad de fichas en el **pozo** según su confianza en la fuerza de su mano.
2. Tras la apuesta, los jugadores muestran sus manos completas. Se evalúan según la jerarquía de póker estándar.
3. El jugador con la mejor combinación gana todas las fichas del pozo y, adicionalmente, recibe una ficha extra por cada bote de meld que haya reclamado previamente.

### Fase 3 – Shedding (descarte)
- El jugador a la izquierda del dealer inicia la primera baza jugando cualquier carta.
- Los demás deben seguir el palo liderado si disponen de él; si no, pueden descartar cualquier carta.
- La carta más alta del palo liderado gana la baza; si se juega una carta del palo de pago, ésta gana sobre cualquier carta del palo liderado.
- El ganador de la baza inicia la siguiente ronda.
- El proceso se repite hasta que un jugador se queda sin cartas.

### Final de mano, puntuación y victoria
- El jugador que primero quede sin cartas en la fase de shedding se declara **ganador de la mano**.
- Ese jugador recoge todos los botes que aún permanecen sin ser reclamados y suma las fichas obtenidas en la fase de póker.
- Los demás jugadores conservan sus fichas y pueden participar en la siguiente mano, que comienza con una nueva distribución y un nuevo palo de pago.
- La partida completa finaliza cuando un jugador alcanza una cantidad preestablecida de fichas (por ejemplo, 20 fichas) o cuando se acuerda un número fijo de manos.

### Ejemplo legal completo
Supongamos una partida de 4 jugadores (A, B, C, D). El dealer reparte y la carta volteada es **10 de tréboles**, por lo que **trébol** es el palo de pago.

1. **Meld**
   - A tiene Rey de tréboles y Reina de tréboles → reclama los botes *Rey*, *Reina* y *Matrimonio* (3 fichas).
   - B tiene As de tréboles → reclama el bote *As* (1 ficha).
   - C no posee cartas de tréboles → no reclama.
   - D tiene Jota de tréboles → reclama el bote *Jota* (1 ficha).
2. **Póker**
   - Cada jugador coloca 1 ficha en el pozo (4 fichas en total).
   - Las manos son:
     - A: pareja de Reyes.
     - B: trío de 7.
     - C: escalera de 5‑6‑7‑8‑9 de corazones.
     - D: color de picas.
   - La escalera de C es la mano más alta; C gana el pozo (4 fichas) y también recibe las 5 fichas que obtuvo en la fase de meld (3 de A + 1 de B + 1 de D) como bonificación adicional.
3. **Shedding**
   - A inicia jugando **9 de tréboles** (palo de pago).
   - B sigue con **Rey de corazones** (no puede seguir trébol, descarta).
   - C sigue con **10 de tréboles** (triunfo, supera al 9).
   - D sigue con **2 de diamantes**.
   - C gana la baza y lidera la siguiente ronda.
   - El juego continúa hasta que D se queda sin cartas después de la quinta baza.
4. **Cierre**
   - D, como primer jugador sin cartas, recoge los botes restantes (ninguno quedó sin reclamar) y se declara ganador de la mano.
   - Puntuación final de la mano: D recibe 0 fichas de botes + 0 del pozo, pero mantiene sus fichas previas; C acumuló 9 fichas (4 del pozo + 5 de meld); A y B conservan sus fichas.

Este ejemplo muestra cómo cada fase interactúa y cómo la valoración de manos y la gestión de fichas determinan el ganador.

### Convenciones de mesa
- **Revelar**: mostrar la carta al resto de los jugadores.
- **Reclamar**: tomar el bote asociado a una carta del palo de pago.
- **Pozo**: conjunto de fichas apostadas en la fase de póker.
- **Baza**: conjunto de cartas jugadas en una ronda de shedding.
- **Triunfo**: palo que supera a los demás en la fase de shedding.
- **Matrimonio**: combinación de Rey y Reina del mismo palo de pago.

Estas convenciones se aplican de forma idéntica en todas las partidas de Poch y facilitan la comunicación entre los participantes.

## Práctica

**Tarea práctica – Simulación de una mano completa**
1. Reúne una baraja de 52 cartas y diez fichas de valor idéntico (pueden ser monedas o tapones). Distribuye cinco cartas a cada uno de los cuatro jugadores (puedes hacerlo tú mismo, actuando como los cuatro participantes). 
2. Voltea la carta superior del mazo y declara su palo como *palo de pago*. Anota los botes correspondientes (As, Rey, Reina, Jota, Diez y Matrimonio) y coloca una ficha en cada uno.
3. **Meld**: Revisa cada mano y anota qué fichas reclamarías según las cartas del palo de pago. Registra las fichas obtenidas por cada jugador.
4. **Póker**: Decide una apuesta mínima (por ejemplo, 1 ficha) y coloca esa cantidad en el pozo por jugador. Evalúa las manos completas y determina la mejor combinación siguiendo la jerarquía de póker. Asigna las fichas del pozo al ganador y suma también las fichas de meld que haya ganado.
5. **Shedding**: Simula la fase de descarte siguiendo el orden de juego. Anota cada baza, quién la gana y cuál es la carta ganadora. Continúa hasta que uno de los jugadores se quede sin cartas.
6. **Cierre**: Calcula la puntuación final de la mano: fichas del pozo, fichas de meld y cualquier bono por ser el primero en quedarse sin cartas.
7. Repite el proceso al menos dos veces más, variando el palo de pago y observando cómo cambian las decisiones de meld y la fuerza de las manos de póker.

Al terminar, compara la cantidad total de fichas obtenidas por cada jugador en las tres rondas. Analiza qué decisiones fueron más rentables: reclamar muchos botes de meld, apostar agresivamente en póker o intentar quedarse sin cartas rápidamente en shedding. Esta reflexión consolidará la comprensión de la interacción entre las tres fases de Poch.

Para registrar tus resultados, utiliza una tabla sencilla con columnas *Jugador*, *Fichas de Meld*, *Fichas del Pozo*, *Bono Shedding* y *Total*. La práctica individual permite experimentar sin necesidad de oponentes externos, manteniendo la esencia del juego colectivo.

## Comprobaciones

1. En una partida con 4 jugadores, el palo de pago es **picas**. El jugador X tiene Rey y Reina de picas, y también el As de picas. ¿Cuántas fichas de meld reclama X?
Respuesta: X reclama tres fichas: una por el Rey, una por la Reina y una por el As. Además, al poseer Rey y Reina del mismo palo, reclama también el bote de Matrimonio, sumando una cuarta ficha. Total = 4 fichas.
2. Durante la fase de póker, dos jugadores presentan una escalera de color y una escalera simple, ambas con el mismo rango alto (Rey). ¿Cuál de las dos manos gana el pozo?
Respuesta: La escalera de color gana porque, en la jerarquía de póker, una escalera de color (straight flush) supera a una escalera simple (straight), aun cuando el rango alto sea idéntico.

## Cierre

La práctica de Poch consolida la gestión de fichas, la valoración de manos y la estrategia de descarte. En la siguiente lección se introducirá el juego de **Bauernschnapsen**, que mantiene la mecánica de bazas pero incorpora un sistema de puntos y contratos diferentes, ampliando la comprensión de los juegos de pago.
