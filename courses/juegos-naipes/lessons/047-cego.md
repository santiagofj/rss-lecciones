---
schemaVersion: 1
id: ebd5cf32-b642-4acb-9c3e-1985128c6273
sequence: 47
course: juegos-naipes
stepId: cego
title: Cego – Juego de Tarot para 4 jugadores
publishedAt: 2026-12-24T09:59:37.129Z
generationDate: 2026-12-24
summary: Cego es un juego de bazas del tarot francés para cuatro personas. Tras
  una subasta, un jugador se convierte en declarador y debe alcanzar al menos 36
  puntos de carta, sumando también los diez puntos del ciego, para vencer a los
  tres defensores. La lección describe la ficha del juego, la preparación, el
  desarrollo de los trucos, el recuento de puntos y las condiciones de victoria,
  con un ejemplo numérico y una práctica autónoma.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 666e83a085ed22818c7ba7784721fe93670c65aa1e25ebe16b509a0d3c0a3a6c
---

## Por qué ahora

El tarot ha sido una base para numerosos juegos de bazas en Europa, pero pocos conocen Cego, el juego de cuatro jugadores que combina subasta, estrategia de reparto y cálculo preciso de puntos. Aprender Cego ahora permite al alumno ampliar su repertorio más allá de los juegos habituales y profundizar en conceptos como el ciego y la valoración de cartas en paquetes de tres, que son esenciales en otros tarots. Además, la mecánica de declarar y jugar contra tres oponentes refuerza la capacidad de planificación a medio plazo, una habilidad transferible a juegos posteriores del recorrido.

## Explicación y ejemplo

### Ficha del juego
- **Número de jugadores:** 4.
- **Baraja:** Tarot de 54 cartas (22 triunfos y cuatro palos de 8 cartas cada uno).
- **Objetivo:** El declarador debe conseguir al menos 36 puntos de carta (incluyendo los 10 puntos del ciego) para ganar la partida contra los tres defensores.
- **Valor de las cartas:** Rey = 5 puntos, Reina = 4, Caballo = 3, Sota = 2, resto de pipas = 0.5 puntos.
- **Puntuación total:** 70 puntos (suma de los valores de todas las cartas, después de aplicar la corrección de paquetes).

### Preparación
1. El repartidor coloca las 10 primeras cartas del mazo boca abajo en el centro; este montón se llama **cego** o **blind**.
2. Sin mezclar, reparte 11 cartas a cada jugador en una sola tanda.
3. Se inicia la fase de subasta. Los jugadores pujan por contratos (por ejemplo, *Solo* o *Cego*). El mejor postor se convierte en **declarador** y jugará solo contra los tres defensores. La única excepción es la partida **Räuber**, en la que no existen alianzas.

### Turnos y desarrollo de los trucos
- El juego se desarrolla en sentido antihorario.
- El declarador lidera el primer truco.
- Cada jugador debe **seguir el palo** liderado si tiene una carta del mismo palo; si no puede, debe jugar un **triunfo** (carta del palo de los triunfos). Si tampoco posee triunfo, puede descartar cualquier carta.
- El **triunfo** supera a cualquier carta de los demás palos. Dentro del palo de triunfo, la jerarquía tradicional del tarot se respeta: los 22 triunfos están ordenados del 1 (más bajo) al 21 (más alto), y el **Excuse** (el Fool) actúa como una carta especial que puede ser jugada en cualquier momento sin ganar el truco.
- El ganador del truco recoge las cartas y lidera el siguiente.

### Final de mano y recuento
- Cuando se han jugado los 11 trucos, se procede al recuento.
- Cada jugador suma los valores de las cartas que ha ganado en sus trucos.
- Se añaden los **10 puntos del ciego** al total del declarador, ya que estas cartas pasan a su poder al final de la mano.
- Los valores se agrupan en **paquetes de tres cartas**. Por cada paquete se resta 2 puntos del total acumulado (esto equivale a restar 2 puntos por cada tres cartas contabilizadas). Esta corrección se hace para que el total de la partida sea 70 puntos.

### Puntuación y victoria
- El declarador necesita **al menos 36 puntos netos** (después de la corrección de paquetes) para ganar la mano.
- Si el declarador no alcanza 36 puntos, pierde automáticamente, incluso si no ha ganado ningún truco.
- Los defensores suman sus puntos individuales; no compiten entre sí, su objetivo es impedir que el declarador alcance los 36 puntos.
- La partida continúa hasta que se cumpla el número de manos acordado o se alcance otro criterio de finalización previamente establecido.

#### Ejemplo práctico
Supongamos que el declarador gana los siguientes trucos y, al final, recoge el ciego:
- Rey de trumps (5 puntos)
- Reina de copas (4 puntos)
- Caballo de oros (3 puntos)
- Sota de bastos (2 puntos)
- 7 de espadas (0.5 puntos)
- 5 de oros (0.5 puntos)
- 2 de copas (0.5 puntos)
- 10 de bastos (0.5 puntos)
- 3 de oros (0.5 puntos)
- 6 de copas (0.5 puntos)
- 9 de espadas (0.5 puntos)
- **Ciego** (10 puntos)

**Suma de valores bruta:** 5 + 4 + 3 + 2 + 0.5 × 6 + 10 = 5 + 4 + 3 + 2 + 3 + 10 = 27 puntos.

