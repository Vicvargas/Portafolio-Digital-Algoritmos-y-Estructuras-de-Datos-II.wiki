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




