# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E4.jpg" width="600"/>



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

## Crear pedido de cierre
**Objetivo**\
Crear un pedido de cierre de la campaña.

**Actores**
* Owner
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* La campaña está en estado "Creada" y han pasado 14 días desde su creación o la campaña está en estado "Activa".
* El usuario está en la sección de pedidos de cierre de la campaña.

**Flujo Principal**
1. El usuario hacer click en el botón "Crear pedido".
2. El sistema abre una modal con los campos "Titulo" y "Descripción" para ser llenados por el usuario.
3. El usuario llena ambos campos.
4. El usuario hace click en el botón "Crear".
* Si alguno de los campos está vacío se sigue por el flujo de exepción **E1**.
5. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E2**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
3. Una vez minado el bloque con la transacción la pantalla refresca los pedidos de cierre y el nuevo pedido aparece como el primero con los datos otorgados por el usuario, un sólo voto positivo (el suyo) y fecha de cierre de votación en siete días.

**Flujos de excepción**

**E1: el usuario no llenó alguno de los campos**
1. El sistema muestra un error informando que es necesario que los campos tengan valores para crear el pedido de cierre.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea crear el pedido de cierre e el flujo de ejecución sigue por el punto 2 del flujo principal.

**E2: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea crear el pedido de cierre el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* Hay un nuevo pedido de cierre para ser votado por los contribuyentes de la campaña. 


## Ver lista de pedidos de cierre
**Objetivo**\
Ver lista de pedidos de cierre de la campaña anteriormente creados por el Owner o por un Contribuyente.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.

**Flujo Principal**
1. El usuario hace click en la opción "Pedidos de cierre" del menú lateral.
2. El usuario visualiza la pantalla de pedidos de cierre:
* Si no hay pedidos de cierre, el sistema muestra una leyenda explicando que aún no hay pedidos creados.
* Si hay pedidos de cierre el usuario visualiza una lista de pedidos de cierre con título, fecha y una parte de la descripción, ordenados de manera descendente por fecha y en la parte inferior el paginado de la lista si la cantidad total supera a 3 (tres) pedidos de cierre para que pueda visualizar el resto cambiando de página.


## Ver detalle de un pedido de cierre
**Objetivo**\
Ver detalle de un pedido de cierre para la campaña anteriormente creados por el Owner o por un Contribuyente.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está en la sección de pedidos de cierre de campaña.

**Flujo Principal**
1. El usuario hace click en el pedido de cierre listado del que desea conocer los detalles.
2. El usuario visualiza la pantalla de detalle de pedido de cierre:
* Título
* Fecha
* Descripción
* Estado
* Autor
* Fecha de cierre de votación
* Cantidad de votos positivos
* Cantidad de votos negativos
* Botones para aprobar y desaprobar el pedido de cierre sólo si el usuario es **Contribuyente**, si no venció el tiempo de votación y no fue votada por el mismo usuario antes. 
* Botón para cerrar el pedido de cierre solo sí el usuario es **Contribuyente** o **Owner** y el periodo de votación terminó y aún no ha sido cerrada.
* Botón para volver a la sección de pedidos de cierre de campaña.


## Aprobar pedido de cierre
**Objetivo**\
 Aprobar un pedido de cierre anteriormente creado por el Owner o por un Contribuyente.

**Actores**
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de cierre que desea votar.
* El usuario no ha votado anteriormente el mismo pedido de cierre.
* Aún no ha terminado el tiempo de votación del pedido de cierre.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de cierre.
2. El usuario hacer click en el botón "Aprobar".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de cierre y se inhabilitan tanto el botón para aprobarlo como para desaprobarlo ya que el usuario lo ha votado.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea aprobar la pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de cierre tiene un voto positivo más y el usuario ya no puede votar nuevamente ese pedido.
* Se agrega a la vista en ese pedido para ese usuario un label que indique ya votó ese pedido. 



## Desprobar pedido de cierre
**Objetivo**\
 Desprobar un pedido de cierre anteriormente creado por el el Owner o por un Contribuyente.

**Actores**
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de cierre que desea votar.
* El usuario no ha votado anteriormente el mismo pedido de cierre.
* Aún no ha terminado el tiempo de votación del pedido de cierre.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de cierre.
2. El usuario hacer click en el botón "Desaprobar".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de cierre y se inhabilitan tanto el botón para aprobarlo como para desaprobarlo ya que el usuario lo ha votado.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea desaprobar el pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de cierre tiene un voto negativo más y el usuario ya no puede votar nuevamente ese pedido.
* Se agrega a la vista en ese pedido para ese usuario un label que indique ya votó ese pedido. 



## Cerrar pedido de cierre
**Objetivo**\
 Cerrar un pedido de cierre anteriormente creado por el Owner o por un Contribuyente para el que ya ha pasado el tiempo de votación.

**Actores**
* Contribuyente
* Owner

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* El usuario está visualizando el pedido de cierre que desea cerrar.
* Ha finalizado el tiempo de votación del pedido de cierre.

**Flujo Principal**
1. El usuario visualiza los datos del pedido de cierre.
2. El usuario hacer click en el botón "Cerrar Pedido".
3. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
4. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de cierre y desaparece el botón para cerrar el pedido.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea cerrar el pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El pedido de cierre está cerrado y ahora el estado es "Aprobado" sí sólo sí los votos positivos fueron mayores a los negativos. Caso contrario el estado es "Desaprobado".
* Si el estado es "Aprobado" la campaña está cerrada y se inhabilitan las acciones que creación y votación. Sólo se conservan las acciones de visualización de datos y se habilita la acción de retirar los fondos restantes para los miembros de la campaña.
* Si además el autor fue el **Owner** el estado de la campaña cerrada es "Exitosa".
* Si además el autor fue un **Contribuyente** el estado de la campaña cerrada es "Cerrada".


## Retirar fondos restantes
**Objetivo**\
 Un contribuyente pueda retirar de los fondos que sobraron el proporcional que invirtió del total recaudado.

**Actores**
* Contribuyente

**Pre-condición**
* El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.
* La campaña está en estado "Cerrada" o "Exitosa".
* El usuario está ubicado en sección de datos generales de una campaña.

**Flujo Principal**
1. El usuario hacer click en el botón "Retirar fondos".
2. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E1**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
3. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del pedido de cierre mostrando la cantidad de fondos que quedan, desaparece el botón para retirar fondos y el usuario recibe la información de cuantos fondos fueron transferidos a su wallet.

**Flujos de excepción**

**E1: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea cerrar el pedido el flujo de ejecución sigue por el punto 2 del flujo principal.

**Post-condición**
* El usuario Contribuyente ya no puede hacer otras acciones sobre la campaña más que visualizar los datos.


