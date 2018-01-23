
## Posible resultado al intentar despachar una llamada
El dispatcher posee tal como fue pedido el método principal dispatchCall el cual recibe una llamada y a partir de ahi pueden suceder 3 cosas con la llamada.

Si existen empleados disponibles, entonces la llamada se asigna al empleado, se ejecuta el thread en el execution service y la llamada es agregada a las tareas en progreso.

Si no existen empleados disponibles pero el dispatcher aún puede procesar llamadas, validándose que el dispatcher no llegó a su máxima capacidad, entonces la llamada es agregada a la lista de llamadas en espera.

Si el dispatcher ya llegó a su máxima capacidad de llamadas procesables, entonces la llamada es rechazada y agregada a la lista de llamadas rechazadas.


## Finalización de llamada
Cuando el tiempo de la llamada concluye, esta, la cual conoce al empleado que le corresponde, le comunica que que terminó. Luego, el empleado comunica al dispatcher que la llamada finalizó. Finalmente el dispatcher efectivamente remueve a la llamada del mapa de llamadas en progreso, le comunica al empleado que ya puede habilitarse para recibir otra llamada e inmediatamente el dispatcher intenta obtener una llamada de la lista de espera, si existen, para asignarla a algún empleado. De esta manera asegurándose que siempre que se finaliza una llamada se intenta levantar una llamada en espera


