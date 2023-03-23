se pone break --> no sea cascada de órdenes
Se divide en 2 los casos: 1. lo que hacemos en el estado, 2.las comprobacciones si hay que transitar. Si se cumple cambia la varibale state y te quedas con cuando has cambiado (timestamp).


* ```int* pi  = new int(10)``` // puntero antiguo (puntero a entero)
* ```std::sharedPtr<int>pi = std:shared<int>(new int (10))``` // puntero nuevo (puntero a entero)
* ```std::sharedPtr<int>pi = std:make_shared<int>((10))``` // lo mismo de lo de arriba
* ```auto pi = std::make_shared<int>(10)```  // sales de este bloque y no hay agujero de memoria. El contador, si llega a 0, se libera la memoria automaticamente

Existen otros punteros que son UniquePtr: punteros inteleigentes que solo pueden haber una varibale puntero que apunte a la misma zona de memoria.
* ```auto std::UniquePtr<int>pi = std:make_unique<int>((10))``` // pi apunta a algo
* ```auto pi2 = std::move(pi)``` // ahora p2 tiene el puntero a la zona de memoria y p1 apunta a NULL

Se usan vectores en C++ (listas en Python. Ranges: array de valores (del 0 hasta el último). Primer grado: angulo = angle_min + 1*angle_increment. 
Si yo quiero pi/4 es una ecuación. (angulo - angle_min) / angle_increment = i


