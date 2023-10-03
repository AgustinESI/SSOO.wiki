# Tarea 1:

Resolución de la primera sesión de laboratorio.

Pasos:

1. Primero debemos clonar el repositorio a nuestro ordenador.
2. A continuación hay que compilar en nuestro ordenador el código fuente proporcionado:

   ```
   `g++ -g -fopenmp -o matmul matmul.cpp
   ```
3. Como se nos indica en el manual se debe adjuntar en el archivo "task1.txt" el resultado de la ejecución del programa.

   ```
   ./matmul
   ./matmul >> task1.txt
   ```
   Como resultado se obtiene el siguiente fragmento:

   ```
   03 October 2023 01:28:05 PM

   MATMUL:
     C = A * B.
     Order N                 = 300
     Elapsed seconds = 0.0805527
     C(100,100)  = 1

   Matmul:
     Normal end of execution.

   03 October 2023 01:28:05 PM
   ```

El resultado impreso por pantalla es:

![1 1](https://github.com/AgustinESI/SSOO/assets/73068658/1442daf2-16b1-46a3-b740-6c04e4e4daaf)
