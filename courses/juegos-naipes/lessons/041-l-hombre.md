---
schemaVersion: 1
id: 83f9da65-d9ff-4623-8610-3b4c76f917a0
sequence: 41
course: juegos-naipes
stepId: l-hombre
title: L'Hombre
publishedAt: 2026-12-18T09:17:58.708Z
generationDate: 2026-12-18
summary: L'Hombre es un juego de bazas español para 3 jugadores (opcional 2‑4)
  que combina subasta, intercambio de cartas y captura de bazas con el objetivo
  de cumplir un contrato y acumular fichas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: cf9a9acffa884b0df02ba59114a6f371bafa15d858c37eb374e659c0aa607f6a
---

## Por qué ahora

El estudio de L'Hombre en este momento del recorrido permite al alumno ampliar su repertorio de juegos de bazas más allá de los ya conocidos (truco, conga, canasta, rummy, escoba). El juego introduce la fase de subasta, el uso de un mazo español de 40 cartas y la gestión de fichas como medida de éxito, conceptos que aparecen en muchos juegos tradicionales de la península ibérica. Además, L'Hombre mantiene una complejidad moderada que resulta accesible para jugadores con experiencia previa, pero suficiente para profundizar en estrategias de control de cartas y cálculo de riesgos. Incorporar este juego ahora asegura una progresión lógica antes de abordar variantes más especializadas.

## Explicación y ejemplo

### Ficha del juego
- **Nombre**: L'Hombre (también llamado El Hombre).
- **Número de jugadores**: 3 jugadores fijos; variante opcional para 2‑4.
- **Baraja**: Naipe español de 40 cartas (1‑7, sota, caballo, rey en cada palo). No se usan comodines.
- **Cartas retiradas**: Ninguna; el mazo completo se utiliza.
- **Objetivo**: Declarar un contrato, ganar el número de bazas requerido y cobrar fichas según el contrato; quien alcance la cantidad de fichas preacordada gana la partida.
- **Valores y jerarquías**: Dentro de cada palo, el orden es: 1 (As) > 3 > Rey > Caballo > Sota > 7 > 6 > 5 > 4. El **triunfo** (si se declara) sigue la misma jerarquía pero supera a cualquier carta de otro palo.
- **Dirección de juego**: Sentido horario.
- **Quién comienza**: El jugador a la derecha del repartidor (forehand) abre la subasta.
- **Obligaciones**: Seguir el palo liderado si se posee; si no, se puede jugar cualquier carta. El triunfo gana si no se puede seguir.
- **Reposición**: Después de la subasta, el declarador puede robar del talón según el contrato; luego los defensores hacen lo mismo en orden.
- **Excepciones y desempates**: En caso de empate en número de bazas al cumplir el contrato, el declarador paga la penalización completa.

### Preparación
1. Barajar el mazo y repartir 9 cartas a cada jugador.
2. Formar el talón con las 13 cartas restantes, boca abajo.
3. Determinar el orden de juego (sentido horario) y colocar las fichas a alcance.

### Desarrollo de la partida
#### Subasta
- El forehand abre proponiendo un **contrato** (por ejemplo, *Simple*, *Spade*, *Tourné*, *Simple Nolo*, etc.) y, si lo desea, designa el palo de triunfo.
- Cada jugador, en sentido horario, puede **pasar** o **superar** la oferta anterior con un contrato de mayor valor.
- El contrato más alto queda adjudicado al jugador que lo propuso; él será el **declarador**.

#### Intercambio
- Según el contrato, el declarador puede **robar** una o más cartas del talón (por ejemplo, 3 cartas en un contrato Simple) y descartar la misma cantidad de su mano.
- Los defensores, en el mismo orden, pueden hacer lo mismo si el contrato lo permite.

#### Juego de bazas
- El jugador a la izquierda del declarador inicia la primera baza.
- Cada jugador debe **seguir el palo** si tiene carta del mismo; si no, puede **jugar cualquier carta**.
- La baza la gana la carta de mayor valor del palo liderado, salvo que se haya jugado triunfo, en cuyo caso la carta de mayor valor del triunfo gana.
- El ganador de la baza lidera la siguiente.

### Final de la mano
- Tras jugarse las 9 bazas, se cuenta cuántas ganó el declarador.
- Cada contrato establece un número mínimo de bazas que el declarador debe alcanzar (por ejemplo, 5 bazas para un Simple).

### Puntuación y victoria
- Si el declarador cumple el contrato, recibe **fichas** de cada defensor: 1 ficha por defensor en contratos simples, 2 en Nolo, 3 en Spade Solo, hasta 5 fichas en Nolo Ouvert.
- Si no cumple, paga la misma cantidad de fichas a cada defensor.
- La partida continúa con nuevas manos hasta que un jugador alcance el total de fichas acordado (por ejemplo, 20 fichas) y se declara vencedor.

