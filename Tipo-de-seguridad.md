DETERMINE Y DESCRIBA QUE TIPO DE SEGURIDAD IMPLEMENTARÍA PARA ESTA APP.

Para esta app puedo utilizar servicios rest con peticiones https entre el cliente y el servidor, para aumentar el grado de seguridad podríamos incluir un servicio de login enviando el GUID del dispositivo cifrado junto con el usuario y la contraseña, también podríamos implementar un servicio de autenticación por medio de SMS al igual que funciona whatsapp,
de esta forma podemos manejar un toquen de sesión en la aplicación para que el usuario esté autenticado desde un solo dispositivo y garantizamos que los WebService serán consumidos desde un dispositivo android y desde la aplicación.

ANIMACIONES

Para la mejorar fluidez de las animaciones podríamos correr un servicio en background que se encargue de correr el loop (Animación de marcadores) mas veces por segundo y por medio de un receiver actualizar la ubicación del marcador.  
