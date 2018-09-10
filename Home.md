Welcome to the SporTEC wiki!
# SporTEC

***


##  Aspectos Generales
El objetivo de este proyecto es crear una aplicación en Android que consuma recursos
de un servidor web creado en Node.js y utilice MongoDB como el repositorio de datos
NoSQL.

##  Características del Sistema
El sistema a implementar está relacionado con el deporte. Por medio de la aplicación se
podrá hacer un seguimiento de noticias en cualquier lugar, en todo momento. También
permite seguir eventos con toda la información al instante y resultados minuto a minuto
en un solo lugar.
Si eres seguidor de un deporte en específico puedes crear equipos con la comunidad
estudiantil para reunirse a practicar tu deporte, además puedes incentivar la
competitividad a través de retos, los cuales quedarán registrados en el historial y te
subirán de nivel en la tabla de posiciones.

## Aplicación Android
La aplicación debe ser creada en Android, utilizando cualquier dependencia que
consideren pertinente para implementar todo el sistema. A continuación, se detalla las
pantallas y la funcionalidad.

* Pantalla de splash: Se muestra al iniciar la aplicación por unos segundos y luego
desaparece para mostrar la pantalla de inicio de sesión o ir directamente al muro de
noticias en caso de ya tener una sesión existente. Generalmente las pantallas de
splash son de color blanco o del color principal de la aplicación, junto con el logotipo
y nombre de la aplicación.

* Pantalla de inicio de sesión y registro: La pantalla permite iniciar sesión por medio de
alguna red social Facebook, Google o por medio del correo electrónico.
Para registrarse en la aplicación se deben extraer los datos como correo, nombre,
foto de perfil de la red social seleccionada y en caso de no tener se mostrará un
formulario donde el usuario pueda llenar la información requerida. Luego de extraer
la información se le presenta al usuario una lista de deportes para seleccionar por
cuales tiene mayor interés. Después de iniciar sesión, esta debe almacenarse en el
dispositivo de manera que cuando la aplicación se cierre y vuelva a abrirse si ya existe
una sesión activa entonces debe pasar directamente al muro de noticias.

* **Pantalla principal:** Se muestra luego de iniciar sesión, esta contiene:
    * **a.** En la parte superior de la pantalla un icono al lado derecho para desplegar el
buscador de contenido. Al lado izquierdo el botón para desplegar el menú
lateral y en el centro el nombre de la pantalla.
    * **b.** El menú lateral debe mostrar la foto de perfil y el nombre de usuario en la parte
superior. En la parte inferior se muestra el listado de nombres de pantallas
junto a la opción para cerrar sesión. Todas las opciones deben contener un

ícono posicionado al lado izquierdo.
    * **c.** El muro de noticias muestra la imagen de la noticia del día y el título en la parte
superior del muro. Debajo muestra todas las demás noticias, estas deben ser
priorizadas según la preferencia de deportes seleccionada por el usuario.

#  **Buscador de contenido:** Muestra resultados de búsquedas relacionadas a cualquier
texto que coincida con títulos de noticias, nombres de equipos, nombres de deportes
o nombres de usuario. Al seleccionar un resultado deberá mostrar la pantalla
correspondiente al tipo de contenido.
# **Pantalla perfil de usuario:** Muestra y permite editar la información del usuario, como
el nombre, foto de perfil, deportes de preferencia.
## **Pantalla noticia:** Muestra el contenido de una noticia, en la parte superior la imagen
(en caso de tener una), el título de la noticia y el contenido debajo de ella.
## **Pantalla historial de resultados:** Muestra un listado de resultado a partidos o
competiciones en los que mi equipo participó, o el listado de resultados en general.
## **Pantalla perfil equipo:** Muestra el nombre del equipo, una foto y un listado con los
miembros del equipo. En esta pantalla se puede enviar la invitación a otro usuario
para unirlo al equipo o eliminarlo.
## **Pantalla retos:** Por medio de un tab layout en la primera opción se muestra un listado
con los retos asignados a mi equipo. La segunda opción muestra un listado de los
equipos activos ordenados por mayor cantidad de competiciones ganadas, cada ítem
debe tener la opción para registrar un reto a ese equipo.