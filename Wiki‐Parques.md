# 🎲 Wiki Parqués Elemental

## 1. Introducción

Parqués Elemental es un videojuego basado en el tradicional juego de mesa parqués. Permite que entre 2 y 4 jugadores participen en una partida local, utilizando dados para avanzar sus fichas por el tablero y competir por llegar a la meta.

El objetivo principal es conseguir que todas las fichas de un jugador completen el recorrido establecido antes que las de sus oponentes.

---

## 2. Objetivo del juego

El objetivo es lograr que todas las fichas de un jugador lleguen a la meta, utilizando los resultados de los dados y aplicando correctamente las reglas del parqués.

Los participantes deben planificar sus movimientos, aprovechar las oportunidades de captura y proteger sus fichas en las casillas seguras.

---

## 3. Participantes

El videojuego permite una modalidad multijugador local con las siguientes características:

- Mínimo de 2 jugadores.
- Máximo de 4 jugadores.
- Cada participante cuenta con un nombre y un color asignado.
- Los jugadores participan mediante turnos consecutivos.

---

## 4. Mecánicas del juego

### 4.1. Lanzamiento de dados

El sistema incorpora dos dados por turno que generan valores aleatorios.

Los resultados determinan las posibilidades de movimiento de las fichas y permiten evaluar las reglas especiales del juego.

### 4.2. Lanzamiento de dobles

Cuando los dos dados muestran el mismo valor, se presenta una situación de dobles.

El sistema debe reconocer este resultado y aplicar las condiciones correspondientes según las reglas del juego.

### 4.3. Salida de la cárcel

Las fichas comienzan en la cárcel y deben cumplir las condiciones establecidas para ingresar al tablero.

Una de las condiciones contempladas es obtener un 5 en los dados.

### 4.4. Movimiento de fichas

Los jugadores utilizan los resultados de los dados para desplazar sus fichas por el recorrido del tablero.

El sistema valida cada movimiento para evitar avances incorrectos y garantizar el cumplimiento de las reglas.

### 4.5. Captura de fichas

Cuando una ficha cae en una casilla ocupada por una ficha rival y esta no es una casilla segura, se produce una captura.

La ficha del jugador contrario regresa automáticamente a la cárcel.

### 4.6. Casillas seguras

Son espacios especiales del tablero en los que las fichas cuentan con protección frente a las capturas de los rivales.

El sistema debe reconocer estas casillas y validar los movimientos realizados sobre ellas.

### 4.7. Gestión de turnos

El videojuego administra la participación de los jugadores de manera secuencial.

Al finalizar una jugada o cuando no existen movimientos válidos, el sistema determina quién debe jugar a continuación.

---

## 5. Condición de victoria

Un jugador gana cuando consigue introducir todas sus fichas en la meta, completando el recorrido del tablero.

Cuando el sistema detecta que un participante ha ganado:

- Finaliza la partida.
- Identifica al ganador.
- Registra el resultado.
- Almacena la información en la base de datos local.

---

## 6. Registro de partidas

Parqués Elemental incorpora un sistema de persistencia de datos mediante el patrón DAO / DTO.

Este sistema permite almacenar información relacionada con:

- Estadísticas de las partidas.
- Historial de ganadores.
- Resultados de las partidas finalizadas.

La información se conserva en una base de datos local para permitir su consulta posteriormente.

---

## 7. Tecnologías del videojuego

- Java.
- Java Swing.
- IntelliJ IDEA.
- Arquitectura en capas.
- Patrón DAO / DTO.
- JUnit.
- Base de datos local.

---

## 8. Descripción final

Parqués Elemental busca ofrecer una experiencia digital basada en las reglas tradicionales del parqués, integrando una interfaz gráfica, mecánicas de juego, gestión de turnos y almacenamiento de información mediante herramientas de desarrollo de software.