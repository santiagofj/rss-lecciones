---
schemaVersion: 1
id: 8645c2b5-370b-4253-a07f-50d333216d02
sequence: 46
course: juegos-naipes
stepId: bela
title: Bela
publishedAt: 2026-12-24T09:57:26.308Z
generationDate: 2026-12-23
summary: Bela es un juego de bazas y combinaciones para dos jugadores que
  utiliza una baraja de 32 cartas. El objetivo es alcanzar 501 puntos mediante
  la captura de trucos y la declaración de melds, entre los que destaca la
  combinación Bela (rey y reina del triunfo). La lección detalla reglas
  completas, ejemplos numéricos y una práctica para interiorizar el flujo de la
  partida.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: a88892a8708fa58d0e900eecc75aade81ec5e338a22cd64db186dbd5f6964722
---

## Por qué ahora

En el recorrido de juegos de naipes, después de haber explorado variantes de descarte y de parejas, llega el momento de abordar un juego de bazas que combina captura y melds. Bela exige la gestión simultánea de la mano y la valoración de combinaciones, lo que permite al alumno profundizar en la toma de decisiones tácticas. Además, su estructura de puntuación a 501 puntos prolonga la partida, ofreciendo una experiencia de juego sostenida que refuerza la comprensión de conceptos como triunfo, jerarquía y recuento de puntos. Aprender Bela ahora brinda una transición natural hacia juegos de mayor complejidad como Pinochle, manteniendo la continuidad del proceso de aprendizaje.

## Explicación y ejemplo

### Ficha del juego
- **Jugadores:** 2
- **Baraja:** 32 cartas (se retiran los valores 2 – 6 del mazo estándar). Cada palo (oros, copas, espadas y bastos) contiene 7, 8, 9, 10, J, Q, K y A.
- **Cartas excluidas:** 2‑6 de cada palo.
- **Objetivo:** Ser el primer jugador en alcanzar o superar 501 puntos sumando los valores de las bazas capturadas y los puntos de las combinaciones declaradas.
- **Valor de las cartas para puntuación:** A = 11, 10 = 10, K = 4, Q = 3, J = 2, resto = 0.
- **Jerarquía en el triunfo:** J > 9 > A > 10 > K > Q > 8 > 7. En los demás palos la jerarquía es A > 10 > K > Q > J > 9 > 8 > 7.
- **Dirección de juego:** Horaria.
- **Quién comienza:** El jugador que no reparte (forehand) lidera el primer truco.
- **Obligaciones:** Seguir palo si es posible; si no, puede jugar triunfo; si tampoco tiene triunfo, puede descartar cualquier carta.
- **Reposición:** No hay reposición durante la mano; se juegan las 9 cartas de la mano.
- **Excepciones:** El siete de triunfo puede intercambiarse por la carta volteada antes del segundo reparto.
- **Desempates:** En caso de empate en puntos al finalizar la mano, el jugador que haya ganado la última baza se declara ganador de la mano.

### Preparación
1. Barajar la baraja de 32 cartas.
2. Repartir 6 cartas a cada jugador en dos paquetes de tres.
3. Voltear la carta superior del mazo; esa carta determina el **palo de triunfo**.
4. El forehand decide si acepta el palo tal cual o lo pasa al oponente. Si lo pasa, el otro jugador asume el triunfo.
5. Si el palo es aceptado, el jugador que posea el **siete de triunfo** puede intercambiarlo por la carta volteada.
6. Después del posible intercambio, se reparten 3 cartas más a cada jugador, completando 9 cartas en mano.

### Declaración de combinaciones (melds)
- **Secuencia de cuatro cartas consecutivas** del mismo palo (ej. 7‑8‑9‑10) otorga **50 puntos**.
- **Secuencia de tres cartas consecutivas** del mismo palo otorga **20 puntos**.
- **Bela** (rey y reina del palo de triunfo) vale **20 puntos**.
- Sólo el jugador con la mejor secuencia declara; en caso de empate, la Bela prevalece si está presente.
- Las combinaciones se anuncian antes de iniciar la fase de trucos y sus puntos se suman inmediatamente al marcador del jugador.

