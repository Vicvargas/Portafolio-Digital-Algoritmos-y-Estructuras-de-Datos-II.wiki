**19/02**

No hubo lecciones.



**21/02**

El profesor terminó de leernos el cronograma del curso y nos explicó el enunciado de la primera tarea corta.

# **Gestión de Memoria**

## ¿Qué es un sistema operativo? 

Un sistema operativo es una capa de software encima del hardware. Se encuentra en el ROM para evitar un problema de ejecución.

![](https://www.tutorialspoint.com/computer_fundamentals/images/operating_system.jpg)

 Entre sus funciones se encuentran:

* Proveer un API a los desarrolladores
* Administrar los recursos de la PC
* Gestionar los procesos
* Gestionar la memoria
* Gestionar los archivos y el disco
* Gestionar inputs y outputs

La parte del sistema operativo que gestiona la memoria es el Memory Manager. La forma en que gestionamos la memoria ha cambiado a través del tiempo para permitir el multiprogramming. 

## **Esquemas de gestión de memoria**

❆ **Sin abstracción de memoria:** El programa veía directamente a la memoria física y trabajaba con movimientos entre registros, lo cual complicaba mucho el hecho de poder realizar varios procesos a la vez. Una desventaja de este esquema es que los programas de usuario pueden dañar el SO con facilidad al acceder voluntaria o involuntariamente a direcciones de memoria incorrectas. Se podía lograr multiprogramming por medio de reubicación estática.

![](https://image.slidesharecdn.com/04administracindememoriav1-140918184630-phpapp02/95/so-administracin-de-memoria-11-638.jpg?cb=1551154995)

❆ **Abstracción de memoria (Bloque de direcciones):** Cada programa consigue una sección de la memoria solo para él. La desventaja de este esquema es que debíamos tener el programa cargado en memoria.

Características: 
* Registros base y límites.
* Reubicación dinámica: La instrucción que necesito, la obtengo.
* Se utilizaba la técnica swapping para lograr la multiprogramación.



❆ **Memoria virtual:** La memoria virtual se divide en páginas, las cuales son unidades de tamaño del espacio de direcciones virtuales. Las direcciones se asocian a memoria física, pero no necesariamente están en memoria para poder ejecutar el programa. Los programas hacen referencia a las direcciones virtuales; cuando no hay memoria virtual, la memoria se envía a la Memory Management Unity, la cual convierte direcciones de memoria virtuales en direcciones físicas.

# **Memory Management: Program level**

Cuando un programa está en ejecución se llama proceso. La forma en que está cargado en memoria varía según el lenguaje en el que estamos trabajando.

## **Memory Layout en C++**

![](https://1.bp.blogspot.com/--DbHJVG9YY8/XKBBfzMrwQI/AAAAAAAAAkY/b7AC1v1RZao5t5zqm7enpBuzbHcpTcuIACLcBGAs/s1600/memory%2B3.png)

### **Stack**

Sección del memory layout. Se comporta de forma LIFO.
Está compuesta por un set de stack frames y cada uno de estos es una llamada a una función. Cuando llamamos a una función, se crea un nuevo stack frame y se inserta al stack; cuando se hace un return, se quita un stack frame.

Cada stack frame contiene al menos uno de estos

* Variables dentro del método o función a llamar (variables automáticas).

* Línea de la función llamando (dónde hacer el return).

* Parámetros de la función que estoy llamando.

* El stack gestiona la memoria por usted. Es transparente.

* Cuando un stack frame sale del stack, todo el almacenamiento se libera automáticamente.

* Hay un límite conocido en el tamaño de las variables.

**El scope de las variables puede ayudar a entender cómo funciona el stack.**

### **Heap**

Sección de un proceso de memory layout. No se gestiona automáticamente, hay que tener cuidado.

Tenemos que interactuar directamente con el heap:

Allocate memory (asignar)

Deallocate/ free memory

Resize memory 

¿Cómo interactuar con el heap?
C provee un API:
* malloc ↘

            Asignan espacio

        
* calloc ↗

* realloc → Reasigna o edita espacio

* free → Libera espacio

![](https://support.novell.com/techcenter/articles/img/ana1997030103.gif)
_Memory leak example_
