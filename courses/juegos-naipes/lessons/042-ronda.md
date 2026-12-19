---
schemaVersion: 1
id: a3c4a362-11f4-4e68-87d7-c60b144f6e13
sequence: 42
course: juegos-naipes
stepId: ronda
title: Ronda
publishedAt: 2026-12-19T08:58:01.175Z
generationDate: 2026-12-19
summary: Ronda es un juego de captura por secuencias que se juega con una baraja
  española de 40 cartas (o su equivalente sin 8, 9, 10). Se permite de 2 a 4
  jugadores y el objetivo es ser el primero en alcanzar 41 puntos mediante
  capturas, rondas y tringas. La mecánica combina la colocación de cartas en la
  mesa y la captura progresiva de rangos consecutivos, lo que exige atención al
  orden de los valores y a las oportunidades de anotación en cada turno.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: bf70c8373a1bee6d25f09db9b9b7bab02f20fa7176f271aad1b3200cdf04052a
---

## Por qué ahora

El estudio de Ronda en este momento complementa los juegos de bazas ya abordados (Schnapsen, Nain Jaune y L’Hombre) al introducir una dinámica de captura por secuencias sin depender de la jerarquía de palos. Esta variación amplía la comprensión de los alumnos sobre cómo se pueden combinar reglas de bazas y de “fishing” en un mismo esquema, reforzando la capacidad de adaptar estrategias a juegos con distintas fuentes de puntuación. Además, la regla de llamadas (ronda y tringa) ofrece una práctica concreta de reconocimiento de combinaciones ocultas, una habilidad útil para juegos como el Truco o la Canasta que el alumno ya domina.

## Explicación y ejemplo

### Ficha del juego
- **Nombre:** Ronda
- **Número de jugadores:** 2‑4
- **Baraja:** 40 cartas españolas (oros, copas, espadas y bastos) o baraja Anglo‑American sin 8, 9, 10. Los palos son irrelevantes para la puntuación.
- **Cartas retiradas:** Ninguna; se utiliza la baraja completa.
- **Objetivo:** Capturar cartas y anotar puntos mediante misas (capturas), rondas (pareja) y tringas (trío). Gana el jugador que primero alcance o supere 41 puntos.
- **Valores de las cartas:** Los valores numéricos van de 1 (a) a 12 (sota). Las cartas con rango > 20 (es decir, 10, 11 y 12) otorgan un punto adicional al final de la partida por cada una capturada.
- **Jerarquía:** No hay jerarquía de triunfos; el orden de captura depende exclusivamente de la coincidencia de rango y de la secuencia ascendente.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El repartidor (dealer) es el primer jugador en la primera ronda; después el jugador a su izquierda inicia la siguiente mano.
- **Obligaciones:** En su turno cada jugador debe colocar exactamente una carta de su mano sobre la mesa.
- **Reposición:** Tras que todos hayan jugado sus tres cartas, el dealer reparte tres cartas nuevas a cada jugador. No se añaden cartas al centro entre repartos.
- **Excepciones:** Si la baraja se agota antes de que se cumpla el objetivo, el juego continúa con la última mano y el ganador se decide por el mayor puntaje.
- **Desempates:** En caso de empate al alcanzar 41 puntos, se juega una nueva partida con una baraja fresca.

### Preparación
1. Barajar la baraja completa y repartir tres cartas a cada participante.
2. Colocar cuatro cartas boca arriba en el centro; forman el **tablero** inicial. No se forman combinaciones en esa disposición.
3. Determinar al dealer; el jugador a su izquierda será el primero en jugar.

