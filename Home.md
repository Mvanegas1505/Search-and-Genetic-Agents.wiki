# Entrega 1 - Introducción a IA

## Problema 1: Desarrollo de un agente de búsqueda

### 1. Descripción del Problema
Inspirados en el clásico juego **Bad Ice Cream (Friv)**, planteamos un entorno simplificado basado en una **matriz** donde:

- El **jugador** se mueve automáticamente hacia la fruta más cercana.  
- Se utiliza el algoritmo **A\*** para encontrar el camino más corto.  
- El jugador puede **romper bloques de hielo** si es necesario. Romper hielo añade un **costo extra**.  
- Cada vez que se recoge una fruta, una nueva se genera en una posición aleatoria.  
- El agente imprime en consola la secuencia de movimientos realizada.  

Este escenario nos permite modelar un **agente de búsqueda informado** donde las decisiones dependen de los costos de movimiento y del uso de heurísticas.

---

### 2. Representación del Estado
Un estado se define como una tupla:
```cmd
S = (pos_jugador, pos_fruta, mapa)
```

 **pos_jugador**: coordenadas actuales del jugador.  
- **pos_fruta**: coordenadas de la fruta objetivo.  
- **mapa**: matriz con casillas libres, bloques de hielo y paredes.  

---

### 3. Operadores de Estado
- **Moverse**: arriba, abajo, izquierda, derecha (costo = 1).  
- **Romper hielo**: permite atravesar un bloque (costo = 3).  
- **Recolectar fruta**: finaliza el objetivo actual.  

---

### 4. Función de Costo
C(acción) =
1 -> si se mueve a una celda vacía
3 -> si debe romper un bloque de hielo

yaml
Copiar
Editar

---

### 5. Estrategia de Búsqueda
Usamos **A\*** con heurística de distancia Manhattan:

h(n) = |x_jugador - x_fruta| + |y_jugador - y_fruta|

yaml
Copiar
Editar

Esto asegura encontrar el camino más corto considerando los costos de movimiento.

---

### 6. Ejecución del Agente
Ejemplo de movimientos impresos en consola:

```cmd
Jugador en (0,0)
Fruta en (3,4)
Camino encontrado: [(0,0), (1,0), (2,0), (2,1), (3,1), (3,2), (3,3), (3,4)]
Acciones: Abajo → Abajo → Derecha → Abajo → Derecha → Derecha → Derecha
Fruta recolectada!
Nueva fruta en (5,2)
7. Resultados Experimentales
Métricas consideradas:
Número de nodos explorados.

Costo del camino.

Comparación entre caminos con y sin romper hielo.

Ejemplo de tabla de resultados simulados:

Escenario	Nodos Explorados	Costo Total
Libre	20	8
Con Hielo	45	15
Con Mucho Hielo	120	34

Ejemplo de gráfico (renderizado externo con R/Python):

