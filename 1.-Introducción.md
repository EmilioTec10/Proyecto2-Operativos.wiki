En los sistemas operativos modernos, el correcto funcionamiento del hardware depende de un componente esencial: el device driver. Este tipo especial de programa permite que el sistema operativo y las aplicaciones accedan a las funcionalidades de dispositivos físicos específicos como teclados, impresoras o sensores, mediante una interfaz de software adecuada. Sin estos controladores, el hardware no podría operar correctamente ni integrarse al sistema de manera funcional [1].


Por otro lado, el aumento exponencial en el volumen y complejidad de los datos ha impulsado la necesidad de nuevos métodos de procesamiento. El procesamiento distribuido surge como una solución a este reto, ya que permite dividir tareas entre múltiples nodos conectados, facilitando así el análisis y manejo paralelo de grandes volúmenes de información. Este enfoque descentralizado aprovecha la capacidad computacional conjunta de los dispositivos conectados, lo que resulta en una ejecución más eficiente y escalable [2].


Para implementar esta capacidad de paralelismo, se utilizará OpenMPI, una herramienta que habilita la paralelización de código sobre sistemas distribuidos o en múltiples nodos dentro de una misma máquina física. Esta tecnología permite que los procesos se comuniquen y compartan el trabajo entre sí, logrando una ejecución realmente paralela incluso cuando se ejecuta en un solo equipo con múltiples procesos [3].


El presente proyecto, RoboticTEC, integra estas áreas clave, drivers, hardware, cifrado y procesamiento distribuido, para desarrollar un sistema completo donde, a partir de un archivo cifrado enviado por un cliente, se realiza su procesamiento paralelo en el servidor mediante OpenMPI para determinar la palabra más frecuente, la cual será escrita por un prototipo físico que simula una “mano robótica”. 
