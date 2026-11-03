# 📋 Requerimientos del Sistema - Parqués Elemental

## 1. Requerimientos Funcionales (RF)

Los requerimientos funcionales describen las acciones y servicios que debe ofrecer el videojuego para garantizar su correcto funcionamiento.

| ID | Descripción | Criterio de verificación |
|---|---|---|
| RF-01 | El sistema debe permitir configurar una partida local para un número de 2 a 4 jugadores, asignando un color y nombre a cada participante. | Iniciar la partida y comprobar que cada jugador esté asociado correctamente a su color y turno en el tablero. |
| RF-02 | El sistema debe incluir una función de lanzamiento de dados aleatorios (dos dados por turno), evaluando reglas de dobles y salidas. | Lanzar los dados y verificar que se muestre el valor numérico correspondiente en pantalla de forma aleatoria. |
| RF-03 | El sistema debe calcular y validar los movimientos, pasos obligatorios y la entrada a las zonas seguras o meta según las reglas del parqués. | Intentar mover una ficha y verificar que el sistema valide el avance exacto según el valor obtenido en los dados. |
| RF-04 | El sistema debe detectar automáticamente cuando una ficha caiga en la misma casilla que una ficha rival (fuera de seguros) y regresarla a su cárcel. | Capturar una ficha contraria y comprobar que esta regrese automáticamente a su casilla de origen o cárcel. |
| RF-05 | El sistema debe gestionar el flujo de turnos de manera secuencial, pasando al siguiente participante al finalizar la jugada o si no hay movimientos válidos. | Realizar un movimiento o pasar turno y verificar que este pase automáticamente al siguiente jugador de la lista. |
| RF-06 | El sistema debe registrar las estadísticas de la partida terminada y el historial de ganadores usando el patrón DAO/DTO con una base de datos local. | Finalizar una partida, consultar el registro y verificar que el ganador y los datos generales queden guardados en la base de datos. |

---

## 2. Requerimientos No Funcionales (RNF)

Los requerimientos no funcionales establecen las condiciones técnicas, de rendimiento y calidad que debe cumplir el sistema.

| ID | Descripción | Criterio de verificación |
|---|---|---|
| RNF-01 | El sistema debe estar desarrollado íntegramente en Java y ejecutarse sobre la Máquina Virtual de Java (JVM). | Compilar y ejecutar el proyecto en un entorno compatible como IntelliJ IDEA. |
| RNF-02 | La interfaz gráfica del tablero debe construirse utilizando Swing, con un diseño visual intuitivo, limpio y adaptado para ventanas de escritorio. | Redimensionar la ventana y comprobar que los paneles y el tablero se visualicen correctamente sin distorsiones graves. |
| RNF-03 | El código fuente debe estructurarse bajo una arquitectura en capas (Presentación, Lógica de Negocio y Datos) para asegurar el desacoplamiento. | Revisar la estructura de paquetes y verificar la separación entre vistas, controladores y modelos. |
| RNF-04 | El sistema debe implementar pruebas unitarias mediante JUnit para verificar los componentes críticos de la lógica de juego y reglas de dados. | Ejecutar las pruebas unitarias y comprobar que todas pasen correctamente. |
| RNF-05 | Las validaciones de movimiento y la actualización gráfica del tablero no deben superar un tiempo de respuesta de 0.5 segundos. | Realizar jugadas consecutivas y medir el tiempo de respuesta visual. |
| RNF-06 | Los datos de configuración de la partida y las estadísticas almacenadas mediante DAO/DTO deben mantenerse seguros y accesibles de manera local. | Consultar la base de datos después de cerrar la aplicación y verificar que la información persista correctamente. |

---

## 3. Historias de Usuario (HU)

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