Welcome to the INF225P201G21 wiki!

* [Go to Proyecto](Proyecto-Software-de-Toma-de-Horas)

# Agenda

## H1
* Actualizamos los integrantes del grupo.
* Hicimos el análisis del proyecto anterior utilizando SEMAT.
* Discriminamos entre los alfas y escogimos los dos que consideramos más preferentes.
* Identificamos riesgos.

## H2
* Actualizamos los objetivos y criterios de éxito.
* Identificamos los [actores relevantes](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Actores-Relevantes).
* Actualizamos el [diagrama de contexto](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Diagrama-de-Contexto) y [el modelo de dominio](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Modelo-de-Dominio).
* Incluimos el [proceso descrito por el cliente](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Proceso-descrito-por-el-cliente).
* Creamos la [HU 4](https://github.com/ELGRANJ2014/INF225P201G21/issues/4) y la [HU 5](https://github.com/ELGRANJ2014/INF225P201G21/issues/5) y empezamos a trabajar sobre la primera
* Para el desarrollo de la HU 4 tuvimos que solucionar problemas del proyecto anterior. Concluidos éstos se logró crear un formulario para que usuarios se registren con nombre y contraseña, además se pudo crear el formato de los datos de usuario para ser enviados a la base de datos, y también se creó un método para encriptar las contraseñas. Falta:
  * Definir roles de usuario.
  * Discriminar lo que cada tipo de usuario puede ver.
  * Mostrar en el menú al usuario correctamente ingresado.
  * enlazar la base de datos con el formulario de login.

## H3
* Realización de la [HU 6](https://github.com/ELGRANJ2014/INF225P201G21/issues/6)

![Captura de pantalla 2024-05-10 235204](https://github.com/ELGRANJ2014/INF225P201G21/assets/128939926/3457b7be-eb28-4a9a-b2cf-82cac3db9803)
* **Importante**: esta HU está en la branch agendarHora, próximamente uniremos todo.
* Código de prueba para el endpoint de la HU 6

![Captura de pantalla 2024-05-11 003623](https://github.com/ELGRANJ2014/INF225P201G21/assets/128939926/1150eae5-b945-42f2-8775-6a45f78b3980)
* Por hacer:
  * Implementar pruebas para el otro endpoint
  * Los códigos 404 al parecer tienen que ver con problemas para acceder a la API. Lo solucionaremos.

## H4
* [Evaluación de la arquitectura](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Evaluaci%C3%B3n-de-la-Arquitectura)
* [Iteración de HU's](https://github.com/ELGRANJ2014/INF225P201G21/wiki/Iteraci%C3%B3n-de-HU's)
* [Video](https://youtu.be/4dtYw8ZKrbc)

## H5
* [Inspección de Código](Inspección-de-Código)
* [Pruebas de Carga](Pruebas-de-Carga)
* Para las pruebas de carga se usó la branch AgendarHora con los siguientes endpoints:
  * GET localhost:5010/Paciente/
  * GET localhost:5010/Paciente/{id}
  * Patch localhost:5010/Paciente/{id}