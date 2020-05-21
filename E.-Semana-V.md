**11/03**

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

### **¿Cuándo crear variables en el heap y cuándo en el stack?**

Usar heap cuando:

Necesito asignar largos bloques de memoria.

Usar la variable mucho tiempo.

Crear una estructura que crece dinámicamente.

Usar stack cuando:

Necesito guardar variables pequeñas.

No necesito que se ejecuten fuera de un método.

La variable no crece dinámicamente.

## **Ventajas y desventajes del Heap y Stack**

**Heap**

✔ El programador controla cuando asigna memoria

✔ El tamaño de la asignación de memoria es controlable

✘ Más trabajo porque el programador gestiona la memoria

✘ El programador puede provocar errores

**Stack** 

✔ Las variables dependen de la ejecución del método

✔ Eficiente en tiempo y espacio

✔ Evita daños colaterales


✘ Short lifetime: Solo existe en el scope del método

✘ No se puede comunicar entre quien hace el llamado y el método donde se crean las variables

![](https://image.slidesharecdn.com/functionswithheapandstack-140328021940-phpapp02/95/functions-with-heap-and-stack-25-638.jpg?cb=1395977550)


**Punteros** ☠ 

Hay muchas cosas que solo se pueden hacer con punteros. Cuando una variable se crea, se le asigna memoria a ésta. El puntero no almacena el valor de la variable, sino que solo la apunta. Almacena una referencia a otro valor, o sea, almacena la dirección de memoria de un valor en memoria.

**Cualquier puntero toma el mismo espacio: un entero.**

¿Cuántos bytes necesito para almacenar un puntero? 

Depende del lenguaje: 1 byte, 2 bytes, 4 bytes... Los que equivalgan a un entero en lenguaje.

**13/03**


**Modelos de UML:**

* Funcional
* Dinámico
* De objetos

Cada modelo compuesto por un set de diagramas. 

**Diagramas de casos de uso**

Un diagrama de casos de uso captura el comportamiento de un sistema, subsistema, clase o componente como le aparece a un usuario. Particiona el sistema en transacciones significativas a los usuarios.

![](https://www.researchgate.net/profile/Santiago_Linares/publication/270274910/figure/fig1/AS:295052099244041@1447357311000/Diagrama-de-Casos-de-Uso.png)

![](https://image.slidesharecdn.com/5-141216074042-conversion-gate02/95/use-case-diagram-12-638.jpg?cb=1418715767)

**Include:** Incluye los pasos de un caso en el otro. 




