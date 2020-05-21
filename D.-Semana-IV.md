**04/03**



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
















**06/03**


Esta fue la fecha de entrega de la tarea corta, la cual consistía en la realización de un aplicación cliente-servidor en la cual se pudiera probar el algoritmo de Dijkstra.