El declarador ha capturado **12 cartas** (incluido el ciego). Estas forman **4 paquetes** de tres cartas cada uno, por lo que se resta **2 puntos × 4 = 8 puntos**.

**Puntuación neta:** 27 − 8 = 19 puntos. En este caso el declarador no alcanzaría los 36 puntos y perdería la mano.

Si, en cambio, el declarador hubiera ganado también el **Rey de oros** (5 puntos) y la **Reina de bastos** (4 puntos), la suma bruta subiría a 36 puntos. Con los mismos 4 paquetes, el descuento seguiría siendo 8 puntos, dejando **28 puntos netos**, que aún no bastan. Para ganar, el declarador necesita combinar más triunfos y figuras altas de forma que, después de la corrección, el total supere los 36 puntos.

Este ejemplo muestra la importancia de **planificar la captura de cartas de alto valor** y de **controlar el número de paquetes**, ya que cada grupo de tres cartas reduce la puntuación neta en 2 puntos.

### Términos clave
- **Palo:** Conjunto de cartas del mismo símbolo (oros, copas, espadas, bastos).
- **Baza / Truco:** Conjunto de una carta jugada por cada jugador en una ronda.
- **Triunfo:** Palo especial que vence a los demás; en Cego son los 22 triunfos del tarot.
- **Ciego:** Montón de 10 cartas que permanecen ocultas hasta el final y cuyo valor se añade al declarador.
- **Paquete:** Grupo de tres cartas usado para la corrección de puntuación.
- **Desempate:** En caso de igualdad de puntos, el declarador pierde si no supera los 36 puntos; entre defensores, se decide por el número de trucos ganados.

Fuentes consultadas: [Wikipedia – Cego](https://en.wikipedia.org/wiki/Cego), [Pagat – Cego](https://www.pagat.com/tarot/cego.html), [Pagat – Cego (copia)](https://www.pagat.com//tarot/cego.html).

## Práctica

**Objetivo de la práctica**

1. Reúne una baraja de tarot de 54 cartas y separa las 10 cartas que formarán el ciego. Colócalas boca abajo en el centro de la mesa.
2. Baraja el resto del mazo y reparte 11 cartas a cada uno de los cuatro jugadores. Si no tienes compañeros, simula los demás jugadores colocando sus manos frente a ti, con la carta superior visible para que puedas seguir la lógica de los trucos.
3. Realiza una subasta sencilla: decide que tú serás el declarador y elige el contrato *Cego*.
4. Juega los 11 trucos siguiendo las reglas de seguir el palo y jugar triunfo cuando no se pueda seguir. Anota, en una hoja, cada carta que ganes y su valor según la tabla (Rey = 5, Reina = 4, etc.).
5. Al terminar la partida, suma los valores de tus cartas ganadas, añade los 10 puntos del ciego y cuenta cuántas cartas has capturado en total.
6. Agrupa tus cartas en paquetes de tres y resta 2 puntos por cada paquete. Obtén tu puntuación neta.
7. Compara tu resultado con el umbral de 36 puntos. Si no lo alcanzas, analiza qué cartas de alto valor perdiste y cómo podrías haber usado los triunfos de forma más eficiente.

**Consejos iniciales**
- Prioriza la captura de Reyes y Reinas, ya que aportan la mayor cantidad de puntos.
- Cuando no puedas seguir el palo, evalúa si jugar un triunfo puede evitar que un defensor se lleve una carta valiosa.
- Observa cuántas cartas has ganado; si el número de paquetes es alto, el descuento será mayor, lo que puede hacer la diferencia entre ganar y perder.

**Errores comunes a evitar**
- Descuidar el ciego: olvidar que sus 10 puntos se suman al final puede llevar a subestimar la puntuación necesaria.
- No contar los paquetes correctamente; recuerda que el descuento se aplica sobre **todas** las cartas que hayas ganado, incluido el ciego.
- Jugar triunfos de forma indiscriminada; a veces es mejor conservarlos para asegurarte la captura de una baza decisiva.

Al concluir la práctica, tendrás una visión concreta de cómo se distribuyen los puntos y cómo la estrategia de captura influye directamente en el resultado del juego.

## Comprobaciones

1. Si el declarador captura los siguientes cartas: Rey de trumps (5), Reina de bastos (4), Caballo de oros (3), Sota de copas (2) y los cuatro pipas de espadas (0.5 cada una), ¿cuántos puntos netos obtiene antes de restar los paquetes?
Respuesta: 5 + 4 + 3 + 2 + 0.5 × 4 = 5 + 4 + 3 + 2 + 2 = 16 puntos.
2. El declarador ha ganado 12 cartas en total (incluyendo el ciego). Cada paquete son 3 cartas, ¿cuál es el descuento que se aplica al recuento final?
Respuesta: 12 cartas forman 4 paquetes; el descuento es 2 puntos × 4 = 8 puntos.

## Cierre

Con esta lección el alumno domina la mecánica completa de Cego, desde la subasta hasta el cálculo preciso de la puntuación. En la siguiente entrega se abordará otro juego de tarot que enfatiza la gestión del ciego y la coordinación entre jugadores, ampliando la comprensión de las dinámicas de partida. Se recomienda repasar la práctica de Cego antes de continuar para afianzar los conceptos de valoración y estrategia.
