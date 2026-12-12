---
schemaVersion: 1
id: 54bcda4a-36ed-415a-8e7c-b6f86d7183ea
sequence: 35
course: juegos-naipes
stepId: french-tarot
title: French Tarot
publishedAt: 2026-12-12T17:53:01.188Z
generationDate: 2026-12-12
summary: Reglas completas del French Tarot para cuatro jugadores, con objetivo
  del tomador, fases de puja, reparto, juego de bazas y cálculo de puntuación,
  incluyendo ejemplos detallados y consejos prácticos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 42b7a8337bfc515957b7832ca778546c052cd3e88eebb445c18fb9c43e09a993
---

## Por qué ahora

El French Tarot es uno de los juegos de bazas más estructurados y estratégicos de la tradición europea. Después de haber explorado juegos de parejas y de captura, este paso introduce la gestión de un contrato, la valoración de cartas especiales y la necesidad de adaptar la jugada a un objetivo numérico. Dominar el Tarot permite comprender mecánicas de apuestas de puntos y de control del juego que aparecen en muchas variantes de bazas, ampliando la visión del alumno sobre la diversidad de sistemas de puntuación. Además, su baraja de 78 cartas ofrece un reto distinto sin requerir conocimientos previos de juegos de tarot adivinatorio.

## Explicación y ejemplo

### Ficha del juego
- **Nombre:** French Tarot
- **Número de jugadores:** 4
- **Baraja:** Tarot francés de 78 cartas (21 triunfos numerados del 1 al 21, el *Excuse* y cuatro palos tradicionales de 14 cartas cada uno: picas, corazones, diamantes y tréboles). Cada palo contiene rey (K), reina (Q), caballero (C), jota (J) y numerales del 10 al 1.
- **Cartas retiradas:** Ninguna; se utilizan la baraja completa.
- **Objetivo:** El tomador debe alcanzar al menos la cantidad de puntos establecida por el número de *oudlers* que posea (56, 51, 41 o 36) y superar a los tres defensores. Los defensores buscan impedir que el tomador alcance esa cifra.
- **Valores de carta:** K = 4½ puntos, Q = 3½, C = 2½, J = 1½, resto = ½ punto. Los *oudlers* (1‑de‑trump, 21‑de‑trump y *Excuse*) también valen 4½ puntos.
- **Jerarquía de triunfos:** 21 > 20 > … > 2 > 1 > palo liderado. Dentro de cada palo la jerarquía es K > Q > C > J > 10 > … > 1.
- **Dirección de juego:** Antihoraria durante la puja y la fase de juego.
- **Quién comienza:** El jugador a la derecha del repartidor inicia la puja; el tomador, una vez elegido, inicia la primera baza.
- **Obligaciones:** El tomador debe tomar el *chien* (las 6 cartas boca abajo) y, según la variante, incorporarlas y descartar la misma cantidad de cartas al mismo nivel de valor. Los jugadores deben seguir el palo liderado si poseen carta del mismo; si no, pueden jugar un triunfo o cualquier otra carta.
- **Reposición:** No hay reposición durante la partida; todas las cartas permanecen en manos o en el *chien*.
- **Excepciones y desempates:** El *Excuse* puede jugarse en cualquier momento, pero no gana ni pierde la baza; el jugador que lo jugó recupera la carta al final de la baza. En caso de empate en puntos al final de la mano, el tomador pierde el contrato.

### Preparación
1. Barajar la baraja completa y repartir 18 cartas a cada jugador (72 cartas). 2. Colocar las 6 cartas restantes boca abajo formando el *chien*.
3. Cada jugador observa su mano; el *Excuse* se trata como cualquier otra carta para efectos de conteo, pero su uso está regulado.

### Fase de puja
- La puja se realiza antihoraria, comenzando por el jugador a la derecha del repartidor. Las ofertas posibles son: **Petite** (valor base), **Pousse**, **Garde**, **Garde sans**, **Garde contre**. Cada oferta implica un multiplicador de puntuación: 1×, 2×, 4×, 6× respectivamente.
- El jugador que haga la oferta más alta se convierte en **tomador** y asume la responsabilidad de cumplir el objetivo de puntos.

