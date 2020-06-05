### Funcionalidades para la entrega 3

## Resumen de funcionalidades Cliente
- Filtrar Materia Por Día
- Visualización de la ubicación del aula (Modificación)
- Visualización y selección de ruta al aula
- Cargar Materia
- Modificar Materia
- Solapado de aulas (Solo Backend)
- Login (Modificación)

## Resumen de funcionalidades Técnicas
- Swagger
- Log4j
- Codacy

## Casos de uso
![Caso de Uso Entrega 3](https://raw.githubusercontent.com/ColoJose/documentation-misaulasunq/master/Casos%20de%20Uso/Caso%20de%20Uso%20Entrega%203.png)

## Funcionalidades Cliente
- _Carga de materias manual:_ Se completo el flujo de carga para que se cargue desde el Front e impacte en el backend.

- _Filtrar Materia por Día:_ Se agrego la posibilidad de buscar materias dictadas por el día en que se dicta alguna de sus comisiones.

- _Visualización de la ubicación del aula (Modificación):_ Se cambio la forma en que se visualiza los mapas. Ahora en vez de mostrar solo el mapa donde se encuentra el aula. Se cargan los mapas de los 3 pisos y se elige para mostrar el mapa que posee el aula. Todos los mapas van a ser visibles a través de unos botones.

- _Visualización y selección de ruta al aula:_ Se agrego la posibilidad de visualizar una ruta sugerida hacia el aula desde el estacionamiento o desde la entrada principal. Por defecto es desde la entrada principal.

- _Modificación de materia:_ Se habilito en la pagina de admin la modificación de una materia. Esta modificación incluye los datos básicos de la materia. Como así la modificación de las comisiones y/o horarios de estas.

- _Solapado de aulas:_ se agrego la posibilidad de marcar superposición de horarios entre comisiones para un aula especifica.

- _Login:_ Se modifico la visual de la pantalla de login.

## Funcionalidades Técnicas
- _Swagger:_ Se realizo la implementacion y configuración de swagger para poder visualizar y probar los servicios expuestos.

- _Log4j:_ Se implemento y configuro lof4j para tener un trackeo y forma de auditar lo que sucede en la aplicación.

- _Codacy:_ Se agrego codacy para obtener recomendaciones de posibles problemas, mejoras y redundancia de código.