# **Conector:** [Datawisdom.studio - Data Studio Connector to Zoho Desk Tickets](https://datastudio.google.com/datasources/create?connectorId=AKfycbwe1LjBuwbFG5Hd6L9ar1pnFLtJyg3JWEL8CncOcmvxQnWcvMH0Qfr-9RoRAbR2KQozQg)
# Requerimientos:
* Cuenta de Zoho con organización de Zoho Desk Activa (Utilizar Zoho Desk).
* Google Data Studio Account

# Instalación
1. Sigue el siguiente enlace: [Datawisdom.studio - Data Studio Connector to Zoho Desk Tickets](https://datastudio.google.com/datasources/create?connectorId=AKfycbwe1LjBuwbFG5Hd6L9ar1pnFLtJyg3JWEL8CncOcmvxQnWcvMH0Qfr-9RoRAbR2KQozQg)
2. Autoriza el acceso del conector a tu cuenta de Data Studio.
3. Autoriza el acceso del conector a tu cuenta de Zoho Desk.

## Autoriza el acceso del conector a tu cuenta de Data Studio
### Permisos solicitados en Google Data Studio
* auth/script.external_request
> Consultamos servicios de Zoho Desk para obtener los datos para data studio. Interactuamos con servicios propios para validar la licencia y automatizar la lectura de los servicios. Esta información es almacenada en el servicio de cache con el fín de mejorar los tiempos de respuesta. El fin de esta información es exclusivamente ser mostrada en losi nformes definidos por el usuario.
* auth/userinfo.email
> El correo electrónico del propietario de la fuente es utilizado para registrar en nuestros servicios la utilización de la cuenta. El uso del conecto implica la subscripción a nuestro servicio de forma gratuita. 


 *Nota:* En el proceso de configuración, google te avisará que vas a acceder a un origen potencialmente inseguro, estamos trabajando en certificar nuestros conectores, si prefieres esperar a que lo hayamos hecho, te invitamos a suscribirte.

[Suscribirte](https://datawisdom.studio/zoho-desk-data-studio-connector-tickets)

# PASOS INSTALACIÓN CONECTOR Y DASHBOARD
Al autorizar, te aparecerá la siguiente ventana. Haz clic donde indica la imagen siguiente.
![Warning](https://mcusercontent.com/a05d2d01262e2d03a06dd4c79/images/85b52ebc-45e6-46de-8120-6ca174801ee9.png)

Tras haber hecho clic en Configuración avanzada, ahora deberemos hacer clic en Ir a Zoho (No Seguro).

![](https://mcusercontent.com/a05d2d01262e2d03a06dd4c79/images/d9c13a01-df81-4b1f-afcc-809ee824ee5f.png)

#Autoriza el acceso del conector a Zoho Desk

## Permisos solicitados Zoho Desk
*Desk.tickets.READ
> Obtenemos el detalle de los tickets para facilitar esta información a la herramienta data studio. Estos datos son guardados en la cache del servicio para reducir el consumo de api y el tiempo de respuesta.

*Desk.settings.READ

> Permiso necesario para poder obtener tus organizaciones y facilitar la configuración

*Desk.basic.READ
> Permiso necesario para poder obtener tus organizaciones y facilitar la configuración

# Siguientes pasos
Una vez realizados los pasos anteriores,Data Studio te consultará si quieres añadir el informe predeterminado, indica que si. Ahora ya tienes disponible la fuente de datos y el informe de ejemplo.