# 🏗️ Vista Conceptual - Parqués Elemental

## 1. Introducción

La vista conceptual de Parqués Elemental permite comprender la organización general del videojuego, sus componentes principales y la manera en que interactúan para garantizar el funcionamiento del sistema.

El proyecto está desarrollado en Java y utiliza una arquitectura en capas que permite separar las responsabilidades de cada componente.

---

## 2. Arquitectura del sistema

El sistema utiliza una arquitectura dividida en tres capas principales:

### 2.1. Capa de Presentación

Es la encargada de proporcionar la interacción entre el usuario y el videojuego.

**Responsabilidades:**

- Mostrar el menú principal.
- Presentar el tablero de juego.
- Visualizar los dados y sus resultados.
- Mostrar los jugadores y sus fichas.
- Permitir la interacción mediante botones y eventos.

**Tecnología utilizada:** Java Swing.

### 2.2. Capa de Lógica de Negocio

Contiene las reglas y operaciones necesarias para el funcionamiento del parqués.

**Responsabilidades:**

- Gestionar los turnos de los jugadores.
- Validar los resultados de los dados.
- Controlar la salida de las fichas de la cárcel.
- Calcular los movimientos de las fichas.
- Gestionar las capturas y las casillas seguras.
- Determinar las condiciones de victoria.

### 2.3. Capa de Datos

Se encarga de gestionar el almacenamiento y la consulta de información del videojuego.

**Responsabilidades:**

- Guardar las estadísticas de las partidas.
- Registrar el historial de ganadores.
- Consultar los resultados almacenados.
- Gestionar la conexión con la base de datos local.

**Patrón utilizado:** DAO / DTO.

---

## 3. Componentes principales

| Componente | Descripción |
|---|---|
| Jugadores | Participantes de la partida, de 2 a 4 jugadores. |
| Tablero | Espacio donde se desarrolla el recorrido de las fichas. |
| Dados | Generan los valores aleatorios para los movimientos. |
| Fichas | Elementos que representan a cada jugador. |
| Sistema de turnos | Controla el orden de participación. |
| Sistema de reglas | Valida los movimientos, capturas y condiciones de juego. |
| Base de datos | Almacena estadísticas e historial de ganadores. |

---

## 4. Patrón DAO / DTO

El proyecto utiliza el patrón DAO (Data Access Object) y DTO (Data Transfer Object) para organizar el acceso y el transporte de información.

### DAO (Data Access Object)

Se encarga de realizar las operaciones de acceso a la base de datos, como guardar y consultar información.

### DTO (Data Transfer Object)

Permite transportar los datos entre los diferentes componentes del sistema de manera organizada.

---

## 5. Flujo general del sistema

1. El jugador ingresa al videojuego.
2. Configura la partida y selecciona los participantes.
3. El sistema prepara el tablero.
4. El jugador realiza el lanzamiento de los dados.
5. El sistema valida las reglas y los movimientos disponibles.
6. El jugador mueve sus fichas.
7. El sistema verifica capturas y condiciones de victoria.
8. Se actualiza el turno del siguiente participante.
9. Al finalizar la partida, se almacena el resultado y el ganador en la base de datos.

---

## 6. Tecnologías utilizadas

- Java.
- IntelliJ IDEA.
- Java Swing.
- JUnit.
- Patrón DAO / DTO.
- Base de datos local.

---

## 7. Conclusión

La arquitectura de Parqués Elemental permite organizar el videojuego mediante la separación de sus componentes, facilitando el mantenimiento, las pruebas y la gestión de información. La integración de Java Swing y el patrón DAO / DTO contribuye al desarrollo de una aplicación estructurada y funcional.