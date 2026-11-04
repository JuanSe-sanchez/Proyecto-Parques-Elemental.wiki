## 1. Historias de Usuario (HU)

Las historias de usuario describen las funcionalidades del sistema desde la perspectiva de las personas que utilizarán el videojuego.

### HU-01: Configuración de partida

**Como** jugador, quiero configurar una nueva partida seleccionando la cantidad de participantes y sus nombres, para iniciar el juego con la estructura correcta.

**Criterios de aceptación:**

- Dado que estoy en el menú principal.
- Cuando selecciono 4 jugadores y asigno sus nombres y colores.
- Entonces se genera el tablero de parqués listo para iniciar el turno del primer jugador.

### HU-02: Lanzamiento de dados

**Como** jugador, quiero lanzar los dados en mi turno para obtener los valores numéricos que determinarán mis opciones de movimiento.

**Criterios de aceptación:**

- Dado que es mi turno.
- Cuando hago clic en el botón de lanzar dados.
- Entonces el sistema genera dos números aleatorios y los muestra visualmente en pantalla.

### HU-03: Movimiento de fichas

**Como** jugador, quiero mover mis fichas por el tablero según el resultado de los dados, respetando las casillas de seguro y llegada.

**Criterios de aceptación:**

- Dado que lancé los dados y obtuve un número válido.
- Cuando selecciono la ficha que quiero mover.
- Entonces el sistema avanza las casillas correspondientes y valida si entra en zona segura.

### HU-04: Captura de fichas

**Como** jugador, quiero capturar fichas contrarias al caer en su misma casilla, para enviarlas de regreso a su cárcel.

**Criterios de aceptación:**

- Dado que una de mis fichas se desplaza.
- Cuando cae en la casilla ocupada por un rival fuera de zona segura.
- Entonces la ficha contraria es regresada automáticamente a su cárcel.

### HU-05: Reglas de salida de la cárcel

**Como** jugador, quiero que el sistema valide las reglas para salir de la cárcel, como sacar dobles o un número específico, para poder poner en juego mis fichas.

**Criterios de aceptación:**

- Dado que tengo fichas en la cárcel.
- Cuando lanzo los dados y no cumplo la condición requerida.
- Entonces el sistema me impide mover y pasa el turno.

### HU-06: Historial de partidas

**Como** usuario o administrador, quiero que el sistema guarde el historial de partidas ganadas al finalizar el juego, para consultar estadísticas recientes.

**Criterios de aceptación:**

- Dado que la partida ha finalizado porque un jugador metió todas sus fichas.
- Cuando el juego detecta la victoria.
- Entonces guarda el resultado y el nombre del ganador mediante el patrón DAO/DTO.

---

## 4. Objetivo de los requerimientos

Definir las funcionalidades, condiciones técnicas y criterios de aceptación necesarios para desarrollar Parqués Elemental, garantizando una experiencia de juego organizada, funcional y acorde con las reglas tradicionales del parqués.