### Turnos y mecánica de captura
- **Jugada simple:** El jugador elige una carta de su mano y la coloca sobre la mesa.
- **Coincidencia de rango:** Si el rango de la carta jugada coincide con el de alguna carta del tablero, el jugador captura esa carta y, a continuación, captura la carta del siguiente rango superior (rango+1) siempre que exista en el tablero. El proceso continúa mientras la secuencia ascendente se mantenga; la captura se detiene al encontrar una brecha.
- **Ejemplo de captura:** Supongamos que el tablero contiene 4 ♣, 5 ♣, 7 ♣ y 9 ♣. El jugador coloca un 5 ♣. Captura el 5 ♣ del tablero y, como el rango siguiente es 6 ♣ que no está presente, la captura se detiene. Sólo la carta jugada y la coincidida se llevan al montón del jugador.
- **Sin coincidencia:** Si la carta jugada no coincide con ninguna del tablero, permanece en él, ampliando el conjunto de posibles capturas futuras.

### Llamadas de ronda y tringa
- **Ronda:** Tras cada reparto, cualquier jugador puede anunciar "ronda" si posee una pareja (dos cartas del mismo rango) en su mano. La ronda vale 1 punto.
- **Tringa:** Si el jugador tiene tres cartas del mismo rango, puede anunciar "tringa" que vale 5 puntos.
- **Regla de prioridad:** Cuando varios jugadores hacen la misma llamada, solo el que la anunció primero obtiene el punto(s). Si diferentes llamadas aparecen, la de mayor valor (tringa) prevalece.

### Final de mano y puntuación
- **Missa (captura):** Cada carta capturada otorga 1 punto al final de la partida.
- **Puntos por rango alto:** Cada carta capturada cuyo rango es 10, 11 o 12 (valor > 20) añade 1 punto extra.
- **Puntos por rondas y tringas:** Se suman según las llamadas válidas.
- **Cálculo total:** Al agotarse el mazo, cada jugador suma:
  - Puntos por misas (número de cartas capturadas).
  - Puntos por rondas y tringas anunciadas.
  - Puntos extra por cartas altas capturadas.
  El primer jugador que alcance 41 puntos o más declara victoria; si varios lo hacen simultáneamente, el desempate se resuelve con una partida extra.

### Ejemplo completo
1. **Reparto inicial:** Cada jugador recibe 3 cartas. El tablero muestra 2, 5, 7 y 9.
2. **Jugador A** juega un 5. Captura la 5 del tablero; como el 6 no está, la captura se detiene. A lleva 2 cartas (su 5 + la capturada) y anota 2 puntos por misas.
3. **Jugador B** juega un 2. Captura la 2 del tablero; el 3 no está, captura termina. B suma 2 puntos.
4. **Jugador C** juega un 9. Captura la 9 del tablero; el 10 no está, captura termina. C suma 2 puntos.
5. **Jugador D** juega un 7. Captura la 7 del tablero; el 8 tampoco está. D suma 2 puntos.
6. **Reparto siguiente:** Se reparten tres cartas a cada jugador. Supongamos que A recibe 10, 10, 3; B recibe 4, 4, 12; C recibe 6, 6, 6; D recibe 11, 11, 5.
7. **Llamadas:** B anuncia "ronda" (par de 4) → 1 punto. C anuncia "tringa" (trío de 6) → 5 puntos. D anuncia "ronda" (par de 11) → 1 punto.
8. **Turnos:** A coloca 10, captura ninguna carta porque no hay 10 en el tablero; la 10 queda en la mesa. B coloca 12, captura ninguna. C coloca 6, captura ninguna. D coloca 5, captura ninguna.
9. **Fin del mazo:** Supongamos que después de varios ciclos cada jugador ha capturado las siguientes cartas:
   - A: 5 cartas (incluye dos 10) → 5 puntos + 2 puntos extra por los 10.
   - B: 4 cartas (incluye una 12) → 4 puntos + 1 punto extra.
   - C: 6 cartas (tres 6) → 6 puntos.
   - D: 5 cartas (dos 11) → 5 puntos + 2 puntos extra.
10. **Puntaje total:**
   - A: 5 (misas) + 0 (rondas) + 0 (tringas) + 2 (extra) = **7**.
   - B: 4 + 1 (ronda) + 0 + 1 (extra) = **6**.
   - C: 6 + 0 + 5 (tringa) + 0 = **11**.
   - D: 5 + 1 (ronda) + 0 + 2 (extra) = **8**.
