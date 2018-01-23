El Modelo planteado es el siguiente:

## Clase Call
Implementa la interfaz Runnable. Debido a su naturaleza se modela como un Thread en cuya ejecución se efectuará la comunicación. Debido a que la ejecución real de una llamada implicaría una conexión activa la cual se cortaría en cierto punto, para modelar simplemente ese tiempo, se plante un tiempo de sleep el cual puede ser entre 5 y 10 segundo, tal número se obtiene mediante el método nextInt de la clase Random de java.


## Clase Employee
Modela todos los tipos de empleados en el call center.
La diferenciación se realiza mediante el campo role de la misma, cuyo tipo corresponde al enum Role.
No se decidió establecer un modelo con herencia debido a que la diferenciación, en principio, entre los 3 tipos de empleados, no está aclarada y por lo tanto no se define comportamiento distinto que justifique la creación de mayor cantidad de clases.

## Enum Role
Define los tipos de empleados posibles, operador, supervisor y director.
Posee un único método que es obtener un rol de acorde a la jerarquía, donde 1 es la menor jerarquía.
Este método será utilizado por el dispatcher para obtener los empleados disponibles por orden de jerarquía.


## Clase Dispatcher
La clase que se encargará de matchear llamadas con empleados y efectivamente procesar las llamadas.

Conoce a todos los empleados, almacenados dentro un mapa, tal mapa tiene como clave, el rol, y como valor la lista de empleados correspondientes a ese rol.

Utiliza un Execution Service para ejecutar los threads correspondientes a cada llamada.

Se utiliza un pool fijo de threads, cuyo límite representa un campo más el cual puede pasarse por constructor.

Posee registro de todas las llamadas, a saber:
LLamadas finalizadas, llamadas en espera, llamadas en progreso(modeladas con la clase "Future"), y llamadas canceladas, las cuales corresponden a llamadas que no se pudieron procesar.


## Excepciones
Adicionalmente se modelan dos Excepciones propias del modelo para representar, en orden, máximo de llamadas concurrentes procesadas sobrepasado y la inexistencia de empleados disponibles; siendo las clases **MaxConcurrentActiveCallsCapacityException** y **NoAvailableOperatorsException**  respectivamente.


## Clase App (Main)
Permite ejecutar un escenario de prueba con el dispatcher, múltiples llamadas y empleados.  El código contiene systems out solamente a título informativo para facilitar la visualización del funcionamiento del dispatcher.