### Incorporación del *chien*
- El tomador recoge las 6 cartas del *chien*.
- Puede incorporarlas directamente a su mano y descartar 6 cartas al mismo nivel de valor (por ejemplo, descartando 6 cartas de bajo valor o combinando con *oudlers*). Las cartas descartadas forman la **carta de descarte** y quedan fuera de juego.

### Juego de bazas
1. El tomador lidera la primera baza.
2. Cada jugador sigue el palo liderado si tiene carta del mismo; si no, puede jugar un triunfo o cualquier carta.
3. La baza la gana la carta más alta del palo liderado, salvo que se haya jugado un triunfo; el triunfo más alto siempre gana.
4. El *Excuse* puede jugarse en cualquier momento; no gana la baza y el jugador que lo jugó recupera la carta al final de la baza, pero pierde el turno de jugar otra carta.
5. El ganador de la baza recoge las cartas y lidera la siguiente.

### Final de la mano y puntuación
- Tras 18 bazas, se procede al recuento.
- Cada jugador suma los puntos de sus bazas según los valores indicados.
- Se determina cuántos *oudlers* posee el tomador (1‑de‑trump, 21‑de‑trump, *Excuse*). Según ese número, el objetivo de puntos es:
  - 3 *oudlers*: 36 puntos
  - 2 *oudlers*: 41 puntos
  - 1 *oudler*: 51 puntos
  - 0 *oudlers*: 56 puntos
- Se calcula la **diferencia**: puntos obtenidos − objetivo. Si la diferencia es positiva, el tomador gana; si es negativa, pierde.
- La puntuación final del tomador es **(25 + |diferencia|) × multiplicador**. Las bonificaciones se añaden después:
  - **Poignée** (mano con al menos 10 triunfos) aporta 20 × multiplicador.
  - **Petit au bout** (el 1‑de‑trump gana la última baza) aporta 10 × multiplicador.
  - **Chelem** (tomador gana todas las bazas) aporta 200 × multiplicador (si se anuncia) o 100 × multiplicador (si se logra sin anuncio).

### Ejemplo legal
Supongamos una partida con los siguientes datos simplificados (solo se muestran los puntos relevantes):
- Tomador declara **Garde** (multiplicador = 2).
- Tras la partida, el tomador tiene 2 *oudlers* (21‑de‑trump y *Excuse*). Por lo tanto, el objetivo es 41 puntos.
- Recuento de puntos del tomador: K (4½) + Q (3½) + C (2½) + J (1½) + 10 cartas menores (0,5 cada una) = 4,5 + 3,5 + 2,5 + 1,5 + 5 = 17 puntos de cartas numeradas + 4,5 + 4,5 (dos *oudlers*) = 26 puntos.
- Se añaden los valores de las demás cartas ganadas (supongamos 20 puntos adicionales de bazas menores). Total = 46 puntos.
- Diferencia = 46 − 41 = 5 puntos positivos.
- Puntuación base = (25 + 5) × 2 = 60.
- El tomador también obtuvo una **Poignée** (10 triunfos) que vale 20 × 2 = 40 puntos adicionales.
- No hubo *Petit au bout* ni chelem.
- Puntuación final del tomador = 60 + 40 = 100 puntos. Los tres defensores pierden la mitad de esa cantidad cada uno (50 puntos).

Este ejemplo muestra cómo cada componente (objetivo de *oudlers*, multiplicador, bonificaciones) influye en el resultado final.

### Consejos iniciales y errores comunes
- **Conocer los *oudlers* antes de la puja**: evaluar la probabilidad de obtenerlos en el *chien* ayuda a decidir el contrato.
- **Gestión del *chien***: descartar cartas de bajo valor y conservar los triunfos aumenta la capacidad de controlar bazas.
- **Uso del *Excuse***: jugarlo para evitar perder una baza importante y recuperarlo después es una táctica segura.
- **Evitar sobreestimar la fuerza del mano**: un contrato alto con pocos triunfos conduce a pérdidas mayores por el multiplicador.
- **Control de la última baza**: intentar ganar la última con el *Petit* solo cuando la probabilidad es alta, pues el fallo resta la bonificación.

