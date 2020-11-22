| Field | Type | Label | Semantics | By default | Aggregation | Description |
| :--- | :--- |---: | ---: | ---: | ---: | ---: |
| id | types.NUMBER | Id | Dimension |  |  | Identificador del ticket |
| ticketNumber | types.NUMBER | Ticket number | Dimension |  |  | Número de referencia del ticket |
| layoutId | types.NUMBER | Layout id | Dimension |  |  | Id. layout |
| email | types.TEXT | Email | Dimension |  |  | Email destino |
| phone | types.TEXT | Phone | Dimension |  |  | Teléfono |
| subject | types.TEXT | Subject | Dimension |  |  | Asunto |
| status | types.TEXT | statusType | Dimension |  |  | Estado del tickets |
| statusType | types.TEXT | Status type | Dimension |  |  | Tipo de estado del ticket |
| createdTime | types.YEAR_MONTH_DAY_HOUR | Created time | Dimension |  |  | Creación |
| category | types.TEXT | Category | Dimension |  |  | Categoria |
| subcategory | types.TEXT | Subcategory | Dimension |  |  | Subcategoria |
| priority | types.TEXT | Priority | Dimension |  |  | Prioridad |
| channel | types.TEXT | Channel | Dimension |  |  | Canal de entrada |
| dueDate | types.YEAR_MONTH_DAY_HOUR | Due date | Dimension |  |  | Fecha de vencimiento |
| responseDueDate | types.YEAR_MONTH_DAY_HOUR | Response due date | Dimension |  |  | Fecha vencimiento respuesta |
| commentCount | types.NUMBER | Comment count | Metric |  |  | Número de comentarios |
| sentiment | types.TEXT | Sentiment | Dimension |  |  | Sentimiento |
| threadCount | types.NUMBER | Thread count | Metric | 1 |  | Número de hilos |
| onholdTime | types.YEAR_MONTH_DAY_HOUR | On hold time | Dimension |  |  | Tiempo en pausa |
| deparmentId | types.NUMBER | Deparment id | Dimension |  |  | Id. del departamento |
| contactId | types.NUMBER | Contact id | Dimension |  |  | id. del Contacto |
| productId | types.NUMBER | Product id | Dimension |  |  | id. del producto |
| assigneeId | types.NUMBER | Assignee id | Dimension |  |  | id. del agente |
| teamId | types.NUMBER | Team id | Dimension |  |  | id. del equipo |
| channelCode | types.TEXT | Channel code | Dimension |  |  | Código de canal |
| webUrl | types.TEXT | Web url | Dimension |  |  | Dirección web |
| isSpam | types.BOOLEAN | Is spam | Dimension |  |  | Spam |
| customerResponseTime | types.YEAR_MONTH_DAY_HOUR | Customer response time | Dimension |  |  | Tiempo de respuesta del cliente |
| isArchived | types.BOOLEAN | Is archived | Dimension |  |  | Archivado |
| isRead | types.BOOLEAN | Is read | Metric |  |  | Leido |
| language | types.TEXT | Language | Dimension |  |  | Idioma |
| closedTime | types.YEAR_MONTH_DAY_HOUR | Closed Time | Dimension |  |  | Cierre |
| sharedCount | types.NUMBER | Shared count | Metric |  |  | Veces compartido |
| source.appName | types.TEXT | Source.App Name | Dimension |  |  | Aplicacion de orígen |
| source.type | types.TEXT | Source.Type | Dimension |  |  | Tipo de orígen |
| source.extId | types.TEXT | Source.ExtId | Dimension |  |  | Id. de origen externo |
| source.permalink | types.TEXT | Source.Permalink | Dimension |  |  | Enlace permanente del origen |
| source.appPhotoURL | types.TEXT | Source.App Photo URL | Dimension |  |  | Imagen del origen |
| contact.firstName | types.TEXT | Contact.First Name | Dimension |  |  | Nombre del contacto |
| contact.lastName | types.TEXT | Contact.Last Name | Dimension |  |  | Apellidos del contacto |
| contact.phone | types.TEXT | Contact.Phone | Dimension |  |  | Teléfono del contacto |
| contact.mobile | types.TEXT | Contact.Mobile | Dimension |  |  | Móvil del contacto |
| contact.id | types.TEXT | Contact.Id | Dimension |  |  | Id. del contacto |
| contact.type | types.TEXT | Contact.Type | Dimension |  |  | Tipo de contacto |
| contact.email | types.TEXT | Contact.Email | Dimension |  |  | Correo del contacto |
| department.name | types.TEXT | Department.Name | Dimension |  |  | Nombre del departamento |
| department.id | types.TEXT | Department.Id | Dimension |  |  | Id. del departamento |
| team.name | types.TEXT | Team.Name | Dimension |  |  | Nombre del equipo  |
| team.id | types.TEXT | Team.Id | Dimension |  |  | Id. equipo |
| assignee.firstName | types.TEXT | Assignee.First name | Dimension |  |  | Nombre de agente |
| assignee.lastName | types.TEXT | Assignee.Last name | Dimension |  |  | Apellido de agente |
| assignee.photoURL | types.TEXT | Assignee.Photo url | Dimension |  |  | Foto de agente |
| assignee.id | types.TEXT | Assignee.Id | Dimension |  |  | Id. de agente |
| assignee.email | types.TEXT | Assignee.Email | Dimension |  |  | Correo del agente |
| tag | types.TEXT | Tag | Dimension | 1 |  | Etiqueta |
| contact_alias | types.TEXT | Contact alias | Dimension |  |  | Alias del contacto |
| contact_account | types.TEXT | Contact account | Dimension |  |  | Cuenta del contacto |
| daysToClose | types.NUMBER | Days to close | Metric |  |  | Días para cierre |