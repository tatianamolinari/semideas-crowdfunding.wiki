# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E2.jpg" width="600"/>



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
Visualizar los datos principales de una campaña pre existente reales tanto desde solidity como desde IPFs.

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

