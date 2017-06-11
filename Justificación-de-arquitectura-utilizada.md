JUSTIFICACIÓN DE LA ARQUITECTURA


Fecha: 10 de Junio de 2017

Versión: 1

Responsables: Julián Otálora. 


1	ESTILO ARQUITECTÓNICO.

Para la arquitectura he utilizado una arquitectura de 3 capas usando el patrón de diseño MVP y cliente servidor para la comunicación con el WebService por medio de servicio REST.

1.1	Presentación.

La arquitectura seleccionada para la realización de la prueba es una arquitectura clásica a tres capas: Presentación,  lógica de negocio y persistencia, sumada a una API de servicios RESTful expuestos por el servidor.

1.2	Justificación.

Se eligió 3 capas debido a la enorme mantenibilidad que esta otorga al código fuente del proyecto durante el ciclo de vida de este y a la facilidad para desarrollar ágilmente gracias a una definición y delegación de responsabilidades más clara y precisa, simplificando así su mantenimiento en el caso de que se deseara una longeva esperanza de vida para la aplicación y además su fácil modificación en caso de ser requerida como se mencionó anteriormente.

En cuanto al patrón utilizado MVP <<Model, View, Presenter>> es un patrón derivado de MVC <<Model, View, Controller>> pero que se adapta mejor al tipo de vistas que se manejan en Android <<Activities, Fragments>>, de esta forma los presentadores se encuentran en la capa de lógica de negocios y los activities son tratados como vistas que implementan lógica solo de su contenido visual.




