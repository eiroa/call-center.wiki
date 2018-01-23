
## Posible resultado al intentar despachar una llamada
El dispatcher posee tal como fue pedido el método principal dispatchCall el cual recibe una llamada y a partir de ahi pueden suceder 3 cosas con la llamada.

Si existen empleados disponibles, entonces la llamada se asigna al empleado, se ejecuta el thread en el execution service y la llamada es agregada a las tareas en progreso.

Si no existen empleados disponibles pero el dispatcher aún puede procesar llamadas, validándose que el dispatcher no llegó a su máxima capacidad, entonces la llamada es agregada a la lista de llamadas en espera.

Si el dispatcher ya llegó a su máxima capacidad de llamadas procesables, entonces la llamada es rechazada y agregada a la lista de llamadas rechazadas.



