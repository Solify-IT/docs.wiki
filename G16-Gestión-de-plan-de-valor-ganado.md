## Objetivo

 - Definir cómo obtener y guardar los datos en un plan de valor ganado 
 - Especificar cómo realizar el análisis de las métricas generadas por un plan de valor ganado.

## Gestión del valor ganado
Esta herramienta es utiliza para controlar el alcance, los costos, y los tiempos de un proyecto mientras se mide el desempeño del mismo. Al utilizar la herramienta podemos contestar las preguntas:

 - ¿Donde estoy?
 - ¿Cómo debería estar?
 - ¿Cuanto me ha costado?

Contestando las preguntas anteriores, y haciendo un análisis de las métricas generadas por la gestión de valor ganado podemos tomar decisiones para cambiar el plan y atender desviaciones que se encuentran en el transcurso del proyecto.

Esta herramienta requiere de una línea base integrada de la pila de tareas a realizar para el proyecto. La pila debe ser alimentada al hacer la planeacion de la iteración, o al momento de tener que hacer un cambio de plan por alguna desviación.  La pila de tareas se espera que sea alimentada después de ser priorizada y validada. Además, las tareas deben ser suficientemente divididas para que se puedan terminar en maximo un dia. Esto es importante ya que la tarea terminada debe ser todo o nada respecto a la generación de valor. Al hacer un cambio de plan, es importante hacerlo sin reducir el alcance del proyecto. Se debe tomar decisiones para entregar el mismo valor cambiando el "cómo" del entregable.

Para realizar una tabla de valor ganado, es necesario mínimo las siguientes métricas:

### Valor Planificado (PV)
Presupuesto del trabajo que es necesario realizar. 
### Costo Real (AC)
El costo total del trabajo realizado hasta la fecha.
### Valor Ganado (EV)
La estimación del valor del trabajo realizado durante la ejecución del proyecto. 

### Definir valor planificado con puntos ágiles planeados
Para el desarrollo de un proyecto de Solify, el valor utilizado será en función de "Puntos ágiles planeados", Estos puntos se asignan a cada tarea durante la planeacion de una interacción, y determinarán cuánto valor tienen dentro del plan actual para obtener el PV. Para calcular lo anterior, se utilizará la fórmula:
 
 ``` PV = Puntos ágiles planeados de tarea / Puntos ágiles planeados totales del plan ```

Para obtener el valor ganado, se utilizará el mismo valor que tiene el PV para esa tarea ya que esta sea completada. Mientras no sea completada, la tarea tendrá un valor ganado de 0.

### Costo estimado
Similarmente a los puntos ágiles planeados, el costo estimado de cada tarea será determinado al momento de hacer la planeacion de una interacción utilizando el WBS del equipo como base. El costo estimado nos sirve para poder hacer predicciones y estimados de las fechas en las que se terminara cada tarea. Para esto, se debe conocer la disponibilidad de horas que tiene el equipo en un dia. Conociendo esta disponibilidad,  se puede saber cuantas tareas se estiman que puedan ser terminadas en una fecha utilizando la fecha estimada asignada a cada tarea.

### Fecha estimada
Por ejemplo, si tenemos 5 tareas con un costo de 5 hora cada una y una disponibilidad de equipo de 20 horas sabemos que podremos terminar solo 4 de las tareas en un dia. Por lo tanto, la primera fecha estimada de las tareas sería la misma para las primeras 4 tareas mientras que la tarea siguiente se estima que se acabaría al dia siguiente. Así es posible revisar si se han producido adelantos o atrasos en el cronograma del proyecto.

Al terminar de establecer las fechas estimadas de las tareas del plan, es necesario ordenar las tareas por la fecha estimada de menor a mayor.

Con todo lo anterior, podemos asociar cada tarea con un EV, un PV, un costo estimado, y una fecha estimada. Al tener una pila de tareas con cada una de las anteriores, podemos hacer un acumulado de cada métrica para visualizar cual es valor planeado acumulado actual y cuál es el valor ganado acumulado actual en una fecha específica usando las fechas estimadas como guia. Con esto, podemos contestar las preguntas: 
 - ¿Dónde estoy?
 - ¿Cómo debería estar?

Es importante recordar que el valor planeado acumulado que nos servirá como referencia es el que represente lo acumulado hasta la fecha de hoy. Por ejemplo, si estamos a 19/05/2021 deberíamos buscar el valor planeado acumulado de la primer tarea que tenga una fecha estimada de 20/05/2021 (la fecha siguiente).

### Mantenimiento de tabla
Como se mencionó anteriormente, la línea base de tareas es actualizada cada iteración, o al hacer un cambio de plan. Cada vez que se agregan más tareas con sus respectivos puntos estimados y costo estimado se debe también asegurar que las fórmulas y las métricas utilizadas cubran las nuevas tareas o filas también.

