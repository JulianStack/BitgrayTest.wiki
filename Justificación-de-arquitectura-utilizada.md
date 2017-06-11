JUSTIFICACIÓN DE LA ARQUITECTURA


Fecha: 10 de Junio de 2017

Versión: 1

Responsables: Julián Otálora. 


1	ESTILO ARQUITECTÓNICO.

Para la arquitectura he utilizado una arquitectura de 3 capas usando el patrón de diseño MVP y cliente servidor para la comunicación con el WebService por medio de servicio REST.

1.1	Presentación.

Se utilizó arquitectura de 3 capas la cual tiene una capa para la vista, una capa de lógica de negocios, y una capa de datos.

1.2	Justificación.

Se utilizó 3 capas porque permite una mejor delegación atómica de responsabilidades y mayor mantenibilidad del código, en cuanto al patrón utilizado MVP <<Model, View, Presenter>> es un patrón derivado de MVC <<Model, View, Controller>> pero que se adapta mejor al tipo de vistas que se manejan en Android (Activities, Fragments), de esta forma los presentadores se encuentran en la capa de lógica de negocios y los activities son tratados como vistas que implementan lógica de su contenido.




