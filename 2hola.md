* paquete ros --> package.xml --> dice cuales son las dependencias usando <<rosdep install -y -r -q --from-paths src --ignore-src

* ros2 launch --> es un programa que te dice como lanzar un montón de nodos e incluso puedes incluir otros launcher.

* led y sonidos --> actuadores

* 2 formas de ejecutar nodos: <ros2 run> y <ros2 launch> 

* topic info --

* las topic list es nuestra interfaz de usuario suscribiéndonos (ros2 topic eco /event/Cliff) o publicando () en ellos.

* declarar como uint8 a los enteros por optimización de memoria

PASOS PUBLISHING (/cmd_vel --> velocidad):
* ros2 topic list
* ros2 topic info /commands/sounds (sacado del anterior comando)
* ros2 interface show "Type: (sacado del anterior comando)"
* ros2 topic pub /commands/sounds (por defecto se publica a 1Hz --> con el parámetro --once [1 vez], -r 10 [10Hz])
* ros2 topic echo "/commands/sounds(sacado del topic list)" (para ver como publica otro topic)

CMD_VEL:
* todos y cada uno de los robots se mueven de la misma manera (geometry_msgs/msg/Twist)
* linear y angular, somos dextrógiros (regla de la mano derecha)
* velocidades positivas --> izq
* casi todos los robots necesitan un mínimo de Hz, si no, se paran.

(para compilar errores --> touch src/ThirdParty/tiago_simulation/COLCON_IGNORE)
(instal libuvc*)

ACTIVAR PERMISOS:
* ls /dev/ttyUSB0 -l (aquí esta el robot) (rwx --> lectura, escritura, both ; se divide en tres grupos root - grupo - tú)
* sudo adduser <usuario (lo miras con id)> dialout (grupo al que quieres pertenecer)
* cd /etc/udev/rules.d --> sudp cp ~/ros_ws/src/ThirdParty/kobuki_ftdi/60-kobuki.rules .
* reinicias el ordenador
* ros2 launch ir_robots kobuki.launch.py











