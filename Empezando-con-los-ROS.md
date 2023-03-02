* conjunto de nodos que colaboran entre ello: publicación/subscripción, 

COMMUNICATION MECHANISM:

* nivel mas bajo: hardware del robot, encima de el se encuentra el nodo de ROS con los drivers de la cámara por ejemplo. Encima de ello hay un "topic" en el que se publican imágenes, en este caso. A este "topic" se le subscriben otros nodos de ROS que necesitan las imágenes. Estos nodos, muy probablemente se encuentre un nodo que lleva el robot y publica en otro "topic" las velocidades de recurso. Esto conforman un grafo  de computación, un software distribuido. Relación N:M, puede haber N publicaciones y M subscriptores. Los "topics" tiene un tipo de formato para que haya una homogeneidad entre drivers, es independiente a cualquier tipo de robot, esta estandarizado.

* Servicios: síncrono 1 a 1
* Acciones: asíncrono 1 a 1. (Navegación, ir de un sitio a otro, manipulación de objetos, etc)

* Open Source License: añadir licencias en un trabajo publicado (apache, bsd). Protegiendo la propiedad intelectual de nuestro software-

* Los "topics" tienen un nombre y forma específico, checkear transpas (igual que los ficheros en Unix).

* Subsistema de percepción para detectar personas y objetos y parten con un sensor RGB (cámara 3D). Las personas y objetos las tarta como el mismo tipo, que son objetos 3D.

<p align="center"><a href='https://postimg.cc/nXG7G65t' target='_blank'><img src='https://i.postimg.cc/g2fDmpHr/image.png' border='0' alt='image'/></a></p>

* fichero ```.algo``` --> algo está oculto

* activar underlay (un workspace): source /opt/ros/humble/setup.bash ponerlo en .bashrc que está oculto (usar ls -a) en el directorio raiz.

* Para compilar muchos fuentes y que no se vuelvan a recompilar ciertos códigos se usa --> c make (lo vamos a usar en nuestra vida). ROS usa otra capa por encima usando ```colcon```.

* programaremos en el overlay (otro workspace): crear directorio donde quiera, crear un directorio "src". Lo compilas con: ```colcon build```.  Se crean ciertos ficheros y, para activar el este overlay en el .bashrc hay que introducir el setup.bash que se encuenta en install.

* source ~/introrob_ws/install/setup.bash ( virgulilla --> /home/alumnos/carlosnj...)

* hacer un git clone de https://github.com/fmrico/book_ros2 en el src

* siempre se compila desde la raiz del workspace (introrob_ws)

* unidad minima de distribución en ROS --> es un paquete (package.xml). (code . --> se abre visual code en este directorio)

* los paquetes normalmente vienen con dependencias necesarias para programar el código.

ROS2 DESIGN:

* ROS es multiplataforma: soportada en windows, ios, linux. 

* rmw display the same interface no matter what DDS you are using. Se usa en C porque las librerías de este lenguaje son portables. Programación en rcl es muyb tedioso y a raiz de esto, se crean ROS Client Layer en tus lenguajes favoritos --> C, python, C++, etc. Por encima de esto se encuentran los nodos del cliente, conformando el grado de computación.

* usaremos el simulador gazebo

* cowsay y fortune



