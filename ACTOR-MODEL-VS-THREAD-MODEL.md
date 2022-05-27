# 1) Thread
## **1.1) ¿Qué es un thread?**
El concepto de hilos, como flujo secuencial de control, se remonta al menos al sistema de tiempo compartido de Berkeley en 1965. Sólo entonces se les llama hilos, pero procesos, estos procesos interactúan a través de variables compartidas, semáforos y similares. Max Smith hizo un prototipo de una implementación de subprocesos en Multics alrededor de 1970, utilizando múltiples pilas en un proceso pesado para admitir compilaciones en segundo plano, donde básicamente un hilo es una ruta de ejecución dentro de un proceso, donde un proceso puede contener varios subprocesos. 
## **1.2) ¿Qué es un Multiproceso?** 
A los subprocesos también se conocen como procesos ligeros, donde la idea es lograr el paralelismo dividiendo un proceso en múltiples subprocesos, la computación paralela es el proceso de dividir un problema más grande en partes más pequeñas, independientes y a menudo similares que pueden ejecutarse simultáneamente mediante múltiples procesadores que se comunican a través de la memoria compartida, cuyos resultados se combinan en un algoritmo general cuando se completa una parte.

![](https://jarroba.com/wp-content/uploads/2014/05/Threads_Un_unico_hilo.png)

# 2) Actor Model 
## **2.1)¿Qué es un Actor Model?**
Actor Model es un modelo conceptual de computación concurrente que apareció en 1973, El cual define un conjunto de pautas generales sobre cómo los componentes del sistema deben interactuar en un entorno informático concurrente. 

Un actor en el modelo de actor es una unidad básica de computación que puede realizar las siguientes operaciones. 
* Crear otro actor
* Enviar un mensaje 
* Especificar cómo manejar el siguiente mensaje

<img src="https://miro.medium.com/max/1400/1*A76nsnCTxuq1wdByXyCh8g.jpeg" height="500px" width="600px"/> 

### Pros y Contras de Actor Model:
**Pros:**
* Es fácil de escalar
* Tolerancia a las fallas
* Distribución geográfica
* Podemos evitar muchos problemas de concurrencia

**Contra:**
* Cuando se comparte el estado, los actores son susceptibles a interbloqueos y buzones de correo


### Las implementaciones más conocidas del modelo actor son Akka y Erlang.

### **2.2)¿Qué es un Actor Akka?**

Akka está escrito en Scala, con enlaces de lenguaje proporcionados tanto para Scala como para Java, donde el enfoque de Akka para el manejo de la concurrencia se basa en el Actor Model.

<img src="https://banner2.cleanpng.com/20180602/wqw/kisspng-akka-play-framework-actor-model-reactive-programmi-program-logo-5b129ea0af5822.8102374715279469127182.jpg" height="50px" width="150px"/> 

### **2.3)¿Qué es un Actor Erlang?**

Erlang es un lenguaje y plataforma diseñado por Ericsson, cuyo alcance es soportar computación distribuida, en tiempo real y tolerante a fallas.

<img src="https://upload.wikimedia.org/wikipedia/commons/4/42/Erlang_logo.png" height="50px" width="150px"/> 


