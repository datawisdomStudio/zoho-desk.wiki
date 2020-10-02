# Requerimientos:
* Cuenta de Zoho con organización de Zoho Desk Activa (Utilizar Zoho Desk).
* Google Data Studio Account

# Permisos solicitados a Google Data Studio
* auth/script.external_request
> Consultamos servicios de Zoho Desk para obtener los datos para data studio. Interactuamos con servicios propios para validar la licencia y automatizar la lectura de los servicios. Esta información es almacenada en el servicio de cache con el fín de mejorar los tiempos de respuesta. El fin de esta información es exclusivamente ser mostrada en losi nformes definidos por el usuario.
* auth/userinfo.email
> El correo electrónico del propietario de la fuente es utilizado para registrar en nuestros servicios la utilización de la cuenta. El uso del conecto implica la subscripción a nuestro servicio de forma gratuita. 

# Permisos solicitados Zoho Desk
*Desk.tickets.READ
> Obtenemos el detalle de los tickets para facilitar esta información a la herramienta data studio. Estos datos son guardados en la cache del servicio para reducir el consumo de api y el tiempo de respuesta.

*Desk.settings.READ

> Permiso necesario para poder obtener tus organizaciones y facilitar la configuración

*Desk.basic.READ
> Permiso necesario para poder obtener tus organizaciones y facilitar la configuración
 