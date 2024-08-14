# BACKTRAKING

## Definición
Es una técnica para resolver problemas que implican la construcción de soluciones paso a paso, retrocediendo cuando se determina que la solución parcial no puede llevar a una solución completa correcta.

Tenemos como ejemplos simples donde podemos aplicarlo, como resolver un rompecabezas, encontrar una ruta en un laberinto, o problemas de combinatoria.

## Estructura de un Algoritmo de Backtracking

Exploración: explica cómo se intenta construir una solución paso a paso.
Verificación: verifica en cada paso si la solución parcial está bien 
Retroceso: se retrocede cuando una solución parcial no puede llevar a una solución completa, y continúa probando otras alternativas
Ejemplo Práctico: Sudoku
Sudoku es un rompecabezas numérico que consiste en una cuadrícula de 9x9, subdividida en 9 partes de 3x3. El objetivo es llenar la cuadrícula de modo que cada fila contenga los números del 1 al 9 sin repetir, cada columna contenga los números del 1 al 9 sin repetir. y cada una de las 9 partes de 3x3 contenga los números del 1 al 9 sin repetir.


## Estructura del Algoritmo de Backtracking para Sudoku
Busca una celda vacía: empieza buscando la primera celda vacía en la cuadrícula de Sudoku.
Intentar un Número: Colocar un número del 1 al 9 en la celda vacía.
Verificar la Validez: Verifica si el número colocado es válido y debe ser único en su fila, el único en su columna y el único en su región 3x3.
Retroceso: Si el número es válido, se mueve a la siguiente celda vacía y se repite el proceso. Si no se encuentra un número válido, se retrocede a la celda anterior, se borra el número, y se intenta con otro número.
Finalización: El algoritmo continúa hasta que la cuadrícula esté completamente llena o se determine que no hay solución.

## Implementación en código 
#include <iostream>
using namespace std;

// Función para imprimir el tablero de Sudoku
void imprimirTablero(int tablero[9][9]) {
    for (int fila = 0; fila < 9; fila++) {
        for (int col = 0; col < 9; col++) {
            cout << tablero[fila][col] << " ";
        }
        cout << endl;
    }
}

// Función para verificar si un número es válido en una celda dada
bool esValido(int tablero[9][9], int num, int fila, int col) {
    // Verifica la fila
    for (int x = 0; x < 9; x++) {
        if (tablero[fila][x] == num) {
            return false;
        }
    }

    // Verifica la columna
    for (int x = 0; x < 9; x++) {
        if (tablero[x][col] == num) {
            return false;
        }
    }

    // Verifica la subcuadrícula de 3x3
    int inicioFila = fila - fila % 3;
    int inicioCol = col - col % 3;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (tablero[i + inicioFila][j + inicioCol] == num) {
                return false;
            }
        }
    }

    return true;
}

// Función recursiva que resuelve el Sudoku utilizando Backtracking
bool resolverSudoku(int tablero[9][9]) {
    int fila, col;
    bool vacio = false;

    // Busca una celda vacía (denotada por 0)
    for (fila = 0; fila < 9; fila++) {
        for (col = 0; col < 9; col++) {
            if (tablero[fila][col] == 0) {
                vacio = true;
                break;
            }
        }
        if (vacio) {
            break;
        }
    }

    // Si no hay celdas vacías, el Sudoku está resuelto
    if (!vacio) {
        return true;
    }

    // Intenta colocar números del 1 al 9 en la celda vacía
    for (int num = 1; num <= 9; num++) {
        if (esValido(tablero, num, fila, col)) {
            // Coloca el número en la celda
            tablero[fila][col] = num;

            // Recursivamente intenta resolver el resto del tablero
            if (resolverSudoku(tablero)) {
                return true;
            }

            // Si no funciona, retrocede (backtrack)
            tablero[fila][col] = 0;
        }
    }

    // Si ningún número funciona, retorna false
    return false;
}

int main() {
    // Ejemplo de un Sudoku parcialmente completado
    int tablero[9][9] = {
        {5, 3, 0, 0, 7, 0, 0, 0, 0},
        {6, 0, 0, 1, 9, 5, 0, 0, 0},
        {0, 9, 8, 0, 0, 0, 0, 6, 0},
        {8, 0, 0, 0, 6, 0, 0, 0, 3},
        {4, 0, 0, 8, 0, 3, 0, 0, 1},
        {7, 0, 0, 0, 2, 0, 0, 0, 6},
        {0, 6, 0, 0, 0, 0, 2, 8, 0},
        {0, 0, 0, 4, 1, 9, 0, 0, 5},
        {0, 0, 0, 0, 8, 0, 0, 7, 9}
    };

    if (resolverSudoku(tablero)) {
        cout << "Sudoku resuelto exitosamente:" << endl;
        imprimirTablero(tablero);
    } else {
        cout << "No se encontró una solución para el Sudoku." << endl;
    }

    return 0;
}

