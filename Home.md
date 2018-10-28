Bienvenidos al segundo proyecto de Algoritmos y Estructuras de Datos 1. En este repositorio se va a estar trabajando en un proyecto llamado Game Of Sorts. Los integrantes de este proyecto son Kevin Acevedo, Kennet Mora, Saymon Astua y Ronny Santamaria. Se va a estar trabajando en el lenguaje de programacion Java.
														                                                Estructuras de datos utilizadas

Arbol AVL:
El árbol AVL toma su nombre de las iniciales de los apellidos de sus inventores, Georgii Adelson-Velskii y Yevgeniy Landis. Lo dieron a conocer en la publicación de un artículo en 1962, («Un algoritmo para la organización de la información»).
Los árboles AVL están siempre equilibrados de tal modo que para todos los nodos, la altura de la rama izquierda no difiere en más de una unidad de la altura de la rama derecha o viceversa. Gracias a esta forma de equilibrio (o balanceo), la complejidad de una búsqueda en uno de estos árboles se mantiene siempre en orden de complejidad O(log n). El factor de equilibrio puede ser almacenado directamente en cada nodo o ser computado a partir de las alturas de los subárboles.
Para conseguir esta propiedad de equilibrio, la inserción y el borrado de los nodos se ha de realizar de una forma especial. Si al realizar una operación de inserción o borrado se rompe la condición de equilibrio, hay que realizar una serie de rotaciones de los nodos.
Para efectos del proyecto el árbol AVL se implementó en la forma la cual se organizan los dragones dentro de la pantalla, estos aparecen como un árbol lo mejor balanceado posible, el árbol AVL se ordena por edades.

Arbol B:
La idea tras los árboles-B es que los nodos internos deben tener un número variable de nodos hijo dentro de un rango predefinido. Cuando se inserta o se elimina un dato de la estructura, la cantidad de nodos hijo varía dentro de un nodo. Para que siga manteniéndose el número de nodos dentro del rango predefinido, los nodos internos se juntan o se parten. Dado que se permite un rango variable de nodos hijo, los árboles-B no necesitan rebalancearse tan frecuentemente como los árboles binarios de búsqueda auto-balanceables.
Para mostrar en la interfaz gráfica los dragones ordenados por nombre se utilizó esta estructura, esto con el fin de mostrar una cantidad considerable de elementos en un espacio un poco más reducido.

Arbol Binario:
Los árboles binarios son estructuras de datos muy similares a las listas doblemente enlazadas, en el sentido que tienen dos punteros que apuntan a otros elementos, pero no tienen una estructura lógica de tipo lineal o secuencial como aquellas, sino ramificada.  Tienen aspecto de árbol, de ahí su nombre.
Un árbol binario es una estructura de datos no lineal en la que cada nodo puede apuntar a uno o máximo a dos nodos. También se suele dar una definición recursiva que indica que es una estructura compuesta por un dato y dos árboles. En pantalla se muestra un árbol binario donde cada padre tiene sus dos respectivos hijos, estos se ven ordenados por familias.

Estructuras Lineales de java: 
Proporciona matrices dinámicas en Java. Sin embargo, puede ser más lento que las matrices estándar, pero puede ser útil en programas donde se necesita mucha manipulación en la matriz. Esta estructura de datos se le dió uso cuando se debían ordenar a los dragones ya sea por edad, velocidad, familia o por nombre, esto con el fin de hacer el ordenamiento más rápido.
															                                           Algoritmos de ordenamiento
Insertion Sort:
Este es uno de los métodos más sencillos. En el Isertion Sort el primer elemento de la matriz se considera "ordenado", incluso si se trata de una matriz o un arreglo desordenado. En este algoritmo cada elemento se verifica con los anteriores, lo que resulta en una lista de salida ordenada en crecimiento. Con cada iteración, el algoritmo de clasificación elimina un elemento a la vez y encuentra la ubicación adecuada dentro de la matriz o el arreglo en la parte "ordenada"  y lo inserta allí. Las iteraciones continúan hasta que toda la matriz está ordenada. 
Se le envía en los parámetros de la función las velocidades de recarga de fuego de los dragones, este algoritmo lo ordena del más rápido al más lento o viceversa, el algoritmo lo ordena de forma ascendente o descendente de forma aleatoria.

Quick Sort:
Es un método de ordenamiento recursivo y en lenguajes en dónde no se permite la recursividad esto puede causar un retraso significativo en la ejecución del quicksort. Su tiempo de ejecución es de n log2(n) en promedio. El algoritmo trabaja de la siguiente forma:
Elegir un elemento de la lista de elementos a ordenar, al que llamaremos pivote.
Resituar los demás elementos de la lista a cada lado del pivote, de manera que a un lado queden todos los menores que él, y al otro los mayores. Los elementos iguales al pivote pueden ser colocados tanto a su derecha como a su izquierda, dependiendo de la implementación deseada. En este momento, el pivote ocupa exactamente el lugar que le corresponderá en la lista ordenada.
La lista queda separada en dos sublistas, una formada por los elementos a la izquierda del pivote, y otra por los elementos a su derecha.
Repetir este proceso de forma recursiva para cada sublista mientras éstas contengan más de un elemento. Una vez terminado este proceso todos los elementos estarán ordenados.
El algoritmo QuickSort recibe en los parámetros para ordenar las edades de los dragones y este la ordena de forma ascendente o descendente de manera aleatoria luego de ejecutarse la cantidad de veces necesarias para que este ordene la lista se muestran en pantalla según como se hayan ordenado.

Selection Sort:
El método de ordenamiento por selección consiste en encontrar el menor de todos los elementos del arreglo e intercambiarlo con el que está en la primera posición. Luego el segundo mas pequeño, y así sucesivamente hasta ordenar todo el arreglo. 
A este algoritmo se le envía en los parámetros la edad de los dragones que están presentes en la pantalla y este los ordena de forma aleatoria de mayor a menor o de menor a mayor.

Bibliografía:
http://ict.udlap.mx/people/ingrid/Clases/IS211/Ordenar.html
https://es.wikipedia.org/wiki/Quicksort
https://es.wikipedia.org/wiki/%C3%81rbol_AVL
https://es.wikipedia.org/wiki/%C3%81rbol-B
http://files.raxlazo.webnode.es/200000018-531fe541ab/Arbol%20B.pdf
https://www.geeksforgeeks.org/arraylist-in-java/