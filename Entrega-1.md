### Funcionalidades para la entrega 1

- Se podrá visualizar el mapa de la ubicación del aula asignada de los horarios de una comisión de una materia

- Se podrá ver las materias que se cursan para el día actual

- Login que redirige a la página del admin

### Casos de uso 

![Caso de Uso Entrega 1](https://raw.githubusercontent.com/ColoJose/documentation-misaulasunq/master/Casos%20de%20Uso/Caso%20de%20Uso%20Entrega%201.png)

- Visualizar materias del día: apenas el usuario entra la aplicación puede ver en el panel de la derecha las materias que se cursan el día actual

- Login: en el extremo derecho de la barra de navegación está el botón de login. Clickeando en el, se abre la página de auth0, la cual nos deja ingresar a través de mail, google, etc. Si la identificación se hacer correctamente, se redirige a la página de admin

- Ver ubicación del aula: habiendo buscado por algún criterio de filtro o de las materias que ya aparecen en la página principal, se clickea en alguna materia. Esto despliega la lista de comisiones que tienen a su derecha el logo de ubicación. Clickeando en este aparece un "modal" (similar a un alert) en el cual se despliega un mapa de la Una, marcando la ubicación del aula donde se va a cursar

- Visualización de las Materias (Modificado): se re organizo para que se muestren las materias en un listado desplegable donde cada materia que se despliegue mostrara sus comisiones, los horarios de esta y lo horarios tendrán un botón para ver la ubicación del aula asignada.