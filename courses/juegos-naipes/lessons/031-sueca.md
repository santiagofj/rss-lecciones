---
schemaVersion: 1
id: 18e163ca-4756-4703-a5cb-769c73a6e482
sequence: 31
course: juegos-naipes
stepId: sueca
title: Sueca
publishedAt: 2026-12-08T14:04:32.202Z
generationDate: 2026-12-08
summary: Juego de bazas por parejas con 40 cartas, donde el objetivo es capturar
  más de la mitad de los puntos (60 de 120) para ganar la mano y acumular puntos
  de partida.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: b238500767d69b38108a823b82bd3c3ddcf61ff46753d0abf0be8e64233d7fd9
---

## Por qué ahora

En el recorrido de juegos de naipes, Sueca representa la transición a una partida de parejas que combina estrategia de control de bazas y valoración de puntos. El alumno ya domina juegos de truco y escoba, por lo que reconocerá la mecánica de seguir palo y el papel del triunfo, pero deberá adaptarse a la contabilidad de valores y a la cooperación con el compañero. Aprender Sueca ahora permite aplicar conceptos de captura y puntuación antes de abordar juegos con más complejidad de comunicación, como la Brisca o la Scopa, consolidando la base de juego por parejas sin introducir apuestas ni solitarios.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 4 (dos parejas sentadas frente a frente).
- **Baraja:** 40 cartas, se retiran los 8, 9 y 10 del mazo francés de 52.
- **Cartas retiradas:** 8, 9, 10 de cada palo.
- **Objetivo:** Capturar >60 puntos (de los 120 posibles) en una mano.
- **Valores de cartas:** As = 11, Siete = 10, Rey = 4, Caballo (Jack) = 3, Reina = 2, resto = 0.
- **Jerarquía en la baza:** Dentro del palo liderado la orden es A > 7 > K > J > Q > 6 > 5 > 4 > 3 > 2. Los triunfos siguen la misma jerarquía, pero cualquier triunfo supera a cualquier carta del palo liderado.
- **Dirección de juego:** Sentido horario.
- **Quién comienza:** El jugador a la derecha del repartidor (el “mano”).
- **Obligaciones:** Seguir palo si se tiene; si no, se puede lanzar cualquier carta, preferiblemente un triunfo si se desea ganar la baza.
- **Reposición:** No hay reposición de cartas durante la mano.
- **Excepciones:** Ninguna; la regla de seguir palo es estricta.
- **Desempates:** Si dos triunfos de igual rango aparecen (imposible con una sola baraja), la primera jugada gana.

### Preparación
1. Se quitan los 8, 9 y 10 de cada palo, quedando 40 cartas.
2. Se barajan y reparten 10 cartas a cada jugador, una a una, en sentido horario.
3. La carta inferior del mazo restante se voltea y determina el **palo de triunfo** para esa mano.
4. El jugador a la derecha del repartidor lidera la primera baza.

### Turnos (desarrollo de una baza)
- El líder juega una carta cualquiera.
- Cada jugador, siguiendo el sentido horario, debe **seguir el palo** si posee alguna carta de ese palo.
- Si no tiene cartas del palo liderado, puede jugar **cualquier carta**, incluida una del palo de triunfo.
- La baza la gana el **triunfo más alto**; si no se juegan triunfos, gana la carta más alta del palo liderado.
- El ganador recoge las cuatro cartas, suma sus valores al total de su pareja y **lidera la siguiente baza**.

### Final de mano
Tras 10 bazas, se suman los puntos de las cartas capturadas por cada pareja. La pareja que supera los 60 puntos gana la mano. Según el total obtenido, se anotan puntos de partida:
- 61‑90 puntos → 1 punto de partida.
- 91‑119 puntos → 2 puntos de partida.
- 120 puntos → 4 puntos de partida.
El juego continúa hasta que una pareja alcance el total acordado (habitualmente 4 puntos de partida).

### Puntuación y victoria
- Cada carta tiene un valor puntual que solo influye en la contabilización de la mano, no en la jerarquía de la baza.
- La **victoria de la partida** se determina por el primer equipo que alcance el número preestablecido de puntos de partida.
- En caso de empate en la puntuación de la mano (exactamente 60‑60), la mano se considera nula y no se anotan puntos de partida.

### Términos clave
- **Palo:** Uno de los cuatro grupos (oros, copas, espadas, bastos).
- **Baza:** Conjunto de cuatro cartas jugadas en una ronda.
- **Triunfo:** Palo designado al inicio que supera a los demás en la captura de bazas.
- **Obligación de seguir palo:** Regla que obliga a jugar una carta del mismo palo que la primera carta de la baza si se posee.

