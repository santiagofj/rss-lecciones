---
schemaVersion: 1
id: 7645dbc8-0bc4-426b-9db5-b6d92db63eb7
sequence: 45
course: juegos-naipes
stepId: beggar-my-neighbour
title: Beggar‑My‑Neighbour
publishedAt: 2026-12-22T09:56:24.312Z
generationDate: 2026-12-22
summary: Reglas completas del juego Beggar‑My‑Neighbour, un juego de captura por
  tributo para 2‑6 jugadores con una baraja estándar. Se describe la ficha del
  juego, la preparación, el desarrollo de los turnos, el mecanismo de tributo,
  el criterio de victoria y los términos esenciales, con ejemplos detallados y
  referencias a fuentes consultadas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 72637524896ef9b5c29e11618993c88af1c85fe922ae002a4a814e80d1d169c1
---

## Por qué ahora

En la actualidad, los juegos de cartas que dependen exclusivamente de la mecánica de captura y tributo ofrecen una experiencia de juego accesible y sin necesidad de conocimientos previos complejos. Beggar‑My‑Neighbour se adapta a cualquier número de jugadores entre dos y seis, permite sesiones rápidas y fomenta la observación de patrones de juego, habilidades valiosas para quien ya domina trucos, canasta, rummy o escoba. Presentarlo ahora, como primera parada del recorrido, brinda una base sólida en la gestión de mazos y la dinámica de “pago de deuda” antes de abordar juegos con puntuación intermedia o combinaciones más elaboradas.

## Explicación y ejemplo

### Ficha del juego
- **Nombre**: Beggar‑My‑Neighbour (también llamado *Bendigo* o *Paga al vecino*).
- **Número de jugadores**: 2 – 6.
- **Baraja**: 52 cartas estándar, sin exclusiones.
- **Cartas retiradas**: ninguna.
- **Objetivo**: obtener todas las cartas del mazo; el último jugador con cartas es el vencedor.
- **Valores y jerarquía**: As > Rey > Reina > Jota > 10 > 9 > 8 > 7 > 6 > 5 > 4 > 3 > 2. La jerarquía sólo influye para determinar si una carta es figura (J, Q, K, A) y, por tanto, inicia un tributo.
- **Dirección de juego**: sentido horario.
- **Quién comienza**: el jugador a la izquierda del repartidor.
- **Obligaciones**: pagar tributo cuando corresponde; colocar cartas bajo el propio montón al ganar el pozo.
- **Reposición**: cuando un jugador se queda sin cartas en su montón, debe esperar a que reciba cartas en el pozo; si nunca recibe, queda eliminado.
- **Excepciones y desempates**: no existen reglas de desempate específicas; el juego continúa hasta que un jugador posee todo el mazo.

### Preparación
1. Barajar la baraja completa.
2. Repartir todas las cartas lo más uniformemente posible entre los participantes. Cada jugador coloca su montón boca abajo sin mirar.
3. El repartidor no juega en la primera ronda; el jugador a su izquierda inicia.

### Turnos
- En su turno, el jugador voltea la carta superior de su montón y la coloca boca arriba en el *pozo central*.
- Si la carta es numérica (2‑10), el turno pasa al siguiente jugador sin más acciones.
- Si la carta es una figura (J, Q, K, A), se activa un **tributo**.

### Tributo y captura
1. El siguiente jugador debe pagar un número de cartas determinado por la figura:
   - Jota → 1 carta
   - Reina → 2 cartas
   - Rey → 3 cartas
   - As → 4 cartas
2. El jugador paga entregando esas cartas una a una, volteándolas sobre el pozo.
3. Si alguna de esas cartas es también una figura, el tributo se **interrumpe** y la obligación pasa al siguiente jugador, quien ahora debe pagar según la nueva figura.
4. Cuando se paga el tributo completo sin que aparezca otra figura, el jugador que jugó la última figura **recoge** todo el pozo, lo voltea y lo coloca bajo su propio montón, sin mezclar.
5. El juego continúa con el jugador que recogió el pozo iniciando el siguiente turno.

### Final de la partida
El juego prosigue hasta que un solo jugador controla todas las 52 cartas. En ese momento, se declara ganador. No se lleva registro de puntuación intermedia; la victoria es absoluta.

### Puntuación y victoria
- No existen puntos parciales. La única métrica relevante es la cantidad de cartas que posee cada jugador en cada momento.
- Cuando un jugador se queda sin cartas, queda fuera del juego a menos que recupere cartas al ganar un pozo mientras otro jugador está pagando un tributo.