### Diferencias regionales principales
- En algunas regiones de Francia, el *chien* se reparte en 3 cartas y el tomador debe descartar 3 en lugar de 6.
- En la variante suiza, el *Excuse* puede ser usado como triunfo bajo ciertas condiciones, lo que altera ligeramente la estrategia de juego.
- En la versión belga, se utilizan diferentes bonificaciones por *Poignée* y *Petit au bout*.

Fuentes consultadas: [The Joker House – French Tarot Rules](https://thejokerhouse.com/en/card-games/french-tarot-rules), [The Joker House – Content](https://thejokerhouse.com/en/content/119-french-tarot-rules), [Pointster – French Tarot](https://pointster.app/games/french-tarot).

## Práctica

#### Tarea práctica individual
1. Reúne una baraja de Tarot francés completa y separa 6 cartas para formar el *chien*.
2. Reparte 18 cartas a ti mismo, simulando el rol de tomador, y coloca el *chien* al margen.
3. Anota cuántos *oudlers* aparecen en tu mano y en el *chien*. Decide si incorporar o descartar según la variante de 6‑carta *chien*.
4. Registra la composición de tu mano después del descarte: número de triunfos, cartas altas de palo y cartas de bajo valor.
5. Simula 5 bazas en solitario siguiendo las reglas de seguir palo y triunfar, anotando qué carta gana cada baza y por qué.
6. Al final de las 5 bazas, suma los puntos de las cartas ganadas y calcula la diferencia respecto al objetivo de puntos correspondiente al número de *oudlers* que poseas.
7. Aplica el multiplicador de un contrato de **Garde** (2×) y añade una bonificación ficticia de **Poignée** si tienes al menos 10 triunfos.
8. Escribe el cálculo completo, mostrando paso a paso cómo llegas a la puntuación final.
Esta práctica permite interiorizar la valoración de cartas, la influencia del *chien* y la mecánica de cálculo sin necesidad de otros jugadores.

#### Revisión de la tarea
- Verifica que el recuento de puntos respete los valores indicados (½ punto por carta numérica, 1½ por J, etc.).
- Comprueba que la diferencia se calcule siempre como **puntos obtenidos – objetivo**.
- Asegúrate de aplicar el multiplicador y las bonificaciones en el orden indicado.

Al completar la tarea, el alumno habrá experimentado el flujo completo del juego y podrá identificar los puntos críticos donde la estrategia afecta el resultado.

#### Preguntas de auto‑evaluación
- ¿Cómo afecta la presencia de los *oudlers* al objetivo de puntos?
- ¿Qué decisiones de descarte son más ventajosas cuando el *chien* contiene varios triunfos?

#### Registro de observaciones
Mantén un pequeño cuaderno de notas con cada mano simulada para comparar diferentes decisiones de descarte y su impacto en la puntuación final.

#### Próxima práctica recomendada
Repite la simulación con un contrato de **Garde Sans** (multiplicador = 4) y observa la variación de riesgo y recompensa.

## Comprobaciones

1. En una partida de French Tarot con 2 *oudlers*, ¿cuál es el objetivo de puntos que debe alcanzar el tomador?
Respuesta: 41 puntos.
2. Si el tomador obtiene 48 puntos y su contrato es **Garde** (multiplicador = 2), ¿cuál es su puntuación final sin bonificaciones?
Respuesta: (25 + (48 − 41)) × 2 = (25 + 7) × 2 = 64 puntos.

## Cierre

El dominio del French Tarot sienta las bases para comprender juegos con contratos y bonificaciones variables. En la siguiente lección se abordará un juego de bazas con mecanismo de anuncio de mano, ampliando la gestión de alianzas y la estrategia de puntuación.
