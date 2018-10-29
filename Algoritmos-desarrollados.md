
## Insertion Sort:
Este es uno de los métodos más sencillos. En el Isertion Sort el primer elemento de la lista se considera "ordenado", incluso si se trata de una lista o un arreglo desordenado. En este algoritmo cada elemento se verifica con los anteriores, lo que resulta en una lista de salida ordenada en crecimiento. Con cada iteración, el algoritmo de clasificación elimina un elemento a la vez y encuentra la ubicación adecuada dentro de la lista o el arreglo en la parte "ordenada"  y lo inserta allí. Las iteraciones continúan hasta que toda la lista está ordenada. 
Se le envía en los parámetros de la función un arraylist de los dragones, este algoritmo lo ordena del más rápido al más lento o viceversa, el algoritmo lo ordena de forma ascendente o descendente de forma aleatoria.

***

## Quick Sort:
Este algoritmo ordena un ArrayList que contiene elementos de tipo dragón, los dragones se ordenan de acuerdo a su atributo edad.
Es un método de ordenamiento recursivo . Su tiempo de ejecución es de n log2(n) en promedio. El algoritmo trabaja de la siguiente forma:
Elegir un elemento de la lista de elementos a ordenar, al que llamaremos pivote.
Resituar los demás elementos de la lista a cada lado del pivote, de manera que a un lado queden todos los menores que él, y al otro los mayores. Los elementos iguales al pivote pueden ser colocados tanto a su derecha como a su izquierda, dependiendo de la implementación deseada. En este momento, el pivote ocupa exactamente el lugar que le corresponderá en la lista ordenada.
La lista queda separada en dos sublistas, una formada por los elementos a la izquierda del pivote, y otra por los elementos a su derecha.
Repetir este proceso de forma recursiva para cada sublista mientras éstas contengan más de un elemento. Una vez terminado este proceso todos los elementos estarán ordenados.


***

## Selection Sort:
El método de ordenamiento por selección consiste en encontrar el menor de todos los elementos del arreglo e intercambiarlo con el que está en la primera posición. Luego el segundo más pequeño, y así sucesivamente hasta ordenar todo el arreglo. 
Este algoritmo recorre un ArrayList en el cual se encuentran elementos de tipo dragón y los ubica en una posición de tal manera, que se ordena ascendente o decendentemente  a cada uno de los dragones según su atributo edad que tienen.

***

## AsignarPos:
Dentro de esta clase se encuentran dos métodos:
### lineal: 
Lo que hace este algoritmo es recibir un ArrayList con elementos tipo molde, el cual la recorre asignándoles posiciones en "x" y "y" a cada elemento de la lista, para posteriormente graficar los dragones en pantalla. El fin de este método es representar gráficamente un arreglo por medio de columnas 

### jerárquicas: 
Lo que hace este algoritmo es recibir un ArrayList con elementos tipo molde, el cual la recorre asignándoles posiciones en "x" y "y" a cada elemento de la lista, para posteriormente graficar los dragones en pantalla. El fin de este método es representar gráficamente una estructura jerárquica por a manera de una pirámide o árbol inclinado.

***
## Rest Items:
Esta clase es la encargada de hacer todo lo relacionado con la obtención y edición de datos de la Rest Api, se implemento con  Apache tomcat por el motivo a que desarrollamos todo el proyecto en netbeans el cual ya tiene el plugins de apache y genera el código básico para trabajarlos, también la información que hay en Internet sobre liberty es poca lo cual ocasiono un conflicto y la mejor forma de resolverlo es buscar un modelo similar con eficiencia y estructura similar que es apache, mediante dos métodos principalmente:
### GET:
Este método lo que hace es retornar los elementos clase molde que contiene la Rest Api, esto mediante un archivo xml
### POST:
Este método se encarga de editar la lista de elementos clase moldes y realizando operaciones sobre estos elementos.

***

Bibliografía:
http://ict.udlap.mx/people/ingrid/Clases/IS211/Ordenar.html
https://es.wikipedia.org/wiki/Quicksort