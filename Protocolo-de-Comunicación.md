### Transfer Control Protocol
Para la realización de nuestros sockets utilizamos los que nos aporta por defecto el lenguaje C++, que en resumen utiliza el protocolo TCP que consiste en una transmisión bidireccional entre un cliente y un servidor, como si estuviéramos hablando de un sistema telefónico. Este protocolo le permite a ambos lados conocer de quien es la información que recibe. Y a su vez el mismo protocolo garantiza una transmisión segura, rápida (sin saturar la red) e íntegra.

### Comunicación dentro del Proyecto
Dentro del proyecto el servidor debe realizar una gran cantidad de acciones muy diferentes una de otra en función de lo que el cliente le envíe (desde recibir que filtro tiene que aplicar, obtener el tamaño de la imagen o recibir la imagen en sí). Para que esto se realice de forma correcta, asignamos un número para cada una de estas acciones, sin embargo esto puede llegar a confundir a cualquier persona que lea el código fuente. Por lo tanto usamos variables enum con el nombre de las instrucciones para que de esta forma sea mucho más intuitivo determinar que hace el código en cierto punto.

![image](https://user-images.githubusercontent.com/82533619/193164306-d92fa330-6b56-408a-b815-f63a72b179ef.png)
