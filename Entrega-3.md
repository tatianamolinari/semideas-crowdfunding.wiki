# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E3.jpg" width="600"/>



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