### Términos clave
- **Palo**: Cada una de las cuatro series de la baraja (oros, copas, espadas, bastos).
- **Baza**: Conjunto de una carta jugada por cada jugador en una ronda; la baza se adjudica al ganador según la jerarquía descrita.
- **Triunfo**: Palo designado que supera a los demás durante la partida.
- **Contrato**: Acuerdo sobre el número de bazas a ganar y la cantidad de fichas en juego.

### Ejemplo completo
Supongamos una partida de 3 jugadores (A, B y C). El mazo se reparte y el talón queda con 13 cartas. A abre la subasta con **Simple (sin triunfo)**. B supera con **Spade (triunfo de espadas)**. C pasa. A pasa. B queda como declarador con contrato Spade.
1. **Intercambio**: B toma 3 cartas del talón y descarta 3 de su mano.
2. **Juego**: C lidera la primera baza con 5 de oros. A sigue con 7 de oros, B no tiene oros y juega 2 de espadas (triunfo). B gana la baza porque su triunfo supera al 7 de oros.
3. **Repetición**: Se juegan las 9 bazas. Al final, B ha ganado 6 bazas; el contrato Spade requiere al menos 6 bazas, por lo que B cumple.
4. **Puntuación**: B recibe 3 fichas de A y 3 fichas de C (2 fichas por defensor para Spade Solo, según la variante usada). B suma 6 fichas al total.

### Fuentes y notas regionales
- Reglas consultadas en [Pagat – L'Hombre](https://www.pagat.com/lhombre/lhombre.html) y [Whiteknuckle Cards – L'Hombre](https://whiteknucklecards.com/games/hombre.html).
- En Andalucía y Extremadura se juega con la variante **Tourné**, que permite un intercambio mayor de cartas; en Cataluña la subasta tiende a simplificarse a *Simple* y *Nolo*.
- Las diferencias principales radican en el número de cartas intercambiables y la valoración de los contratos, pero la mecánica básica de bazas y fichas es constante.

### Conclusión
L'Hombre combina estrategia de subasta, gestión de recursos y control de bazas, ofreciendo una experiencia distinta a los juegos ya dominados por el alumno. Dominar sus reglas sienta bases útiles para otros juegos de bazas españoles y latinoamericanos.

## Práctica

**Objetivo de la práctica**: familiarizarse con la fase de subasta y el intercambio de cartas sin necesidad de oponentes reales.

1. **Preparación**: baraja una baraja española de 40 cartas y reparte 9 cartas a ti mismo. Coloca las 13 cartas restantes como talón boca abajo.
2. **Simulación de la subasta**:
   - Anota tres posibles contratos en papel: *Simple*, *Spade* y *Nolo*.
   - Elige aleatoriamente uno como tu oferta inicial.
   - Imagina que los dos oponentes responden: si tu oferta es *Simple*, el primer oponente la supera a *Spade*; si ofreces *Spade*, el segundo oponente la supera a *Nolo*; si ofreces *Nolo*, los oponentes pasan.
   - Registra cuál sería el contrato final y quién sería el declarador (tú).
3. **Intercambio**:
   - Según el contrato simulado, retira del talón la cantidad de cartas permitida (por ejemplo, 3 para *Simple*, 5 para *Spade*). Sustituye esas cartas por las que menos te sirvan en tu mano.
   - Anota la mano resultante.
4. **Análisis**:
   - Evalúa la distribución de triunfos y la fuerza de tus cartas para cumplir el número de bazas requerido.
   - Anota al menos dos decisiones críticas que deberías tomar durante el juego real (por ejemplo, cuándo sacrificar una carta alta para ganar una baza importante).
5. **Reflexión**: escribe un breve párrafo sobre cómo la subasta influyó en tu selección de cartas y qué ajustes harías en una partida real.

Esta práctica permite experimentar el flujo de la subasta y el intercambio de cartas, dos pilares de L'Hombre, sin necesidad de compañeros. Repite la simulación variando el contrato inicial para observar cómo cambian las decisiones estratégicas.

## Comprobaciones

1. ¿Cuántas cartas se reparten a cada jugador al inicio de una partida de L'Hombre?
Respuesta: 9 cartas.
2. Si el declarador gana el número mínimo de bazas requerido en un contrato Spade, ¿cuántas fichas recibe de cada defensor?
Respuesta: 3 fichas por defensor.

## Cierre

Con la comprensión de la subasta, el intercambio y la valoración de bazas, el alumno está preparado para aplicar estas mecánicas en la siguiente lección, que introduce otro juego de bazas tradicional de la península ibérica. La continuidad del curso mantendrá el enfoque en la ampliación del repertorio sin repetir conceptos ya asimilados.
