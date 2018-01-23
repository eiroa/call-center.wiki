
## Posible resultado al intentar despachar una llamada
El dispatcher posee tal como fue pedido el método principal dispatchCall el cual recibe una llamada y a partir de ahi pueden suceder 3 cosas con la llamada.

Si existen empleados disponibles, entonces la llamada se asigna al empleado, se ejecuta el thread en el execution service y la llamada es agregada a las tareas en progreso.

Si no existen empleados disponibles pero el dispatcher aún puede procesar llamadas, validándose que el dispatcher no llegó a su máxima capacidad, entonces la llamada es agregada a la lista de llamadas en espera.

Si el dispatcher ya llegó a su máxima capacidad de llamadas procesables, entonces la llamada es rechazada y agregada a la lista de llamadas rechazadas.


## Finalización de llamada
Cuando el tiempo de la llamada concluye, esta, la cual conoce al empleado que le corresponde, le comunica que que terminó. Luego, el empleado comunica al dispatcher que la llamada finalizó. Finalmente el dispatcher efectivamente remueve a la llamada del mapa de llamadas en progreso, le comunica al empleado que ya puede habilitarse para recibir otra llamada e inmediatamente el dispatcher intenta obtener una llamada de la lista de espera, si existen, para asignarla a algún empleado. De esta manera asegurándose que siempre que se finaliza una llamada se intenta levantar una llamada en espera


## Obtención de empleado disponible
La obtención de un empleado disponible se realiza en orden de jerarquía en el método _searchAvailableEmployee_, tal jerarquía se define en la enum Role, cuyo único método sirve para tal. Se intenta entonces obtener un empleado correspondiente al rol jerárquico obtenido y cuyo estado "onCall" el cual modela que actualmente está con una llamada lo tenga en falso.  Si no existe, entonces se aumenta la jerarquía en 1, y el método vuelve a ejecutarse recursivamente, en este caso, si no existen operadores, se intentarán obtener supervisores y luego directores.  Finalmente, en la cuarta ejecución del método, la ejecución se corta devolviendo un Optional vació, modelando que no pudo encontrarse alguien disponible.  Es importante aclarar que la clase Dispatcher comenzará la ejecución de este método teniendo en cual el valor de jerarquía mínimo y cortará la ejecución con el valor de jerarquía máximo, estos dos son atributos propios de la clase Dispatcher. Para el caso del ejercicio call center, estos dos valores son 1 (operador)  y 3 (director) respectivamente.


