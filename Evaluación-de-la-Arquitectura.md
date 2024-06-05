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

   * explicación
   * se aborda o no
   * trade-offs

* Disponibilidad:

   * explicación
   * se aborda o no
   * trade-offs