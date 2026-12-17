# Introducción a los ciclos

Abre index.html para ejecutar los ejemplos.

## Preguntas de la guía

1. Si se elimina el incremento de flexiones, el contador se queda en 0. La condición 0 < 5 siempre se cumple, el robot repite la flexión indefinidamente y nunca llega al mensaje final.
2. Con vuelta < 3 y empezando en 1, solo se imprimen las vueltas 1 y 2. Cuando el contador llega a 3, la condición falla.
3. Con vuelta >= 3, la primera comparación es 1 >= 3. Es falsa y el cuerpo no se ejecuta. El mensaje posterior al ciclo sí aparece.

## Sean la computadora

El procesador lee las instrucciones y evalúa la condición. La memoria actualiza el contador y la pantalla escribe únicamente la última columna.

### For · Completar cuatro rondas de entrenamiento

| Procesador | Memoria antes → después | Pantalla |
|---|---|---|
| 1 <= 4 | 1 → 2 | Ronda 1 completada |
| 2 <= 4 | 2 → 3 | Ronda 2 completada |
| 3 <= 4 | 3 → 4 | Ronda 3 completada |
| 4 <= 4 | 4 → 5 | Ronda 4 completada |
| 5 <= 4 es falso | 5, sale del ciclo | Entrenamiento terminado |

### While · Mover un robot mientras tenga energía

Cada movimiento consume tres unidades. Se imprime el saldo después del movimiento.

| Procesador | Memoria antes → después | Pantalla |
|---|---|---|
| 12 > 0 | 12 → 9 | Batería restante: 9 |
| 9 > 0 | 9 → 6 | Batería restante: 6 |
| 6 > 0 | 6 → 3 | Batería restante: 3 |
| 3 > 0 | 3 → 0 | Batería restante: 0 |
| 0 > 0 es falso | 0 | Robot apagado |