### Juego de trucos (fase de bazas)
1. El forehand lidera el primer truco jugando cualquier carta.
2. El oponente debe seguir el **palo** si posee alguna carta del mismo. Si no puede, debe jugar **triunfo** si tiene; de lo contrario, descarta cualquier carta.
3. La **carta más alta** del palo liderado gana la baza, salvo que se juegue triunfo; entonces la carta más alta de triunfo gana.
4. El ganador de la baza recoge las dos cartas y lidera la siguiente.
5. Se repite hasta que se juegan las 9 bazas.

### Recuento de puntos y victoria
- Al finalizar la mano, cada jugador suma:
  * Los valores de las cartas capturadas (A = 11, 10 = 10, K = 4, Q = 3, J = 2, resto = 0).
  * Los puntos obtenidos por las combinaciones declaradas.
  * Opcionalmente, los **puntos de la última baza** si la variante lo contempla (usualmente 10 puntos adicionales al ganador de la última baza).
- El marcador se acumula de mano a mano. El primer jugador que alcance **501 puntos** declara la victoria.

### Ejemplo completo
Supongamos que el forehand reparte y la carta volteada es el **7 de oros**, estableciendo oros como triunfo. El jugador A posee el siete de oros y decide intercambiarlo por el 7 volteado; la carta del mazo pasa a la mano de B.

**Mano inicial (después del intercambio) – Jugador A:** A♣, 10♣, K♣, Q♣, J♣, 9♣, 8♣, 7♣, 7♥
**Mano inicial – Jugador B:** A♠, 10♠, K♠, Q♠, J♠, 9♠, 8♠, 7♠, 7♦

**Declaración de combinaciones**
- Jugador A tiene una secuencia de cuatro cartas consecutivas en bastos (J‑9‑8‑7), lo que le otorga 50 puntos.
- Jugador B no posee secuencias y tampoco tiene Bela (K♥ y Q♥ no están en juego).
- El marcador después de la fase de melds: A = 50, B = 0.

**Trucos** (solo se describen los tres primeros para ilustrar)
1. **Truco 1:** A lidera con A♣. B sigue con A♠ (no puede seguir bastos). Como no hay triunfo, la carta más alta del palo liderado (A♣) gana. A captura A♣ + A♠ (valor = 11 + 11 = 22).
2. **Truco 2:** A lidera con 10♣. B no tiene bastos, juega 10♠. Gana A (valor = 10 + 10 = 20).
3. **Truco 3:** A lidera con K♣. B no tiene bastos, juega K♠. Gana A (valor = 4 + 4 = 8).

Al concluir los 9 trucos, supongamos que A ha capturado las siguientes cartas: A♣, A♠, 10♣, 10♠, K♣, K♠, Q♣, Q♠, J♣, J♠, 9♣, 9♠, 8♣, 8♠, 7♣, 7♠. La suma de valores es:
- Ases: 2 × 11 = 22
- Dieces: 2 × 10 = 20
- Reyes: 2 × 4 = 8
- Reinas: 2 × 3 = 6
- Jotas: 2 × 2 = 4
- Nueves, Ochos y Sietes: 0 puntos.
Total de puntos por bazas = **60**.

**Puntuación final de la mano**
- Jugador A: 50 (puntos de meld) + 60 (puntos de bazas) = 110.
- Jugador B: 0 (puntos de meld) + 0 (puntos de bazas) = 0.

Si la variante incluye 10 puntos por la última baza y A la ganó, su total asciende a **120**. El marcador acumulado después de esta primera mano sería A = 120, B = 0. La partida continuará hasta que alguno supere los 501 puntos.

### Términos clave
- **Palo:** Conjunto de cartas con el mismo símbolo (oros, copas, espadas, bastos).
- **Baza:** Conjunto de cartas jugadas en un mismo truco.
- **Triunfo:** Palo designado que supera a los demás en la jerarquía de la baza.
- **Meld (combinación):** Secuencia o pareja declarada antes de los trucos que otorga puntos adicionales.
- **Bela:** Pareja formada por el rey y la reina del palo de triunfo; vale 20 puntos.
- **Forehand:** Jugador que reparte y lidera el primer truco.

