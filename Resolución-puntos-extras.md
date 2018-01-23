## Decisión ante la inexistencia de empleados disponibles para una nueva llamada
Se decide establecer un registro de llamadas en espera, si el dispatcher tiene capacidad de procesamiento de llamadas entonces la llamada es puesta en espera e intentará asignarse a un nuevo empleado tan pronto como alguno finalice una llamada

## Procesamiento de un número mayor de llamadas permitidas
Se estable un límite de llamadas a procesar por parte del Dispatcher, este límite se corresponde a la sumatoria de cantidad de llamadas en progreso + cantidad de llamadas en espera.  Si se intentar hacer un despacho de una llamada y tal límite está alcanzado, entonces tal llamada es rechazada y agregada a la lista de llamadas rechazadas.