A continuación se presentan la revisión hecha por sonarcloud a partir de los *quality issues* identificados:

![revision_1](https://github.com/ELGRANJ2014/INF225P201G21/assets/112111234/524e4eb5-0f93-4a38-92b9-4f3237200d8c)

En la imagen anterior se puede apreciar el resultado general de la inspección hecha. Luego se muestran dos *quality issues* que se abordarán.

![revision_2](https://github.com/ELGRANJ2014/INF225P201G21/assets/112111234/7760552a-cbce-4ffd-b97e-12184d02717a)

En esta *issue* se pide corregir el orden de un *label* de tal manera que esta sea más clara e intuitiva, esto es necesario ser abordado ya que este error puede desencadenar en un mal diseño de la interfaz usuaria, lo que produce que esta sea menos intuitiva, además esto puede afectar negativamente a la futura mantención del sistema, debido a la mala legibilidad del código.

![revision_3](https://github.com/ELGRANJ2014/INF225P201G21/assets/112111234/4cb1c261-d256-4880-b022-bdc83035197b)

En esta *issue* se pide borrar código comentado y que no es ocupado en el sistema, esto es crucial quitarlo ya que esto, a pesar de no ser usado por el código, este si es procesado para luego ser ignorado, lo que a la larga llega a afectar el rendimiento del sistema si es que esto no se soluciona, además esto podría producir confusiones para posteriores mantenimientos.

Para corregir ambos *issues* se nos recomienda una estructura del label para mejorar la legibilidad y directamente borrar los comentarios antes mencionados. Todas estas recomendaciones serán tomadas para la mejora del código.

Cabe destacar que los *issues* relacionados a la seguridad no son abordados a pesar de su prioridad, ya que están relacionados a quitar las contraseñas usadas para acceder a la base de datos, y esto no puede ser posible ya que si se hace esto, no se podrá interactuar con la BD para el correcto funcionamiento del sistema.