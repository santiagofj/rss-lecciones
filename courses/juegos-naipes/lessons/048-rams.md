---
schemaVersion: 1
id: 6b342653-64eb-4610-9cad-c07b2a7dcd99
sequence: 48
course: juegos-naipes
stepId: rams
title: Rams
publishedAt: 2026-12-26T09:34:43.663Z
generationDate: 2026-12-25
summary: Reglas completas para jugar Rams, juego de bazas y apuestas sin azar,
  para 3‑6 jugadores con baraja de 32 cartas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: e9f85ba17474a00466ef227582c94921120169e5ff7c01427a78b26ec06329e1
---

## Contexto y fundamentos

Rams es un juego de bazas originario del norte de Europa que se difundió en el siglo XIX en círculos sociales de la clase media. Se juega con una baraja francesa de 32 cartas (A K Q J 10 9 8 7) y combina la obligación de seguir el palo con la posibilidad de apostar al número de bazas que se podrán ganar. El objetivo varía según la variante elegida: quedar sin contadores o evitar ser el último con contadores al finalizar la partida. La mecánica exige conocimientos previos de juegos como el truco o la canasta, pero no requiere experiencia en juegos de casino ni solitarios.

El presente documento ofrece la descripción completa del juego tal como se recoge en la fuente consultada y se mantiene fiel a esa variante. No se introducen reglas de otros juegos ni se mezclan variantes. Se incluyen las convenciones de mesa habituales y se puntualizan las diferencias regionales más relevantes sin desarrollar reglamentos alternativos.

## Desarrollo

### Ficha del juego
- **Número de jugadores**: 3‑6.
- **Baraja**: 32 cartas francesas (A K Q J 10 9 8 7) sin comodines.
- **Cartas retiradas**: ninguna.
- **Objetivo**: ser el primer jugador en quedarse sin contadores o, alternativamente, evitar ser el último con contadores al término de la partida.
- **Valores y jerarquía**: en cada palo la jerarquía es A >K >Q >J >10 >9 >8 >7. El as es la carta de mayor valor tanto para ganar la baza como para la puntuación de bazas.
- **Dirección de juego**: en sentido horario.
- **Quién comienza**: el jugador a la izquierda del repartidor (dealer) lidera la primera baza.
- **Obligaciones**: seguir el palo obligatoriamente; si se puede, se debe superar la carta más alta de la baza (Stechzwang). No hay obligación de cortar salvo que no se pueda seguir el palo.
- **Reposición**: sólo en la fase de apuesta el primer jugador que lo desee puede tomar la viuda (mano extra) antes de decidir pasar o jugar.
- **Excepciones**: si ningún jugador decide jugar, la mano se descarta y se reparte una nueva.
- **Desempates**: en caso de que dos jugadores ganen la misma cantidad de bazas y tengan el mismo número de contadores, el desempate se resuelve por la carta más alta obtenida en la última baza ganada.

### Preparación
1. El dealer baraja la baraja completa y reparte cinco cartas a cada jugador en dos lotes (primer lote de tres cartas, segundo lote de dos).
2. Se voltea la siguiente carta y la coloca boca arriba como **trunfo**; el resto de la baraja forma la **mano extra** o *viuda*, colocada boca abajo.
3. El dealer tiene la opción de tomar la carta de trunfo y, a cambio, descartar una carta de su mano que no desea conservar. La carta descartada se coloca bajo la viuda sin ser revelada.

### Turno de apuesta
1. Comenzando por el jugador a la izquierda del dealer, cada participante decide entre **pasar** (descartar su mano y no participar en la mano) o **jugar** (comprometerse a ganar al menos una baza). La decisión se anuncia en voz alta.
2. El primer jugador que lo desee puede tomar la viuda antes de anunciar su decisión. Al tomarla, incorpora esas cinco cartas a su mano y descarta cinco cartas de su elección, manteniendo siempre cinco cartas en mano.
3. Al menos dos jugadores deben permanecer activos; de lo contrario, se vuelve a barajar y repartir.

### Desarrollo de la mano
1. El jugador a la izquierda del dealer lidera la primera baza. Cada jugador debe seguir el palo que se haya jugado si posee una carta de ese palo.
2. **Stechzwang** obliga a superar la carta más alta de la baza cuando sea posible. Por ejemplo, si la baza está liderada con un 9 de corazones y otro jugador posee el J de corazones, debe jugar esa carta; si no posee una carta superior, debe jugar la carta más baja del mismo palo.
3. Si un jugador no posee cartas del palo liderado, puede cortar con una carta de trunfo. No existe obligación de cortar; sin embargo, cortar suele ser la estrategia óptima para ganar la baza.
4. La baza la gana la carta de mayor jerarquía del palo liderado, o la carta de trunfo más alta si se ha cortado.
5. El ganador de la baza recoge las cartas y lidera la siguiente baza.

