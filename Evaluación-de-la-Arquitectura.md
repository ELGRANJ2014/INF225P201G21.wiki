A continuación se presenta una evaluación del proyecto desde un punto de vista de *concerns* del cliente

* Seguridad:

   * Como la plataforma se espera que sea usada tanto por funcionarios como clientes del recinto,
     para el/la cliente/a es importante la seguridad de los datos, estos no pueden ser accedidos 
     por cualquier usuario que haga uso del software, además de preservar la confidencialidad de
     aquellos que se relacionan con los datos manejados por el establecimiento.
   * Deben existir permisos por cada tipo de usuario para el acceso a cierta información ya sea
     para visualizarla o bien modificarla según sea requerido. Esto ya es abordado en el presente
     proyecto, definiendo claramente que tipo de usuario está logeado en la plataforma y en base
     a esto se definen permisos de acceso a datos.
   * Para poder cumplir con este requerimiento del sistema, se debe dejar de lado otros requerimientos
     que se consideran menos importantes para el contexto, como lo es el Performance, ya que la
     implementación antes descrita hace un gran uso de recursos para permitir la existencia de roles
     en la plataforma. Esto a la larga puede producir una baja en el rendimiento del sistema con grandes
     volúmenes de datos debido al trabajo extra que debe realizar este para llevar a cabo tareas de
     comprobación o asignación.

* Usabilidad:

   * En el contexto sobre el que se está trabajando para el proyecto, se encuentra en un entorno donde
     donde la implicación con la tecnología es bastante técnica en algunos ámbitos, pero para el caso
     actual, más bien el manejo de la tecnología es bien básica, por lo que uno de los requerimientos 
     más importantes para el/la cliente/a es que la plataforma sea intuitiva y fácil de ocupar para todos
     los usuarios.
   * Para lograr esto se debe explicitar las posibles funciones del software con mensajes y referencias
     claras, además de adaptar la interfaz usuaria de tal forma que se encuentre en un formato con el que
     los usuarios estén más familiarizados y por ende puedan adaptarse a él de manera tanto natural como rápida.
     Esto aún no es abordado en el proyecto, por lo que para aplicar este requerimiento se debe modificar
     del lado del cliente, el estilo de la interfaz, para que así esta cumpla con ser intuitiva.
   * Para la realización de este requerimiento, es necesario dejar de lado la capacidad de ser fácilmente
     desplegable, ya que para la realización de una interfaz intuitiva, se requiere de aplicar mayor esfuerzo
     en la construcción del sistema y realizar las pruebas necesarias. Esto puede repercutir negativamente
     al desarrollo del proyecto si es que no se maneja con cuidado, ya que esto podría provocar retrasos
     en el desarrollo de otros componentes, quizá hasta más relevantes, del proyecto, lo que provocaría más
     tiempo de desarrollo de este.

* Disponibilidad:

   * Es menester que la aplicación esté siempre operativa pues es de suma importancia para la atención de los pacientes, quienes no pueden esperar. Se 
     deben evitar los fallos y prevenirlos, y en caso de que existan, la aplicación debe recuperarse sin la necesidad de botarla.
   * Aún no se ha abordado.  Para esto podemos implementar herramientas de monitoreo que nos alerten cuando los errores ocurran, además de generar estadísticas del rendimiento. También debemos discernir sobre realizar una solución compleja o simple por cada apartado, viendo si conviene más un proceso simple que prevenga errores o uno complejo que funcione mejor, pero comprometa la funcionalidad.
   * Al implementar esto disminuimos la fiabilidad (Reliability) que nos dice que disminuimos la cantidad de errores y los que hay los corregimos, 
     disminuyendo las funcionalidades o botando el sistema, también comprometemos la integridad y consistencia de los datos.