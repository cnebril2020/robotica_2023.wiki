Hasta ahora hemos estado programando el comportamiento del robot con una máquina de estados. Esto esta bien cuando se trata de software no muy sofisticado, pero puede generar problemas con programas mas complejos. Para avanzar, vamos a ver los BEHAVIOR TREES:
- Nodos de control 'Sequence' (cuadrados redondeados): son secuenciales, hacen "tick" a cada hijo, y se propagan de hijo en hijo. Se paran si algún hijo devuelve "failure". ('n' hijos)
- Nodos secuenciales (círculos): si se cumple la condición, devuelve success.
- Nodos decoradores (hexágonos): definen ciertos parámetros de un único hijo.
- Nodos de acción (cuadrados rectos): hacen cosas.
- Nodo de control 'Fallback' (cuadrados redondeados): hacen "tick" a cada hijo y se para si devuelve "success" (se usa en mecanismos de recuperación). 

Los 3 estados que puede devolver un nodo:
1. Success
2. Failure
3. Running

Memoria compartida entre nodos: "blackboard" donde un nodo escribe y otro lee. 

Tabla de nodos de control:

[![Captura-de-pantalla-2023-04-11-a-las-9-36-16.png](https://i.postimg.cc/Kj47CXt1/Captura-de-pantalla-2023-04-11-a-las-9-36-16.png)](https://postimg.cc/305DDcSh)


BumpAndGo en Behavior Tree:
1. Necesitamos una secuencia que compruebe todo el rato que hay un obstáculo. (Reactive Sequence)
2. Necesitamos un sub-árbol que 


APUNTES PRÁCTICA
-----------------------------------------
1. Ser creativo con el comportamiento del robot, añadir funciones sencillas extras.
2. Control en imagen: detectas unos pixeles y avanzas. Control en espacio: mantener siempre 1 metro con la bola.
3. rviz2 --> point cloud (imagen en el espacio)
4. sensor_msg::msg::Image (tipo de mensaje que publica la cámara)
5. Nodo subscriptor a la detección 2D y en función de la posición que haya haces una cosa u otra.
6. cv::Mat --> tipo de imagen básico en OpenCV
7. fmrico/book_ros2/br2_tracking/src/br2_tracking --> PIDController.cpp
8. Si queremos que se actue a partir de un error específico: min_ref = 0.1 (se actua a partir del 0.1)
9. min_output = 0.2 --> salida mínima 0.2 (velocidad mínima), capar la salida "std::clamp(-0.8, 0.8, max_output)".
10. Necesitamos 1 PID por cada control, uno en imagen y otro en espacio.
11. Ejecutar el nodo de HSV y meter un PID en el BT.


EJECUCIÓN
-------------
1. Poner en marcha el nodo de HSV
2. Nodo: pelota o no pelota
3. Nodo: girar al robot
4. Nodo: subscribir al nodo de detección y que publique velocidades en función del PID.




