

## Objetivo 
1. Estimar costo y tiempo de realización de las tareas e historias de usuario


## Obtener históricos
Para poder estimar el costo y tiempo de nuestras tareas es necesario utilizar los históricos almacenados en nuestro tablero de tareas o plan de valor ganado. En caso de ser la primera vez que estimamos tareas para nuestro proyecto favor de consultar el artículo 2.2 encontrado en la política <a href="https://github.com/Solify-IT/docs/wiki/PO6-Plan-del-Proyecto">Plan del Proyecto</a>.

¿Cómo obtenemos el costo de una tarea? 

Utilizaremos el promedio de tareas previamente realizadas del mismo tipo. Favor de ir a tareas realizadas de iteraciones pasadas y obtener el costo real de las tareas. Pasaremos a sumar el costo real y luego dividiremos por el número de tareas sumadas.

<strong>Fórmula de Promedio</strong>

Promedio = Suma del Costo Real de las Tareas / Número de Tareas
 
Ese valor es un estimado de lo que nos costará la tarea, a medida que pase el tiempo las habilidades del equipo crecen, por lo que es probable que el estimado obtenido tenga un margen de error, es importante checar al mismo tiempo el margen de error de costo y multiplicar nuestras tareas por este porcentaje para tener un estimado todavía más acertado.

<strong>Fórmula de Estimación actualizado con margen de error</strong>

Estimación 
* En caso de sobrestimación, <i>estimación obtenida * ( 1 - error) </i>
* En caso de subestimación, <i>estimación obtenida * ( 1 + error) </i>


## Ejemplo
<b>Tarea a Realizar</b>
Realizar wireframes de vista (Tarea de Diseño)

Costos obtenidos de iteraciones pasadas:
* Primera Iteración:
	*  Wireframe (Registrar Paciente)
		* .583 horas (35 minutos)
	*  Wireframe (Registrar Usuario)
		* .533 horas (32 minutos)
	* Wireframe (Login)
		* .616 horas (37 minutos)

Suma de Tareas: .583 + .533 + .616 = 1.732 horas (103.92 minutos)
Promedio: 1.732/3 = .577 (34 minutos)

Margen de error de costo: 5% 
* Si tendemos a sobrestimar las tareas de diseño lo que hacemos es multiplicar por .95 el estimado obtenido. En este caso .548 horas.
* Si tendemos a subestimar las tareas de diseño lo que hacemos es multiplicar por 1.05 el estimado obtenido. En este caso .605 horas.

## Pila de cambios 
07/06/2021 se creo la guía.