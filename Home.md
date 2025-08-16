# Entrega 1 - Introducción a IA

## Problema 1: Desarrollo de un agente de búsqueda

### Paso 1: Selección del problema
**Título:** Agente que navega automáticamente hacia frutas en un grid con celdas de hielo (rompibles).
  
  Inspirados en el clásico juego **Bad Ice Cream (Friv)**, planteamos un entorno simplificado basado en una **matriz** donde:

- El **jugador** se mueve automáticamente hacia la fruta más cercana.  
- Se utiliza el algoritmo **A\*** para encontrar el camino más corto.  
- El jugador puede **romper bloques de hielo** si es necesario. Romper hielo añade un **costo extra**.  
- Cada vez que se recoge una fruta, una nueva se genera en una posición aleatoria.  
- El agente imprime en consola la secuencia de movimientos realizada.  

Este escenario nos permite modelar un **agente de búsqueda informado** donde las decisiones dependen de los costos de movimiento y del uso de heurísticas.

**Descripción:**  
En un tablero 20×20, el jugador (agente) debe llegar a una fruta. Existen:

- **Celdas libres (costo 1)**.
- **Celdas de hielo (costo 2)**: se pueden atravesar, pero al pisarlas **se rompen** y pasan a ser libres.  
Cada vez que se recoge una fruta, aparece otra fruta en una celda libre aleatoria y el agente vuelve a planificar.

**Objetivo:** Minimizar el **costo total** (suma de costos por paso considerando penalización por hielo) hasta la fruta, repetir para varias frutas y registrar métricas.

---

### Paso 2: Justificación del algoritmo

### Comparación de Algoritmos

| Criterio              | BFS (Breadth First Search)                                | A* Search (con heurística Manhattan)                  |
|-----------------------|-----------------------------------------------------------|-------------------------------------------------------|
| **Completitud**       | ✔ Siempre encuentra una solución si existe.               | ✔ Siempre encuentra una solución si existe.           |
| **Optimalidad**       | ✔ Garantiza la solución óptima solo si todos los costos son iguales. | ✔ Garantiza la solución óptima con heurística admisible (Manhattan). |
| **Complejidad en memoria** | 🚨 Alta: almacena todos los nodos a nivel, lo que crece exponencialmente. | ⚡ Más eficiente: expande solo nodos prometedores gracias a la heurística. |
| **Complejidad temporal**   | 🚨 Exponencial en el peor caso.                      | ⚡ Menor que BFS: guiada por la heurística, evita explorar rutas irrelevantes. |
| **Escenarios con hielo**   | ❌ No distingue entre romper hielo o rodear (mal rendimiento). | ✔ Evalúa costos (1 vs 2) y decide romper o rodear de forma inteligente. |
| **Adecuado para el juego** | ❌ Poco práctico: demasiado lento y consume memoria. | ✅ Ideal: rápido, óptimo y maneja diferentes costos de movimiento. |

👉 **Conclusión:**  
Elegimos **A\*** porque:
- Es **óptimo** (encuentra siempre el camino más barato).  
- Maneja distintos **costos de acción** (caminar o romper hielo).  
- Requiere **menos memoria y tiempo** que BFS en este entorno.  
- La heurística Manhattan es **admisible y consistente**, garantizando eficiencia.  


---

### Paso 3: Definición del espacio de estados

**States (estados)**  
Un estado se representa como la posición del agente en el grid:
```text
state = (x, y)
```
> El mapa `grid[y][x]` mantiene la distribución actual de celdas (0 = libre, 1 = hielo). Al pisar hielo, esa celda se vuelve 0.

**Actions (acciones)**  
Movimiento a vecinos en 4 direcciones:
```python
ACTIONS = [(0,1), (0,-1), (1,0), (-1,0)]  # DOWN, UP, RIGHT, LEFT
```

**Result (modelo de transición)**  
```python
def result(state, action):
    x, y = state
    dx, dy = action
    return (x + dx, y + dy)
```

**Action cost (costo de acción)**  
```python
def action_cost(state, action, grid):
    x, y = result(state, action)
    if 0 <= x < COLS and 0 <= y < ROWS:
        return ICE_COST if grid[y][x] == 1 else 1
    return float("inf")  # movimiento inválido
```
- Mover a **libre**: costo 1  
- Mover a **hielo**: costo `ICE_COST` (= 2 en esta implementación)

**Esquema del espacio de estados (ejemplo ASCII)**  
```text
. . . # . . . . . .
. # . # . . . # . .
. # . . . # . # . .
. # # # . # . . . .
. . . F . . # # # .
. # . . . . . . . .
. # # # # . . # . .
. . . . . . . # . .
. S . . . . . # . .
. . . . . . . . . .
Leyenda: S = Start (agente), F = Fruta, . = libre, # = hielo
```

---

### Paso 4: Diseño de la heurística

**Heurística (Manhattan):**
```text
h(n) = |x_n - x_goal| + |y_n - y_goal|
```

**Origen:** distancia en grid con 4 movimientos.  
**Admisible:** Sí. No sobrestima el costo real porque el mínimo costo por paso es 1 y el hielo solo **aumenta** el costo.  
**Consistente:** Sí. Para cualquier transición 
```cmd
h(n) <= c(n, n') + h(n')    donde   c(n,n') >= 1
``` 
y la Manhattan disminuye como mucho 1 por paso.

---

### Presentación de resultados

**Qué reportamos por fruta:**
- **Camino encontrado**  
- **Número de nodos explorados**  
- **Tiempo de ejecución (ms)**  
- **Costo total del camino**  

**Ejemplo salida en consola:**
```cmd
Fruit #1 | Cost=6 | Explored nodes=7 | Time=0.08 ms
Path: [(5, 4), (4, 4), (3, 4), (2, 4), (1, 4), (0, 4)]

Fruit #2 | Cost=6 | Explored nodes=11 | Time=0.20 ms
Path: ...
```

---

## Conclusiones
- **A*** es completo y óptimo con heurística Manhattan (admisible/consistente).  
- El **costo de romper hielo** introduce decisiones interesantes (romper vs rodear).  
- La **instrumentación** permite evaluar calidad del plan (costo) y eficiencia (nodos, tiempo).  


---