Ningún jugador ha alcanzado 41 puntos, por lo que se continúa con una nueva baraja. El ejemplo muestra cómo se combinan capturas, llamadas y puntos extra.

### Diferencias regionales principales
- En algunas regiones de Argentina se juega con una baraja de 40 cartas pero sin retirar los 8 y 9; la captura sigue la regla de secuencia ascendente, pero el objetivo de puntuación puede variar a 30 puntos.
- En Uruguay se emplea la variante donde el jugador que anuncia "ronda" o "tringa" debe mostrar las cartas antes de jugar, evitando reclamaciones posteriores.
- En el sur de España se permite que el jugador que captura la última carta del mazo obtenga un punto adicional llamado **última misa**.

### Fuentes
- [playqahwa.com – Ronda](https://playqahwa.com/games/ronda)
- [lmodire.com – Guía de Ronda](https://lmodire.com/guides/how-to-play-ronda)
- [gambiter.com – Ronda](https://gambiter.com/cards/fishing/ronda.html)

## Práctica

**Tarea de práctica individual**

1. **Preparación del material**
   - Utiliza una baraja española completa de 40 cartas o una baraja Anglo‑American sin 8, 9 y 10.
   - Retira los comodines y, si utilizas la baraja anglo‑americana, elimina las cartas 8, 9 y 10 de cada palo.
2. **Simulación sin contrincantes**
   - Baraja y reparte tres cartas a ti mismo. Coloca cuatro cartas boca arriba en el centro como tablero.
   - Anota en una hoja los valores de tu mano y del tablero.
3. **Ejercicio de captura**
   - Elige una carta de tu mano y aplícala a la regla de captura descrita: si coincide con alguna del tablero, registra la captura y verifica la posible secuencia ascendente.
   - Repite el proceso para las tres cartas de tu mano, anotando cada captura y las cartas que permanecen en el tablero.
4. **Llamada de ronda o tringa**
   - Después de haber jugado tus tres cartas, revisa si en tu mano (antes de jugarlas) tenías una pareja o trío. Registra la llamada que correspondería y el puntaje asociado.
5. **Reparto adicional**
   - Baraja de nuevo y reparte otras tres cartas a ti mismo sin añadir cartas al tablero. Repite el paso de captura y registra los puntos obtenidos.
6. **Cálculo final**
   - Al finalizar el mazo, suma los puntos por misas, por rondas/tringas y los puntos extra por cartas altas (10‑12). Verifica si alcanzaste los 41 puntos.
7. **Reflexión**
   - Analiza cuántas veces la captura por secuencia te permitió obtener más de una carta en una jugada.
   - Identifica en qué momentos una llamada anticipada hubiera sido ventajosa y cómo podrías planear tu mano en partidas reales.

Realiza este proceso al menos dos veces con diferentes distribuciones iniciales. Al comparar los resultados, observarás cómo la disposición del tablero influye en la frecuencia de capturas y en la oportunidad de anunciar rondas o tringas.

## Comprobaciones

1. En una partida con cuatro jugadores, después del primer reparto el tablero muestra 3, 5, 7 y 9. Un jugador coloca un 5. ¿Cuántas cartas captura y cuáles son?
Respuesta: Captura la carta 5 del tablero y la suya. No hay 6, por lo que la captura se detiene. Son 2 cartas.
2. Un jugador tiene en mano 8, 8 y 8 después del reparto. ¿Qué llamada puede anunciar y cuántos puntos obtiene?
Respuesta: Puede anunciar "tringa" y obtiene 5 puntos.

## Cierre

Con la práctica de Ronda se ha consolidado la comprensión de capturas por secuencias y de las llamadas de ronda y tringa. El siguiente paso del recorrido presentará un juego de origen italiano que también emplea capturas, pero con una mecánica de puntuación basada en combinaciones de color y número. Continúe afinando la observación de los rangos y la gestión de la mano para maximizar sus oportunidades de puntuación.
