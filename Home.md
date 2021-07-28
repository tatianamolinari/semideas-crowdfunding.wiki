## Diagrama de arquitectura
<br>
El siguiente diagrama de arquitectura corresponde a la visualización de los datos principales de una campaña existente donde:

* El componente **ContainerInfo** conoce a los servicios **IPFSService** y **CampaignService** en los que delega la obtención de la información guardada en **_IPFS_** (título, descripción e imágenes) y de la información guardada en la _**blockchain de Ethereum**_ (owner, contribución mínima, contribuyentes, balance del contrato, status, etc).  
* El componente **DisplayContent** recibe los datos principales de la campaña existente y los muestra.
* El componente **ContributeModal** recibe sólo la contribución mínima pedida en la campaña y sólo es renderizado si el usuario no es contribuyente en la campaña y tampoco es el owner.
* El servicio **IPFSService** se conecta a un nodo de **_IPFS_** que provee **_Infura_** para obtener los datos anteriormente guardados.
* El servicio **CampaignService** se conecta a un nodo de la _**blockchain de Ethereum**_ local para obtener los datos de la campaña existente que se desea mostrar.

<br>
<br>

<img src="https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/entregas/diagrama_de_arquitectura_v2.png" width="500"/>

<br>
<br>
<h2>Set up del proyecto</h2>
[Como levantar el proyecto local](* [Entrega 1](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Entrega-1))

<br>
<br>
<h1>Documentación de diferentes entregas</h1>

* [Entrega 1](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Entrega-1)
* [Entrega 2](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Entrega-2) 
* [Entrega 3](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Entrega-3)
* [Entrega 4](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Entrega-4)