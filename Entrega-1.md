# Diagrama casos de uso


<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/casos_de_uso_E1.jpg" width="600"/>



## **Referencias**:
* Verde: Nuevo caso de uso.
* Amarillo: Caso de uso modificado.
* Blanco: Caso de uso existente.

**## Roles**
Existen 3 tipos de roles en el sistema: 
* Usuario externo
Es el usuario que no creo la campaña actual y tampoco ha contribuido aún.
* Contribuyente
Es el usuario que ya ha contribuido en la campaña actual.
* Owner
Es el usuario que ha creado la campaña.

# Casos de uso

## Ver campaña
**Objetivo**
Visualizar los datos de la campaña pre existente.

**Actores**
* Usuario externo
* Contribuyente
* Owner


**Escenario**
El usuario público visualiza las necesidades cargadas en el mapa, así como también las categorías disponibles para filtrar el mapa.
El usuario público filtra lo que se visualiza en el mapa por alguna de las categorías disponibles.
**Post-condición**
Las necesidades cargadas se visualizan en el mapa.
El sistema filtra el mapa de necesidades por esa categoría, si ésta es válida.