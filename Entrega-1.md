# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E1.jpg" width="600"/>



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

# Casos de uso

## Ver campaña
**Objetivo**\
Visualizar los datos principales de una campaña pre existente desde solidity y datos mock que son los que luego se visualizarían desde IPFs.

**Actores**
* Usuario externo
* Contribuyente
* Owner

**Pre-condición**\
El usuario tiene instalada la extensión de metamask y está logueado o se loguea al abrirse el pop-up de metamask cuando carga la página.

**Flujo Principal**
1. El usuario entra en la pagina principal de la página y espera el tiempo de carga de datos.
* Si el usuario no seleccionó la red correcta en metamask se ejecuta el flujo de excepción **E1**.
2. El usuario visualiza los datos principales de la campaña y puede acceder al menú lateral de navegación.
* Sólo si el usuario es un **Usuario Externo** puede visualizar el botón para contribuir con la campaña.

**Flujos de excepción**

**E1: el usuario no seleccionó la red correcta en metamask**
1. El sistema muestra un error en el que informa que debe elegir la red correcta y des habilita la navegación de la página.
2. El usuario selecciona la red correcta en metamask y refresca la página. 
3. El flujo de ejecución sigue por el punto 2 del flujo principal.


## Contribución
**Objetivo**\
Contribuir con una campaña.

**Actores**
* Usuario externo

**Pre-condición**\
El usuario tiene instalada la extensión de metamask, está logueado y en la pantalla de la visualización de la campaña.

**Flujo Principal**
1. El usuario hace click en el botón "Contribuir".
2. El sistema muestra una modal con un input para agregar la contribución que desea hacer el usuario.
* Si el usuario hace click en el botón "Cancelar" termina el caso del uso.
3. El usuario ingresa el monto y hace click en el botón "Aceptar" y el botón para contribuir es deshabilitado.
* Si el monto es menor al mínimo se sigue por el flujo de excepción **E1**.
4. El browser abre la ventana de metamask para autorizar la transacción. 
* Si el usuario cancela la transacción desde metamask se sigue por el flujo de excepción **E2**.
* Si el usuario acepta la transacción desde metamask se espera el minado del bloque.
5. Una vez minado el bloque con la transacción la pantalla refresca los datos principales del contrato y desaparece el botón de contribución.

**Flujos de excepción**

**E1: el monto ingresado es menor al mínimo**
1. El sistema muestra una ventana con error en el que informa que debe ingresar un monto mayor al mínimo.
2. El usuario selecciona "Aceptar" y el flujo de ejecución sigue por el punto 2 del flujo principal.
**E2: el usuario no acepta la transacción desde metamask**
1. El sistema muestra un error en el que informa que para concluir la acción correctamente debe aceptar la acción desde metamask.
2. El usuario hace click en "Aceptar" o cierra el mensaje.
3. Si el usuario desea contribuir con la campaña el flujo de ejecución sigue por el punto 1 del flujo principal.


**Post-condición**
* El **Usuario externo** pasa a tener un rol ahora de **Contribuyente**. 
