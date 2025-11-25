
# Ta-Te-Ti 5x5 - Number One

## Autores

- **Santiago Luna**
- **Martin Sanchez** 
- **Nicolas Fernandez**
- **Ivo Guiliano Capetto**
- **Joaquin Grosso**

---

## Descripción del Proyecto

Este repositorio contiene el servidor y la lógica de IA para un juego de Ta-Te-Ti (tic-tac-toe) en un tablero **5x5**. El objetivo es formar **4 fichas en línea** (horizontal, vertical o diagonal) para ganar.

El proyecto implementa una IA fuerte basada en el algoritmo **Minimax con poda alfa-beta**, capaz de evaluar movimientos estratégicos y tomar decisiones óptimas contra jugadores humanos o máquina.

---

## Características principales

- **Tablero 5x5**: Mayor complejidad y estrategia que el 3x3 tradicional.
- **IA con Minimax**: Búsqueda exhaustiva de movimientos con poda alfa-beta para optimizar el rendimiento.
- **Evaluación heurística**: Puntuación basada en la cantidad de fichas alineadas y posiciones de defensa.
- **Servidor Express.js**: API REST con endpoints para consultar movimientos y verificar ganador.
- **Suite de tests**: Cobertura de casos principales con Jest.

---

## Cómo ejecutar

### 1. Instalar dependencias

```powershell
npm install
```

### 2. Ejecutar los tests

```powershell
npm test
```

Esto ejecutará la suite completa de tests en `tateti.test.js` verificando:
- Detección correcta del jugador actual
- Ganador en filas, columnas y diagonales
- Validez de movimientos de la IA

### 3. Iniciar el servidor

```powershell
npm start
```

O manualmente:

```powershell
node tateti5x5.js
```

El servidor escucha en `http://localhost:3001`

---

## API Endpoints

### GET `/`
Verifica que el servidor esté funcionando.

**Respuesta:**
```json
"Servidor Ta-Te-Ti 5x5 con IA fuerte funcionando ✔️"
```

### GET `/check`
Verifica el estado del juego.

**Parámetros:**
- `board` (string): Array JSON de 25 valores (0=vacío, 1=X, 2=O)

**Respuesta:**
```json
{ "ganador": 1 }
```

### GET/POST `/move`
Obtiene el mejor movimiento de la IA.

**Parámetros (GET):**
- `board` (string): Array JSON de 25 valores
- `player` (opcional, int): 1 o 2 (si no se especifica, se detecta automáticamente)

**Body (POST):**
```json
{ "board": [...], "player": 1 }
```

**Respuesta:**
```json
{ "movimiento": 12 }
```

---

## Estructura del código

- **`tateti5x5.js`**: Servidor Express y lógica de IA (Minimax, evaluación de tablero).
- **`tateti.test.js`**: Tests unitarios con Jest.
- **`package.json`**: Dependencias y scripts.
- **`Dockerfile`**: Configuración para ejecutar en contenedor.

---

## Algoritmo de decisión

1. **Minimax con poda alfa-beta**: Explora el árbol de juego hasta profundidad 5.
2. **Evaluación de líneas**: Puntúa combinaciones potenciales de 4 fichas.
3. **Detección de ganador**: Verifica filas, columnas y diagonales para encontrar 4 en raya.
4. **Toma de decisión**: Selecciona el movimiento con la puntuación más alta.

---

## Requisitos

- **Node.js** v14+
- **npm** o **yarn**

---

## Despliegue con Docker

```powershell
docker build -t tateti-numberone .
docker run -p 3001:3001 tateti-numberone
```

---

## Licencia

Proyecto educativo - Universidad Provincial de Córdoba (UPC)