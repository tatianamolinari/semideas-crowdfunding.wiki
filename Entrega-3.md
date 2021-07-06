# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E3a.jpg" width="600"/>



## **Referencias**:
* Verde: Nuevo caso de uso.
* Naranja: Caso de uso modificado.
* Azul: Caso de uso existente.

## **Roles**:
Existen 3 tipos de roles en el sistema: 
* Usuario externo\
Es el usuario que no creo la campaña actual y tampoco ha contribuido aún.
* Contribuyente\
Es el usuario que ya ha contribuido en la campaña actual.
* Owner\
Es el usuario que ha creado la campaña.

# Casos de uso nuevos

## Activar campaña
**Objetivo**\
Activar campaña luego de que las contribuciones recibidas sean mayores o iguales a las necesarias.

**Actores**
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* Las contribuciones suman una cantidad mayor o igual al monto a recaudar especificado al crear la campaña.

**Flujo Principal**
1. El usuario visualiza los datos principales de la campaña y sólo si es es el **Owner** puede visualizar el botón para activar la campaña.
2. El usuario hacer click en el botón "Activar campaña".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del contrato y desaparece el botón para activar la campaña para el **Owner** y el que permite contribuir.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea activar la campaña el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El status de la campaña pasa de ser "Creada" a "Activa" y ahora ningún **Usuario externo** podrá contribuir. 


## Ver lista de avances
**Objetivo**\
Ver lista de avances de la campaña anteriormente creados por el Owner.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.

**Flujo Principal**
1. El usuario hace click en la opción "Avances" del menú lateral.
2. El usuario visualiza la pantalla de avances:
* Si no hay avances, el sistema muestra una leyenda explicando que aún no hay avances subido.
* Si hay avances el usuario visualiza una lista de avances con foto, título, fecha y una parte de la descripción, ordenados de manera descendente por fecha y en la parte inferior el paginado de la lista si la cantidad total supera a 4 (cuatro) avances para que pueda visualizar el resto cambiando de página.


## Ver detalle de un avance
**Objetivo**\
Ver detalle de un avance de la campaña anteriormente creado por el Owner.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está en la sección de avances de campaña.

**Flujo Principal**
1. El usuario hace click en el avance listado del que desea conocer los detalles.
2. El usuario visualiza la pantalla de detalle de avance:
* Título
* Fecha
* Descripción
* Fotos del avance.
* Botón para volver a la sección de avances de campaña.


## Ver lista de pedidos de presupuesto
**Objetivo**\
Ver lista de pedidos de presupuesto de la campaña anteriormente creados por el Owner.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.

**Flujo Principal**
1. El usuario hace click en la opción "Pedidos de presupuesto" del menú lateral.
2. El usuario visualiza la pantalla de pedidos:
* Si no hay pedidos, el sistema muestra una leyenda explicando que aún no hay pedidos subidos.
* Si hay pedidos el usuario visualiza una lista de pedidos con título, fecha y una parte de la descripción, ordenados de manera descendente por fecha y en la parte inferior el paginado de la lista si la cantidad total supera a 3 (tres) pedidos para que pueda visualizar el resto cambiando de página.


## Ver detalle de un pedido de presupuesto
**Objetivo**\
Ver detalle de un pedido de presupuesto para la campaña anteriormente creado por el Owner.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está en la sección de pedidos de presupuesto de campaña.

**Flujo Principal**
1. El usuario hace click en el pedido de presupuesto listado del que desea conocer los detalles.
2. El usuario visualiza la pantalla de detalle de pedido:
* Título
* Fecha
* Descripción
* Estado
* Fondos a retirar
* Destinatario
* Fecha de cierre de votación
* Cantidad de votos positivos
* Cantidad de votos negativos
* Botones para aprobar y desaprobar la propuesta sólo si el usuario es **Contribuyente**, si no venció el tiempo de votación y no fue votada por el mismo usuario antes. 
* Botón para cerrar la propuesta solo sí el usuario es **Contribuyente** o **Owner** y el periodo de votación terminó y aún no ha sido cerrada.
* Botón para transferir los fondos si el usuario es el **Owner** y el pedido fue aprobado y cerrado anteriormente.
* Botón para volver a la sección de pedidos de presupuesto de campaña.


## Aprobar pedido de presupuesto
**Objetivo**\
 Aprobar un pedido de presupuesto anteriormente creado por el Owner.

**Actores**
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de presupuesto que desea votar.
* El usuario no ha votado anteriormente el mismo pedido de presupuesto.
* Aún no ha terminado el tiempo de votación del pedido de presupuesto.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de presupuesto.
2. El usuario hacer click en el botón "Aprobar".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de presupuesto y se inhabilitan tanto el botón para aprobarlo como para desaprobarlo ya que el usuario lo ha votado.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea aprobar la pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de presupuesto tiene un voto positivo más y el usuario ya no puede votar nuevamente ese pedido.
* Se agrega a la vista en esa propuesta para ese usuario un label que indique ya votó ese pedido. 



## Desprobar pedido de presupuesto
**Objetivo**\
 Desprobar un pedido de presupuesto anteriormente creado por el Owner.

**Actores**
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de presupuesto que desea votar.
* El usuario no ha votado anteriormente el mismo pedido de presupuesto.
* Aún no ha terminado el tiempo de votación del pedido de presupuesto.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de presupuesto.
2. El usuario hacer click en el botón "Desaprobar".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de presupuesto y se inhabilitan tanto el botón para aprobarlo como para desaprobarlo ya que el usuario lo ha votado.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea desaprobar el pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de presupuesto tiene un voto negativo más y el usuario ya no puede votar nuevamente ese pedido.
* Se agrega a la vista en esa propuesta para ese usuario un label que indique ya votó ese pedido. 



## Cerrar pedido de presupuesto
**Objetivo**\
 Cerrar un pedido de presupuesto anteriormente creado por el Owner para el que ya ha pasado el tiempo de votación.

**Actores**
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de presupuesto que desea cerrar.
* Ha finalizado el tiempo de votación del pedido de presupuesto.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de presupuesto.
2. El usuario hacer click en el botón "Cerrar Pedido".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de presupuesto y desaparece el botón para cerrar el pedido.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea cerrar el pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de presupuesto está cerrado y ahora el estado es "Aprobado" sí sólo sí los votos postivos fueron mayores a los negativos. Caso contrario el estado es "Desaprobado".
* Si el estado es "Aprobado" aparece el botón para transferir los fondos aprobados y puede verlo sólo el **Owner**.




## Retirar fondos aprobados
**Objetivo**\
 Transferir los fondos un pedido de presupuesto anteriormente aprobado a la cuenta de destinatario.

**Actores**
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de presupuesto del que desea transferir los fondos.
* El pedido de presupuesta ya está aprobado.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de presupuesto.
2. El usuario hacer click en el botón "Transferir fondos".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de presupuesto y de la campaña, también desaparece el botón para cerrar el pedido.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea transferir los fondos del pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de presupuesto está en estado "Exitoso" y ahora sólo puede ser visualizado.
* Los fondos fueron transferidos al destinatario del pedido.
* En los datos de la campaña los fondos restantes bajan en la cantidad del valor del pedido.


