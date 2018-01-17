# Recursividad

Es un método usual de simplificación de un problema complejo es la división de este en subproblemas del mismo tipo, lo que conocemos como divide y vencerás.

También podemos decir que la recursividad es una forma de atajar y solventar problemas y que consiste en funciones que se llaman a sí mismas, evitando el uso de bucles y otros iteradores.

La mayoría de los lenguajes de programación dan soporte a la recursión permitiendo a una función llamarse a sí misma desde el texto del programa.

## Algoritmos Recursivos

Un algoritmo recursivo es un algoritmo que expresa la solución de un problema en términos de una llamada a sí mismo. La llamada a sí mismo se conoce como llamada recursiva o recurrente.

Las claves para construir un subprograma recurrente son:
* Cada llamada recurrente se debería definir sobre un problema de menor complejidad (algo más fácil de resolver).
* Ha de existir al menos un caso base para evitar que la recurrencia sea infinita.

Algo que debemos tener en cuenta es que es frecuente que los algoritmos recurrentes sean más ineficientes en tiempo que los iterativos aunque suelen ser mucho más breves en espacio.

Otra cosa importante a tener en cuenta es que, cada vez que se hace una llamada a una función desde otra función (aunque sea a sí misma), se crea una nueva entrada en la pila de llamadas del intérprete. Ésta tiene un espacio limitado por lo que puede llegar un punto en el que si se hacen demasiadas se sature y se produzca un error. 

Además, hay que tener mucho cuidado con la condición de parada. Ésta se refiere a la condición que se debe comprobar para determinar que ya no se harán más llamadas a la función. Es en ese momento en el que empiezan a devolverse los valores hacia "arriba", retornando a la llamada original.

Tenemos algunos casos donde hemos usado recursividad como:
* Factorial.
* Fibonacci.
* Torres de Hanói.
* Búsqueda Binaria.
* Lista Enlazada.
* Árboles Binarios.