### Final de mano y puntuación
- Cada baza ganada otorga **un contador** al jugador que la ganó.
- Los jugadores que **no ganen ninguna baza** en la mano reciben **cinco contadores** adicionales como penalización.
- Los contadores se colocan frente a cada jugador y se utilizan para medir la proximidad a la victoria o a la derrota según la variante elegida.

### Condiciones de victoria
- **Variante de eliminación**: el primer jugador que reduzca su número de contadores a cero se declara ganador de la partida.
- **Variante de supervivencia**: la partida finaliza cuando todos los jugadores, salvo uno, han agotado sus contadores; el último con contadores es el perdedor.

### Ejemplo completo
Supongamos una partida de **5 jugadores** (A, B, C, D, E) con la siguiente distribución inicial de contadores: A = 15, B = 15, C = 15, D = 15, E = 15.

1. **Reparto**: cada jugador recibe 5 cartas; la carta de trunfo resultó ser el 9 de picas.
2. **Apuesta**: A pasa, B decide jugar, C pasa, D toma la viuda y descarta 5 cartas, E juega.
3. **Primera baza**: D lidera con el 7 de corazones. B sigue con el 8 de corazones (obligado a superar), E sigue con el J de corazones (supera nuevamente). No hay trunfo jugado; la baza la gana E con el J de corazones.
4. **Segunda baza**: E lidera con el K de diamantes. D tiene el 10 de diamantes y lo juega (debe seguir). B no tiene diamantes y corta con el A de trunfo (9 de picas). La baza la gana B con el A de trunfo.
5. **Tercera baza**: B lidera con el 9 de tréboles. D sigue con el Q de tréboles (supera), E sigue con el 10 de tréboles (no supera, pero debe seguir). La baza la gana D con la Q de tréboles.
6. **Cuarta baza**: D lidera con el 8 de picas (trunfo). B sigue con el 7 de picas (obligado a seguir el trunfo), E sigue con el 9 de picas (supera). La baza la gana E con el 9 de picas.
7. **Quinta baza**: E lidera con el 7 de diamantes. B no tiene diamantes y corta con el 10 de picas (trunfo). D no tiene trunfo y descarta una carta menor. La baza la gana B con el 10 de picas.

Recuento de bazas:
- A: 0 bazas → **+5 contadores** (de 15 a 20).
- B: 2 bazas → **+2 contadores** (de 15 a 17).
- C: 0 bazas → **+5 contadores** (de 15 a 20).
- D: 1 baza → **+1 contador** (de 15 a 16).
- E: 2 bazas → **+2 contadores** (de 15 a 17).

En la siguiente mano se repite el proceso hasta que algún jugador alcance cero contadores o quede como último con contadores, según la variante seleccionada.

### Términos esenciales
- **Palo**: conjunto de cartas del mismo símbolo (corazones, diamantes, tréboles, picas). En Rams el palo determina la obligación de seguir.
- **Baza**: conjunto de cartas jugadas por cada jugador en una ronda; la baza se gana según la jerarquía del palo o el triunfo.
- **Triunfo**: palo designado al inicio de la partida que supera a los demás palos. En Rams el 9 de picas se estableció como triunfo.
- **Stechzwang**: obligación de superar la carta más alta de la baza cuando se pueda.

### Diferencias regionales principales
- En algunas versiones de Alemania el número de contadores iniciales se fija en 10 en lugar de 15.
- En la variante francesa se permite cortar con cualquier carta cuando no se puede seguir el palo, mientras que en la variante española el corte solo es permitido con cartas del triunfo.
- Algunas regiones utilizan un mazo de 24 cartas (eliminando 8 y 7) para partidas más rápidas; sin embargo, la mecánica básica de apuesta y penalización permanece idéntica.

---
[Fuente: Wikipedia - Rams](https://en.wikipedia.org/wiki/Rams_(card_game))

## Cierre

La lección ha presentado Rams de manera integral, describiendo su ficha, preparación, desarrollo de la mano, reglas de apuesta y penalizaciones, y las condiciones de victoria. El ejemplo numérico ilustra paso a paso la aplicación de las obligaciones de seguir el palo y de superar la carta más alta, así como el cálculo de los contadores al final de la mano. Conocer estas reglas permite al jugador incorporar Rams al repertorio de juegos de bazas sin recurrir a mecanismos de azar ni apuestas, manteniendo la continuidad del recorrido de juegos de cartas internacionales.
