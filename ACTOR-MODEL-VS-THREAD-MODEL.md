# 1.1) Thread
## **¿Qué es un thread?**
El concepto de hilos, como flujo secuencial de control, se remonta al menos al sistema de tiempo compartido de Berkeley en 1965. Sólo entonces se les llama hilos, pero procesos, estos procesos interactúan a través de variables compartidas, semáforos y similares. Max Smith hizo un prototipo de una implementación de subprocesos en Multics alrededor de 1970, utilizando múltiples pilas en un proceso pesado para admitir compilaciones en segundo plano, donde básicamente un hilo es una ruta de ejecución dentro de un proceso, donde un proceso puede contener varios subprocesos. 
## **¿Qué es un Multiproceso?** 
A los subprocesos también se conocen como procesos ligeros, donde la idea es lograr el paralelismo dividiendo un proceso en múltiples subprocesos, la computación paralela es el proceso de dividir un problema más grande en partes más pequeñas, independientes y a menudo similares que pueden ejecutarse simultáneamente mediante múltiples procesadores que se comunican a través de la memoria compartida, cuyos resultados se combinan en un algoritmo general cuando se completa una parte.

![](https://jarroba.com/wp-content/uploads/2014/05/Threads_Un_unico_hilo.png)

# 1.2) Actor Model 
## ****