* <ros2 node list> --> nodos activos en el sistema
* <ros2 topic list> --> topics activos en el sistema (hay topics por defecto)
* <ro2 node info "talker"> --> info del nodo en concreto
------------------
* ```ros2 pkg create my-package --dependencies rclcpp std-msgs``` --> creamos un paquete con dependencias
-------------
si usas punteros inteligentes (shared_ptr), cuando dejas de apuntar la variable se libera automáticamente.
<rclcpp::Node> --> es un tipo Nodo

<colcon build --symlink-install>
<"vcs import - < book_ros2/third_parties.repos">