### Fuentes consultadas
- [Pagat – Bela](https://www.pagat.com/jass/bela.html)
- [Edgepedia – Bela](https://www.edgepedia.org/bela)
- [IGRE – Bela](https://igre.games/en/bela)

## Práctica

**Objetivo de la práctica**
Reproduce una mano completa de Bela utilizando una baraja física de 32 cartas. El ejercicio está diseñado para que el alumno interiorice la secuencia de preparación, el intercambio del siete de triunfo y la declaración de combinaciones, sin necesidad de un oponente real.

**Pasos a seguir**
1. **Configura la baraja**: Retira los 2‑6 de cada palo y baraja las 32 cartas restantes.
2. **Reparto inicial**: Distribuye 6 cartas a cada jugador (puedes usar a un compañero o simular al segundo jugador colocando sus cartas boca abajo).
3. **Determina el triunfo**: Voltea la siguiente carta; anótala como palo de triunfo.
4. **Intercambio**: Si posees el siete del triunfo, intercámbialo por la carta volteada. Anota este intercambio.
5. **Segundo reparto**: Da 3 cartas más a cada mano, completando 9 cartas.
6. **Declaración de combinaciones**: Busca la mejor secuencia y verifica la presencia de Bela. Anota los puntos obtenidos.
7. **Simulación de trucos**: Juega los 9 trucos siguiendo las reglas de seguimiento de palo y uso de triunfo. Registra quién gana cada baza y qué cartas se recogen.
8. **Recuento**: Suma los valores de las cartas capturadas y los puntos de las combinaciones. Añade 10 puntos si tu variante premia la última baza.
9. **Análisis**: Compara el total obtenido con el objetivo de 501 puntos. Reflexiona sobre decisiones clave (p.ej., cuándo usar el siete de triunfo o qué carta descartar).

**Registro de resultados**
Crea una tabla simple en papel o en una hoja de cálculo con las columnas: *Baza*, *Carta jugada por A*, *Carta jugada por B*, *Ganador*, *Valor de la baza*. Al final, suma los valores y escribe el total de puntos de la mano. Repite la práctica al menos tres veces, variando el palo de triunfo, para observar cómo cambian las decisiones tácticas.

**Consejos iniciales**
- Prioriza mantener cartas altas del palo de triunfo para controlar las bazas finales.
- Usa el siete de triunfo únicamente cuando la carta volteada tenga mayor valor que el siete que posees.
- Declara la secuencia más larga disponible; una secuencia de cuatro vale mucho más que dos secuencias de tres.

**Errores comunes a evitar**
- No seguir el palo cuando es posible; esto cede la baza al rival sin necesidad.
- Olvidar contar los puntos de la Bela antes de iniciar los trucos.
- Descuidar la última baza, que puede aportar puntos decisivos en algunas variantes.

Al concluir la práctica, el alumno habrá experimentado todo el flujo de una mano de Bela y podrá identificar los momentos críticos donde la toma de decisiones influye en la puntuación final.

## Comprobaciones

1. ¿Qué cartas valen puntos en la fase de recuento y cuántos puntos aporta cada una?
Respuesta: As = 11 puntos, 10 = 10 puntos, Rey = 4 puntos, Reina = 3 puntos, Jota = 2 puntos; el resto (9,8,7) no aporta puntos.
2. En una mano donde el jugador A declara una secuencia de cuatro cartas y la Bela, ¿cuántos puntos obtiene por esas combinaciones antes de contar las bazas?
Respuesta: La secuencia de cuatro cartas vale 50 puntos y la Bela vale 20 puntos, totalizando 70 puntos de combinaciones.

## Cierre

Con esta lección el alumno domina la mecánica completa de Bela, desde la preparación hasta el recuento de puntos. La siguiente lección introducirá otro juego de bazas con mayor número de jugadores, ampliando la experiencia estratégica sin abandonar el enfoque en combinaciones y puntuación.
