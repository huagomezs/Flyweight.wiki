# Taller Flyweight — El Ejército de Gunters del Rey Helado

## 1. Explicación del uso del patrón en el código

El problema que plantea el Rey Helado es clásico para Flyweight: crear un ejército de miles de pingüinos Gunter sin agotar la memoria. La clave está en separar lo que **se repite** (estado intrínseco) de lo que **es único por objeto** (estado extrínseco).

### Estado intrínseco vs. extrínseco

- **Intrínseco (compartido, vive dentro del Flyweight):** `type` y `sound` en la clase `Gunter`. Solo existen dos combinaciones posibles ("Normal" y "With Hat"), así que no tiene sentido duplicarlas millones de veces.
- **Extrínseco (único por instancia, vive fuera del Flyweight):** la posición `(x, y)` de cada pingüino. Esto sí cambia para cada uno y no se puede compartir.

### Las cuatro piezas del patrón en el código

1. **Flyweight — `Gunter`**
   Guarda únicamente el estado intrínseco (`type`, `sound`) y expone `makeSound(int x, int y)`, que recibe la posición como parámetro en vez de guardarla. Esto es lo que permite que un mismo objeto `Gunter` sea reutilizado por miles de posiciones distintas.

2. **Contexto — `GunterPosition`**
   Guarda el estado extrínseco (`x`, `y`) más una referencia al `Gunter` que le corresponde. Su método `activate()` simplemente delega en `gunter.makeSound(x, y)`, combinando en tiempo de ejecución lo compartido (el Gunter) con lo particular (la posición).

3. **Fábrica — `GunterFactory`**
   Mantiene el `pool` de Flyweights en un `HashMap<String, Gunter>`. Su método `getGunter(String type)` es el punto de control central: si el tipo ya existe en el mapa lo devuelve, y si no, crea uno nuevo y lo guarda. El contador `createdGunters` permite comprobar al final que solo se crearon 2 objetos `Gunter` (uno por tipo), sin importar cuántas posiciones se hayan generado.

4. **Cliente — `FlyweightMain`**
   Genera `GUNTER_COUNT` posiciones aleatorias alternando entre los dos tipos. En cada iteración pide el Gunter correspondiente a la fábrica (`factory.getGunter(type)`) en vez de instanciarlo directamente con `new`. Así, aunque se creen igual número de objetos `GunterPosition` (el contexto, que sí es liviano: dos `int` y una referencia), el número de objetos `Gunter` pesados se mantiene fijo en 2.

### Contraste con la versión sin Flyweight

En el paquete `NoFlyWeight`, la clase `CompleteGunter` mezcla en una sola instancia tanto el estado intrínseco (`type`, `sound`) como el extrínseco (`x`, `y`), sin fábrica ni reutilización. Cada llamada a `new CompleteGunter(...)` en `NoFlyweightMain` crea un objeto completamente independiente. El resultado es que se terminan creando tantos objetos "pesados" como pingüinos se simulen, en lugar de solo 2.

Esta comparación es exactamente la que exige el taller: misma cantidad de Gunters simulados en ambas versiones (el código usa la constante `GUNTER_COUNT` en los dos `Main`), midiendo memoria con `MemoryDisplay` antes y después de construir el ejército, para evidenciar numéricamente el ahorro que produce Flyweight.

> **Nota:** el código entregado usa `GUNTER_COUNT = 1000000` en ambas versiones (en vez de 100000 mencionado en el enunciado). Como el requisito clave es usar **la misma cantidad en ambas versiones** para que la comparación sea válida, esto se cumple; si el profesor pide exactamente 100000, basta con cambiar esa constante en los dos archivos `Main` antes de ejecutar.

---

## 2. Tabla de uso de memoria

> ⚠️ Estos valores debes obtenerlos ejecutando tú mismo `FlyweightMain` y `NoFlyweightMain` en tu máquina (yo no cuento con un JDK compatible en este entorno para compilar y correr tu proyecto — tus `.class` fueron compilados con una versión de Java más reciente que la disponible aquí). Abajo te dejo la tabla lista para pegar en la wiki y los pasos exactos para llenarla con datos reales.

| | Con Flyweight | Sin Flyweight |
|---|---|---|
| Objetos de gran tamaño (Flyweight/CompleteGunter creados) | *(valor de `factory.getCreatedGunters()`)* | *(valor de `army.size()`, = GUNTER_COUNT)* |
| Memoria consumida (MB) | *(memoryAfter − memoryBefore de `FlyweightMain`)* | *(memoryAfter − memoryBefore de `NoFlyweightMain`)* |

### Cómo obtener los datos reales

1. Compila y ejecuta cada versión por separado (correr las dos en la misma sesión de JVM distorsiona la medición):
   ```
   java flyweight.FlyweightMain
   java noflyweight.NoFlyweightMain
   ```
2. Cada programa ya imprime por consola exactamente lo que necesitas:
   - `Total Flyweight objects created` / `Total CompleteGunter objects created`
   - `Memory used before`, `Memory used after`
   - `Memory consumed` (ya calculado como la resta)
3. Copia esos tres números de cada ejecución a la fila correspondiente de la tabla de arriba.
4. Ejecuta cada versión 2–3 veces y usa el valor más consistente (la JVM y el recolector de basura pueden introducir algo de variación entre corridas).

### Qué esperar (para verificar que tus resultados tienen sentido)

- La fila de **objetos creados**: en Flyweight debe quedar fija en **2** (uno por tipo), sin importar `GUNTER_COUNT`; en la versión sin Flyweight debe ser igual a `GUNTER_COUNT`.
- La fila de **memoria consumida**: debería ser notoriamente mayor en la versión sin Flyweight, porque cada `CompleteGunter` carga campos que en la versión Flyweight solo existen una vez (en el pool) y se comparten por referencia.