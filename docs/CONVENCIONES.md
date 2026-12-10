# Convenciones de código

Reglas que sigue todo el código dentro del repositorio

## Convenciones y estilos

| Elemento                            | Convención                        | Ejemplo                                 |
| --------                            | ----------                        | -------                                 |
| Carpetas                            | `kebab-case` con prefijo numérico | `07-recursividad/`                      |
| Archivos `.c` y `.h`                | `snake_case` con prefijo numérico | `02_paso_por_referencia.c`              |
| Variables y funciones               | `snake_case`                      | `int total_alumnos;`                    |
| Constantes, macros y valores `enum` | `UPPER_SNAKE_CASE`                | `#define MAX_ARREGLO 30`                |
| Tipos (`typedef`)                   | `PascalCase`                      | `Pila`, `Nodo`, `Alumno`                |
| Funciones de un TDA                 | prefijo del módulo                | `pila_crear`, `pila_push`               |
| Header guards                       | `NOMBRE_H`                        | `#ifndef PILA_H`                        |
| Apuntadores                         | `*` junto al nombre               | `int *ptr;`                             |
| Booleanos                           | `<stdbool.h>`                     | `bool encontrado = false;`              |

- Identificadores y nombres de archivo en español, sin acentos, sin `ñ` y sin espacios.
- Estructura de carpetas: `NN-tema/NN-subtema/archivo.c`, por ejemplo `07-recursividad/04-recursividad-arreglos/02_maximo_recursivo.c`.

## Reglas generales

- Estándar C17 y cero warnings con `-Wall -Wextra -Wpedantic`.
- Sangría de 4 espacios, llaves de estilo K&R.
- Las llaves se pueden omitir solo si el cuerpo es una sola sentencia en una sola línea. Son obligatorias si alguna rama de un `if`/`else` tiene más de una sentencia, si hay `if` anidados o si la sentencia ocupa más de una línea.
- Una declaración por línea y todas las variables inicializadas.
- Sin números mágicos: los valores con significado deben establecerse en `#define`, `enum` o `const`.
- Revisar el valor que pueda retornar `scanf`, `fopen` y `malloc`.
- `main` regresa `EXIT_SUCCESS` o `EXIT_FAILURE` (provenientes de `<stdlib.h>`).
- Cada `malloc` debe tener su `free` correspondiente.

## Compilación

Los ejecutables van en la carpeta `build/` que Git ignora.

```bash
# Crear el directorio de ejecutables
mkdir -p build

# Compilar el código en C
gcc -std=c17 -Wall -Wextra -Wpedantic -g archivo.c -o build/archivo

# Ejecutar el archivo
./build/archivo
```

## Documentación de código

Para comentar y documentar los códigos usar comentarios estilo _Doxygen_:

### Encabezado de cada archivo

```c
/**
 * @file     02_paso_por_referencia.c
 * @brief    Compara el paso de parámetros por valor y por referencia.
 *
 * Tema:     Modularidad > Paso de parámetros
 * Compilar: gcc -std=c17 -Wall -Wextra -Wpedantic -g 02_paso_por_referencia.c -o build/02_paso_por_referencia
 * Ejecutar: ./build/02_paso_por_referencia
 */
```

### Funciones

```c
/**
 * @brief  Inserta un elemento en el tope de la pila.
 * @param  pila   Pila destino (no debe ser NULL).
 * @param  valor  Valor a insertar.
 * @return true si se insertó; false si la pila estaba llena.
 * @note   Complejidad: O(1) tiempo, O(1) espacio.
 */
bool pila_push(Pila *pila, int valor);
```

## Comentarios dentro del código

Explican el *por qué*, no el *qué*:

```c
// Mal: incrementa i
// Bien: se empieza en 1 porque arreglo[0] guarda el total de elementos
for (int i = 1; i <= arreglo[0]; i++) {
    printf("%d\t", arreglo[i]);
}
```
