A continuación se presenta la evaluación de las HU realizadas en base a *concerns*:

En cuanto a la HU desarrollada para el Hito 3, más específicamente la que define roles para los usuarios, esta básicamente su funcionamiento consiste en que un usuario al registrarse dentro del sistema, este debe definir su rol dentro de la organización, para que luego a este usuario se le identifique con el rol correspondiente, así poder entregarle los permisos y funcionalidades requeridos. Esta HU está principalmente
conectada con el concern de seguridad, ya que el objetivo de definir estos roles es el de poder asegurar un acceso correcto a los datos
según quién deba, así no es manipulada con malas intenciones, violando la privacidad de los clientes del establecimiento. Luego para el
concern de disponibilidad se asume siempre presente en esta HU, ya que se establece que los roles son fijos y no pueden mutar, lo cual
asegura operabilidad continua. Sin embargo para el concern de usabilidad, esto aún no es considerado en gran medida, ya que la interfaz
usuaria es aún precaria y falta adaptarla para que sea fácil de usar.

Luego en base a las pruebas hechas, nos podemos percatar que la conexión a la API no se realiza de manera correcta, por lo que esto
significa que el concern de disponibilidad se ve afectado negativamente, ya que no hay una operabilidad continua para los casos de
prueba, lo que puede repercutir en la confianza que tenga el usuario con el sistema.

Para solucionar los problemas antes mencionados, en primer lugar se hará una actualización en la interfaz para que esta sea más amena
con el usuario, y en segundo lugar, se adaptará la API de tal manera que esta no sufra de perdida de información, lo cual traerá en
consecuencia una mejoría en la disponibilidad del sistema.