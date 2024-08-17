# BACKTRAKING

## Definición
Es una técnica para resolver problemas que implican la construcción de soluciones paso a paso, retrocediendo cuando se determina que la solución parcial no puede llevar a una solución completa correcta.

Tenemos como ejemplos simples donde podemos aplicarlo, como resolver un rompecabezas, encontrar una ruta en un laberinto, o problemas de combinatoria.

## Estructura de un Algoritmo de Backtracking

* Exploración: explica cómo se intenta construir una solución paso a paso.
* Verificación: verifica en cada paso si la solución parcial está bien 
* Retroceso: se retrocede cuando una solución parcial no puede llevar a una solución completa, y continúa probando otras alternativas

![image](https://github.com/user-attachments/assets/30698acb-b960-4add-8292-8b124662307a)

Ejemplo Práctico: Sudoku
Sudoku es un rompecabezas numérico que consiste en una cuadrícula de 9x9, subdividida en 9 partes de 3x3. El objetivo es llenar la cuadrícula de modo que cada fila contenga los números del 1 al 9 sin repetir, cada columna contenga los números del 1 al 9 sin repetir. y cada una de las 9 partes de 3x3 contenga los números del 1 al 9 sin repetir.


## Estructura del Algoritmo de Backtracking para Sudoku
Busca una celda vacía: empieza buscando la primera celda vacía en la cuadrícula de Sudoku.

* Intentar un Número: Colocar un número del 1 al 9 en la celda vacía.
* Verificar la Validez: Verifica si el número colocado es válido y debe ser único en su fila, el único en su columna y el único en su región 3x3.
* Retroceso: Si el número es válido, se mueve a la siguiente celda vacía y se repite el proceso. Si no se encuentra un número válido, se retrocede a la celda anterior, se borra el número, y se intenta con otro número.
* Finalización: El algoritmo continúa hasta que la cuadrícula esté completamente llena o se determine que no hay solución.

## Implementación en código
![image](https://github.com/user-attachments/assets/92090dea-32b9-48f5-8f8e-fd5683e226ae)

## Comparación con otros Métodos

* Backtracking vs. Programación Dinámica:
Ya que cuando el problema necesita de buscar soluciones retrocediendo en un espacio de búsqueda grande. En cambio, la programación dinámica es mejor cuando se puede descomponer el problema en subproblemas, usando soluciones parciales para construir la solución final.

* Backtracking vs. Fuerza Bruta:
Backtracking es una mejora sobre la búsqueda por fuerza bruta, ya que evita explorar soluciones que claramente no pueden ser válidas.

## Conclusión:
* Backtracking es una técnica para resolver problemas que requieren la construcción de soluciones paso a paso y la exploración de posibilidades. A través de la exploración, verificación y el retroceso, el algoritmo puede navegar por grandes espacios de búsqueda, descartando soluciones no viables y concentrándose en aquellas que podrían llevar a una solución completa.

## Fuentes de consulta:
* GeeksforGeeks. (2024, Abril 17). Backtracking algorithm. GeeksforGeeks. https://www.geeksforgeeks.org/backtracking-algorithms/ 
* 2.4 Backtracking | Programación, refactoriza tu mente. (n.d.). https://docs.jjpeleato.com/algoritmia/backtracking 
* freeCodeCamp.org. (2021, Abril 28). Backtracking algorithms explained. https://www.freecodecamp.org/news/backtracking-algorithms-explained/ 
* Backtracking: exercises and theory. (n.d.). CodinGame. https://www.codingame.com/learn/backtracking