### Términos clave
- **Figura**: carta que activa un tributo (J, Q, K, A).
- **Tributo**: número de cartas que el siguiente jugador debe pagar.\n- **Pozo**: montón central donde se acumulan las cartas jugadas.
- **Captura**: acción de recoger el pozo después de haber pagado un tributo sin que aparezca otra figura.

### Ejemplo completo
Supongamos una partida de cuatro jugadores (A, B, C, D) y la siguiente secuencia de turnos:
1. **A** voltea un 7 → pozo: 7 (numérica). Turno pasa a B.
2. **B** voltea una Reina → pozo: 7, Q (figura). Ahora C debe pagar 2 cartas.
3. **C** paga la primera carta: 5 (numérica). Pozo: 7, Q, 5.
4. **C** paga la segunda carta: Jota (figura). Como aparece una figura, el tributo se interrumpe y la obligación pasa a D, que ahora debe pagar **1** carta (por la J).
5. **D** paga una carta: 9 (numérica). Pozo: 7, Q, 5, J, 9. Como el tributo se completó sin nuevas figuras, **C** (quien jugó la última figura, la J) recoge todo el pozo y lo coloca bajo su montón.
6. El siguiente turno lo inicia **C**, quien voltea la carta superior de su montón.

Este ciclo se repite hasta que un jugador aglutina todas las cartas. El ejemplo muestra cómo la aparición de una nueva figura revierte la responsabilidad del tributo y cómo la captura beneficia al último jugador que jugó una figura.

**Fuentes**
- [Card Rules Plus – Beggar‑My‑Neighbour](https://cardrulesplus.com/games/beggar-my-neighbor)
- [Paired Games – Beggar‑My‑Neighbour](https://paired.games/games/beggar-my-neighbour)

## Práctica

**Objetivo de la práctica**: reproducir una partida completa de Beggar‑My‑Neighbour usando un mazo real y observar el flujo del tributo, la captura y la eventual eliminación de jugadores.

**Materiales**
- Una baraja de 52 cartas sin jokers.
- Un espacio plano para colocar el pozo central.
- Papel y lápiz opcional para anotar la cantidad de cartas que posee cada jugador después de cada captura.

**Pasos**
1. Baraja el mazo y repártelo entre **tres** jugadores, asegurándote de que la distribución sea lo más equitativa posible (por ejemplo, 17‑17‑18 cartas).
2. Designa al jugador a la izquierda del repartidor como iniciador.
3. Sigue la mecánica descrita en la sección de *Explicación*: voltea cartas, paga tributos y captura el pozo cuando corresponda.
4. Cada vez que un jugador recoge el pozo, cuenta cuántas cartas tiene ahora y anótalo. Esta observación ayuda a visualizar el avance de la partida.
5. Cuando un jugador se quede sin cartas, no lo elimines de inmediato; permite que siga participando mientras paga tributos. Solo considera eliminado al jugador que no recibe cartas después de completar un tributo.
6. Continúa hasta que un solo participante posea todas las 52 cartas.

**Puntos de atención**
- No mezcles el pozo antes de colocarlo bajo el montón del ganador; el orden de las cartas importa porque determina el orden de aparición futura.
- Si al pagar un tributo el mazo de un jugador se agota, ese jugador debe esperar a que gane un pozo para volver a jugar.
- Observa cómo la posición del jugador que inicia el tributo influye en la probabilidad de ganar el pozo; en partidas largas, el jugador que suele iniciar tributos tiende a perder más cartas.

**Reflexión final**
Al terminar, revisa tu registro y verifica que el número total de cartas siempre haya sido 52. Identifica los momentos críticos en los que un tributo cambió de manos y analiza si alguna decisión (por ejemplo, el orden de las cartas bajo el montón) pudo haber alterado el resultado. Esta autocrítica fortalecerá la comprensión del flujo del juego y preparará al alumno para juegos con mecánicas de captura más complejas.

## Comprobaciones

1. ¿Qué figura obliga a pagar cuatro cartas como tributo?
Respuesta: El As.
2. Si durante el pago de un tributo de tres cartas aparece una Reina, ¿cuántas cartas debe pagar el siguiente jugador?
Respuesta: Dos cartas, porque la Reina es la nueva figura que determina el tributo.

## Cierre

Con la práctica de Beggar‑My‑Neighbour el alumno consolida la gestión del mazo y la dinámica de tributo. El próximo paso presentará un juego de captura por secuencias, ampliando la comprensión de la estrategia en la disposición de cartas. Se mantendrá la estructura sin introducir variaciones externas.