Cada miembro del equipo es responsable de actualizar las tareas que le corresponden en la tabla de valor ganado con el costo real y la fecha real en la que se terminó la tarea. De esta forma, se puede tener las métricas y las gráficas actualizadas al momento de tener la junta de coordinación y revisar que no haya una desviación grave en el plan que requiera tomar una decisión y/o un cambio de plan. El Team Leader debe hacerse responsable de que cada miembro del equipo llene sus tareas y hacer que esto sea lo más fácil posible para todos.
 
## Métricas
| Nombre | Fórmula | Descripción | 
|--|--| -- |
| CPI | EV / AC | Mide la eficacia de la gestión del costo para el trabajo completado. |
| SPI| EV / PV | Mide el avance logrado en un proyecto en comparación con el avance planificado. |


## Análisis
Estar actualizando el PV y el EV diariamente nos permite conocer las métricas actuales del apartado anterior. Estas métricas nos pueden ayudar a ver como va nuestro proyecto y ver si es necesario tomar acción.

El análisis del plan de valor ganado debe hacerse diariamente para reducir los tiempos de retroalimentación y estar mejorando continuamente lo mas rapido posible. 

### Atraso o adelanto del proyecto
La métrica más útil para verificar si hay adelantos o atrasos en el plan es el SPI. El SPI determina en nivel de porcentaje como va el progreso del plan comparando las fechas estimadas. Idealmente, un plan a tiempo tendría un SPI de 1 o 100%.

Como políticas de Solify:
- Al tener un atraso de 10% se deberá tomar una decisión para ver como se puede recuperar del atraso.
- Un plan que tenga un atraso de 20% o más deberá ser detenido y cambiado totalmente lo más pronto posible ya que ese plan no funcionara. Es decir, un plan que tenga un SPI de menos de 0.8 o 80%. 
De esta forma, podemos estar monitoreando cada dia y verificar que el plan no sea desviado y requiere modificaciones. 

Este análisis debe hacerse durante las [juntas de coordinación](https://github.com/Solify-IT/docs/wiki/P8-Conducir-juntas-de-coordinaci%C3%B3n).

### Puntos planeados y burnout
A pesar de ser el mismo total de puntos al final de la iteración, la distribución de puntos para cada dia es un factor importante que hay que planear para evitar el burnout del equipo y evitar hacer "picos" de trabajo. Lo anterior se puede visualizar haciendo una suma acumulada de puntos planeados para cada fecha estimada. Para esto, se recomienda utilizar pivot tables o tablas dinámicas. Tomemos el siguiente ejemplo:

![image](https://user-images.githubusercontent.com/38927620/118915596-df20d780-b8f2-11eb-83b0-230f808c759a.png)

En la gráfica anterior, se puede ver como hay un pico el 19 de Mayo con un total de 78 puntos, mientras que en el siguiente dia hay un nivel bajo de puntos comparado con el anterior. Después, este vuelve a subir. Aunque sea difícil encontrar la forma de distribuir lo más equitativo posible, siempre es importante estar analizando esta distribución de puntos y estar evitando estos picos siempre que sea posible.

Este análisis debe hacerse en la [planeacion de la iteración](https://github.com/Solify-IT/docs/wiki/P7-Planificar-Iteraci%C3%B3n) al estimar las fechas de cada tarea.


### Tendencia de velocidad y costo
Es importante siempre estar mejorando continuamente para tener un mejor desempeño como equipo en el trabajo. El desempeño del equipo se puede monitorear viendo la tendencia de puntos ágiles ganados por semana. Para esto, solamente se necesita hacer una suma de los puntos ágiles ganados para las semanas pasadas. Un buen número de semanas para comparar son las 4 anteriores, para poder comparar siempre dos semanas de diferentes iteraciones. Con estos datos, podemos ver si nuestra forma de trabajo ha aumentado la velocidad o ha disminuido.

Ejemplo:

![image](https://user-images.githubusercontent.com/38927620/118915665-08d9fe80-b8f3-11eb-96dc-800abaf9c972.png)


También es importante estar monitoreando el costo. Lo ideal es subir la velocidad sin tener que subir el costo también. Un buen cambio en la forma de trabajo implicaría aumentar la velocidad mientras se reduce el costo.

En el ejemplo anterior, se puede ver como en la semana de Mayo 10-14 se aumentó la velocidad y a la vez se redujo el costo comparado con la semana anterior.

Este análisis debe hacerse semanalmente, antes de hacer el [reporte de estado](https://github.com/Solify-IT/docs/wiki/P23-Hacer-un-reporte-de-estado).

## Referencias

- https://www.pmi.org/learning/library/es-las-mejores-practicas-de-gestion-del-valor-ganado-7045
- https://www.gladysgbegnedji.com/gestion-del-valor-ganado-earned-value-management-evm/