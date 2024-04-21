# Explicación del proceso
Un paciente recurre al centro de salud y la secretaria o un técnico le agenda una hora, la cual debe estar sujeta a la disponibilidad de horas de cada equipo de toma de imágenes. El jefe de la unidad debe poder gestionar las horas y, en caso de ser necesario, poder generar sobre cupo. Es necesario que se puedan hacer cambios o anular las horas fácilmente. Que los pacientes puedan administrar sus horas.
## Actores
### Jefe de unidad
* Planifica, dirige y controla el cumplimiento de las funciones de imagenología.
* Gestiona el flujo de trabajo (disponibilidad, vacaciones, licencias médicas y permisos administrativos del personal) y el mantenimiento de los equipos.
### Secretaria de unidad
* Colaborar en la atención de pacientes (agendar horas) y funcionarios.
### Tecnólogo médico
* Ejecutar exámenes y procedimientos para el diagnóstico clínico.
* Tratamientos específicos.
### Médico radiólogo
* Encargado de diagnosticar y tratar diversas condiciones utilizando los distintos exámenes.
### TENS
* Asistir a tecnólogos y radiólogos de la unidad de imagenología.
* Apoyar en el proceso de obtención de horas por parte de los pacientes (agendar horas).
* Generar una estadística diaria de los pacientes atendidos.
* Generar origen de la solicitud de los exámenes.
### Paciente
* Gestionar su hora.
### Sistema
Debe permitir...
* Que cada equipo de toma de imágenes cuente con una agenda propia de horas para entregar a los pacientes.
* Que se puedan realizar estadísticas.
* Que las secretarias y TENS puedan agendar horas.
* Que el jefe de unidad pueda gestionar las horas y que pueda generar sobrecupos.
* Que se puedan realizar cambios en las horas o anularlas.
* Que los pacientes puedan gestionar sus propias horas.
* Que el resultado de las imágenes quede guardado asociado al RUT de los pacientes.
* Que tenga la capacidad de resguardar los datos de los pacientes y del servicio.
* Ver la disponibilidad del personal.
* Que se generen recordatorios de citas.
* Que cada persona tenga su cuenta de acceso.
* Que quede registro de las acciones de cada usuario.
* Que se puedan ver citas pendientes con el RUT del paciente.

# Anotaciones de los documentos oficiales

## Equipo
* Jefe de unidad: planifica, dirige, coordina y controla el cumplimiento de las funciones de *imagenología*, incluida la programación, la gestión del flujo de trabajo y el mantenimiento de los equipos.
* Secretaria de unidad: colaborar en la atención de pacientes y funcionarios, brindando apoyo en el cumplimiento de las tareas y procesos propios de la unidad.
* Tecnólogo médico: ejecuta exámenes y procedimiento para el diagnóstico clínico y tratamientos específicos.
* Médico radiólogo: encargado de diagnosticar y tratar diversas condiciones utilizando rayos X, tomografía computarizada (TAC), resonancia magnética (MRI), medicina nuclear, tomografía por emisión de positrones (PET) o ultrasonido.
* TENS: asistir a tecnólogos y radiólogos de la unidad de imagenología. Apoyar en el proceso de obtención de horas por parte de los pacientes, generar una estadística diaria de los pacientes atendidos y el origen de la solicitud de los exámenes.

## Exámenes
* Radiografías: 15 minutos, las realizan los tecnólogos médicos y no requiere asistencia de un técnico.
* Ecografías: 20 minutos, las realizan los tecnólogos médicos y son asistidos por TENS.
* TAC: 40 minutos, la realiza el médico radiólogo y es asistido por un TENS.
* Resonancia magnética: entre 60 y 120 minutos, la realiza el médico radiólogo y es asistido por un TENS.

## Requerimientos
* Que la *secretaria* y los *TENS* puedan agendar horas de manera correcta.
* Que cada equipo de toma de imágenes cuente con una agenda propia de horas para entregar a los pacientes.
* Que se puedan realizar estadísticas al final del día, semana y mes. Éstas deben ser en base a la cantidad de atenciones entregadas.
* Que las horas puedan ser gestionadas por el *jefe de la unidad*.
* Que se puedan realizar cambios en las horas que los pacientes ya no necesiten.
* Que se puedan generar sobrecupos si es necesario.
* Que se puedan anular o cambiar las horas fácilmente.
* Que los pacientes puedan gestionar sus horas a través de una plataforma en internet.
* Que los datos de los pacientes queden guardados en su reserva: `nombre, rut, fecha de nacimiento, alergias, tramo fonasa, médico que lo deriva, posible diagnóstico, dirección y teléfono`.
* Que el resultado de las imágenes entregadas por los equipos quede guardado asociado al RUT del paciente.
* Respetar los tiempos de tomas de exámenes, para no generar esperas largas.
* Que tenga la capacidad de resguardar los datos de los pacientes y del servicio.
* Que pueda ver la disponibilidad de personal, vacaciones, licencias médicas, permisos administrativos.
* Que se puedan generar recordatorios de citas, envío de notificaciones por SMS o e-mail.
* Que cada persona tenga su propia cuenta de acceso.
* Que quede registro de las acciones de cada usuario.
* Que con el RUT de la persona se pueda buscar si tiene citas pendientes.