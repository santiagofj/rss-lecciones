---
schemaVersion: 1
id: bf13cf99-7d13-455a-b7c3-1bfc404631c4
sequence: 55
course: juegos-naipes
stepId: twenty-five
title: Twenty‑Five
publishedAt: 2027-01-01T10:49:16.475Z
generationDate: 2027-01-01
summary: Twenty‑Five es un juego de bazas para cuatro o seis jugadores que forma
  parejas alternas. Cada baza vale cinco puntos y la partida concluye cuando una
  pareja alcanza o supera los veinticinco puntos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 11a0d952e5f1b5d79bcad1eddf63ab9f2d063492938d818a2826a6752b182f57
---

## Contexto y fundamentos

Twenty‑Five, también conocido como *Spoil Five*, es un juego de bazas originario de Irlanda que se ha extendido a otras regiones de habla inglesa. Se sitúa en la categoría de juegos de captura por valor de carta, sin elementos de azar más allá del reparto inicial. El objetivo del paso actual del temario es proporcionar al alumno un juego que permita practicar la toma de decisiones en el momento de jugar una baza, la gestión de la pareja y el conteo de puntuación, todo dentro de una estructura sencilla pero con particularidades de rango que difieren del orden tradicional. El alumno ya maneja conceptos de truco, conga, canasta, rummy y escoba; por ello se enfatiza la novedad de la jerarquía de los triunfos y la regla de robo del as de triunfo, que introducen decisiones estratégicas adicionales. La descripción que sigue se basa en fuentes especializadas ([Card Rules Plus](https://cardrulesplus.com/games/twenty-five)), ([Pagat](https://www.pagat.com/spoil5/25.html)) y ([Denexa](https://www.denexa.com?p=1898)).

## Desarrollo

#### Ficha del juego

- **Número de jugadores**: 4 o 6, formando parejas sentadas alternadamente (A‑C‑E y B‑D‑F).  
- **Baraja**: 52 cartas estándar, sin retirar ninguna.  
- **Objetivo**: ser la primera pareja que alcance o supere 25 puntos. Cada baza ganada otorga 5 puntos a la pareja del ganador.  
- **Valor de las cartas**: en el palo de triunfo la jerarquía es atípica: el 5 es la carta más alta, seguido del Jack y del As de corazones. En los palos negros (picas y tréboles) el 2 es la carta más alta y el 10 la más baja. En los palos rojos que no son triunfo (diamantes y corazones cuando no son triunfo) el orden tradicional (As > Rey > Reina > Jack > 10 > 9 … > 2) se mantiene.  
- **Dirección de juego**: en sentido horario.  
- **Quién comienza**: el jugador a la izquierda del repartidor inicia la primera baza.  
- **Obligaciones**: seguir el palo si se posee; si no, se puede jugar un triunfo o descartar cualquier otra carta.  
- **Reposición**: no hay reposición de cartas durante la mano.  
- **Excepciones y desempates**: en caso de que dos cartas tengan el mismo rango dentro del mismo palo (situación imposible bajo la jerarquía descrita), la primera jugada gana la baza.

#### Preparación

1. Se baraja la baraja completa y se reparte a cada jugador cinco cartas en dos fases (primero tres, luego dos).  
2. La carta que queda inmediatamente bajo el mazo se voltea y determina el palo de triunfo.  
3. Si algún jugador posee el As del palo de triunfo, tiene la opción de robar esa carta antes de iniciar el juego; al hacerlo, descarta una carta cualquiera de su mano para mantener cinco cartas.

#### Turnos (Desarrollo de la mano)

- El jugador que lleva la baza elige cualquier carta para iniciar.  
- Cada jugador, en sentido horario, debe **seguir el palo** si tiene al menos una carta de ese palo.  
- Si no posee cartas del palo liderado, puede **jugar un triunfo** (carta del palo determinado) o **descartar** cualquier carta de otro palo.  
- La baza la gana la carta de mayor rango del palo liderado, salvo que se haya jugado al menos un triunfo; en ese caso, la baza la gana el triunfo de mayor rango según la jerarquía especial descrita.  
- El ganador de la baza anota 5 puntos para su pareja y lidera la siguiente baza.

#### Final de la mano y puntuación

- Tras cada baza se actualiza el marcador de la pareja ganadora.  
- Cuando, al concluir una baza, una pareja alcanza o supera los 25 puntos, el juego finaliza inmediatamente; no es necesario jugar las bazas restantes.  
- La puntuación se registra en múltiplos de 5, por lo que la partida puede terminar con 25, 30 o más puntos según la última baza.

#### Ejemplo completo

Supongamos una partida de cuatro jugadores (A, B, C, D) con parejas A‑C y B‑D. Después del reparto, el palo de triunfo es **corazones** y la carta visible es el 7 de corazones.

| Jugador | Mano (5 cartas) |
|---------|-----------------|
| A | 5♥, J♥, A♣, 9♠, 2♦ |
| B | K♥, 3♣, 10♠, 2♠, Q♦ |
| C | 5♣, 7♥, 4♦, J♠, 6♣ |
| D | A♥, 5♠, 9♦, K♣, 8♥ |

El As de corazones (A♥) está en la mano de D; D decide robar la carta de triunfo (7♥) y descarta el 8♥, manteniendo cinco cartas.

**Primera baza**: A lidera con **5♥** (el 5 de triunfo, carta más alta). Todos los jugadores deben seguir corazones si pueden.
- B no tiene corazones, juega **K♥** (trump de rango bajo). 
- C tiene 7♥, juega **7♥** (trump de rango medio). 
- D, tras haber tomado la carta de triunfo, juega **A♥** (trump de rango bajo respecto al 5 y J). 
La baza la gana A porque el 5♥ es la carta más alta del triunfo según la jerarquía especial. A anota 5 puntos y lidera la siguiente baza.

**Segunda baza**: A juega **J♥** (segundo triunfo más alto). 
- B vuelve a descartar **10♠**. 
- C juega **J♠** (no puede seguir corazones). 
- D juega **5♠** (no tiene corazones). 
El triunfo J♥ supera cualquier descarte; A gana nuevamente y suma otros 5 puntos (total 10).

**Tercera baza**: A, sin triunfos, lidera con **A♣**. 
- B sigue con **3♣**. 
- C juega **5♣**. 
- D juega **K♣**.  
En el palo de tréboles, la jerarquía tradicional se aplica; el As de tréboles (A♣) es la carta más alta, por lo que A gana la baza y suma otros 5 puntos (total 15).

Continuando de esta forma, supongamos que la cuarta baza la gana C con **7♥** (trump) y la quinta baza la gana B con **K♥** (trump). Cada victoria añade 5 puntos a la pareja correspondiente. Al finalizar la sexta baza, la pareja A‑C ha alcanzado 25 puntos (tres bazas) y la partida se declara terminada, aunque queden cartas sin jugar.

Este ejemplo muestra claramente cómo la regla del 5 de triunfo altera la estrategia: poseer esa carta garantiza la captura de la primera baza, independientemente de las otras cartas. Además, el robo del As de triunfo permite a un jugador mejorar su mano antes del inicio, una decisión que debe sopesarse frente a la posible pérdida de una carta valiosa.

#### Errores comunes y su corrección

- **No seguir el palo**: si un jugador posee al menos una carta del palo liderado y juega otro, la baza se considera inválida; el resto de la partida debe volver al estado previo a esa jugada y el jugador infractor pierde la baza.
- **Confusión de jerarquía**: olvidar que el 5 de triunfo está por encima del As y del Jack genera decisiones subóptimas. Es útil memorizar la secuencia **5 > J > A** para triunfos y **2 > … > 10** para los palos negros.
- **Olvidar el robo del As**: el jugador que posee el As de triunfo a menudo pasa por alto la posibilidad de cambiarlo por la carta expuesta, lo que reduce su capacidad de control del juego.

#### Convenciones de mesa

- **Anunciar el palo de triunfo** al voltear la carta (por ejemplo, "corazones son triunfo").  
- **Indicar el robo del As** con la frase "robo el as de triunfo" antes de jugar la primera baza.  
- **Declarar la carta líder** al iniciar cada baza ("lidero con 5 de corazones").  
- **Contar puntos en voz alta** al finalizar cada baza para evitar desacuerdos.

#### Diferencias regionales principales

En algunas regiones de Irlanda se utiliza un objetivo de 24 puntos en lugar de 25, y la jerarquía del triunfo puede variar (el 5 sigue siendo la carta más alta, pero el orden de los demás triunfos es 10‑J‑Q‑K‑A). Estas variantes no alteran la estructura básica del juego y se mencionan únicamente como referencia.

---

### Cierre

Twenty‑Five complementa el recorrido de juegos de bazas al introducir una jerarquía de triunfo no tradicional y la mecánica de robo del As de triunfo, lo que exige al jugador una planificación anticipada y un control preciso de la pareja. El dominio de este juego refuerza los conceptos de seguimiento de palo, valoración de bazas y conteo de puntos, pilares esenciales para la comprensión de los juegos de cartas posteriores del curso.

## Cierre

En síntesis, Twenty‑Five ofrece una experiencia de juego de bazas estructurada y estratégica que se integra coherentemente en el programa de descubrimiento de juegos de naipes. La regla del 5 de triunfo y la posibilidad de robar el As de triunfo introducen decisiones tácticas que amplían la competencia del alumno en la gestión de parejas y en el cálculo de puntuación, preparando el terreno para los retos de los juegos siguientes sin romper la continuidad del recorrido.
