# ¿Qué son los entornos de virtualizacion para pruebas y desarrollo? 

Los **entornos de virtualización para pruebas y desarrollo** son entornos virtuales que permiten a los desarrolladores crear, probar y depurar aplicaciones sin necesidad de usar hardware físico adicional. La virtualización consiste en crear una versión virtual de algo, como un servidor, sistema operativo o dispositivo de almacenamiento, permitiendo a los usuarios ejecutar múltiples sistemas operativos y aplicaciones en un solo equipo físico.

Gracias a la virtualización podemos contar con herramientas adicionales, que solamente suelen estar disponibles en servidores.

Con la virtualización, se puede tener varias máquinas virtuales totalmente independientes en un servidor físico. O viceversa, más de un sistema operativo trabajando simultáneamente en una computadora; esto se refiere a la “virtualización de contenedores”. Cada sistema operativo opera dentro de su propio conjunto de recursos, tomados del grupo común de un dispositivo.

## Herramientas de Virtualización: 

* ## Docker: 

Docker es una tecnología para la virtualización de aplicaciones de software basada en contenedores. La funcionalidad principal de Docker es la virtualización de aplicaciones en contenedores. Esto contrasta con la virtualización con máquinas virtuales (VM). Con Docker, el código de la aplicación, incluidas todas las dependencias, se empaqueta en una “imagen”. El software Docker ejecuta la aplicación empaquetada en un contenedor Docker. Las imágenes pueden moverse entre sistemas y ejecutarse en cualquier sistema que ejecute Docker. 

La base del software Docker es el “Docker Engine”. Se utiliza principalmente para gestionar y controlar los contenedores y sus imágenes subyacentes;  consta de dos componentes: 
1. Docker Daemon
2. Cliente Docker

Cuando utilizas máquinas virtuales, sueles utilizar sistemas formados por varios componentes de software. En cambio, la virtualización de contenedores con Docker favorece los conjuntos de microservicios mal acoplados. Estos son adecuados para soluciones distribuidas en la nube que ofrecen un alto grado de modularidad y alta disponibilidad. 

* ### Ventajas de Docker: 
1. No contiene su propio sistema operativo y hardware simulado
2. Comparte un núcleo de sistema operativo con otros contenedores alojados en el mismo sistema
3. Es ligero y compacto en términos de uso de recursos en comparación con una aplicación basada en una máquina virtual
4. Se inicia más rápido que una máquina virtual
5. Puede ejecutarse en varias instancias de la misma imagen en paralelo
6. Puede utilizarse junto con otros servicios basados en contenedores mediante la orquestación
7. Es ideal para el desarrollo en local


# 
![image](https://github.com/user-attachments/assets/62e79575-9280-4e38-b982-7bff495c0ade)
# 


Bibliografia: 
* https://www.arsys.es/blog/entornos-desarrollo-virtualizacion
* https://blog.conzultek.com/productividad/conoce-los-tipos-de-virtualizacion-y-sus-funciones
* https://www.ionos.com/es-us/digitalguide/servidores/know-how/que-es-docker/