### Consejos iniciales y errores comunes
1. **Contar los puntos capturados** al final de cada baza evita errores de cálculo al cerrar la mano.
2. **Conservar triunfos bajos** para usarlos en momentos críticos; jugar un triunfo alto innecesariamente puede dejar al equipo sin defensa.
3. **Evitar romper la obligación de seguir palo**; hacerlo invalida la baza y genera confusión.
4. **Observar la carta de triunfo volteada** y planificar la utilización de los triunfos propios en función de la distribución de la mano.
5. **Comunicación no verbal** está prohibida; cualquier señal de la pareja constituye trampa.

### Fuentes
- [lovecardgames.com/sueca](https://lovecardgames.com/sueca)
- [cardrulesplus.com/games/sueca](https://cardrulesplus.com/games/sueca)
- [pagat.com/aceten/sueca.html](https://www.pagat.com/aceten/sueca.html)

## Práctica

#### Tarea práctica individual
1. **Preparación del mazo**: Con un mazo estándar retira los 8, 9 y 10 de cada palo. Baraja las 40 cartas.
2. **Reparto simulado**: Distribuye 10 cartas a cuatro posiciones ficticias (Norte, Este, Sur, Oeste). Anota la carta inferior del mazo y declara ese palo como triunfo.
3. **Registro de valores**: En una hoja, escribe los valores de cada carta que pertenece a la pareja Norte‑Sur y la pareja Este‑Oeste.
4. **Simulación de la primera baza**:
   - Supón que el jugador en la posición Este lidera con el 7 de oros.
   - Norte posee el As de oros y lo juega (obligación de seguir). 
   - Sur no tiene oros; decide jugar el Rey de espadas (triunfo si el palo de triunfo es espadas, de lo contrario es una carta sin valor).
   - Oeste tiene el 3 de oros y lo juega.
   - Determina quién gana la baza siguiendo las reglas explicadas y suma los puntos de las cuatro cartas capturadas.
5. **Repetición**: Repite el proceso para al menos tres bazas más, variando el líder y el palo de triunfo. Anota los totales parciales después de cada baza.
6. **Cálculo final**: Al terminar diez bazas ficticias, suma los puntos de cada pareja y verifica si alguna supera los 60 puntos. Registra cuántos puntos de partida se deberían asignar.

Esta práctica permite interiorizar la mecánica de seguir palo, el valor de los triunfos y la contabilización de puntos sin necesidad de un compañero real. Revisa cada cálculo para detectar posibles errores y refuerza la comprensión de la jerarquía de las cartas.

#### Preguntas de reflexión
- ¿Qué decisiones hubieras tomado diferente si el palo de triunfo hubiese sido bastos?
- ¿Cómo afecta la distribución de los siete (valor 10) en la estrategia de tu pareja?

Al terminar, revisa los resultados con la sección de comprobaciones para confirmar la correcta aplicación de las reglas.

## Comprobaciones

1. En una mano con triunfo de espadas, la primera baza es liderada por el 7 de oros. Norte tiene el As de oros, Sur el 3 de espadas y Oeste el Rey de oros. ¿Quién gana la baza y cuántos puntos se suman?
Respuesta: Norte gana la baza porque sigue palo y su As de oros (valor 11) supera al Rey de oros (valor 4). Sur jugó un triunfo pero no lo necesitó. Los puntos sumados son 11 (As) + 4 (Rey) + 0 (7) + 0 (3) = 15.
2. Una pareja ha capturado las siguientes cartas en una mano: As de bastos (11), Siete de copas (10), Rey de oros (4), Caballo de espadas (3) y Reina de bastos (2). ¿Cuántos puntos de partida obtienen si el resto de la mano les dejó 84 puntos totales?
Respuesta: La pareja suma 11+10+4+3+2 = 30 puntos. El resto de la mano les dio 84‑30 = 54 puntos, por lo que el total es 84 puntos. Como está entre 81‑90, obtienen 1 punto de partida.

## Cierre

Con la comprensión completa de Sueca, el alumno está preparado para enfrentar juegos de pareja con mayor complejidad de señalización y gestión de triunfos. El siguiente paso del recorrido abordará la Brisca, otro juego de bazas que introduce la captura por igualdad y una jerarquía de valores distinta. Continuar con esa lección consolidará la habilidad de leer la mano y planificar jugadas en entornos de parejas.
