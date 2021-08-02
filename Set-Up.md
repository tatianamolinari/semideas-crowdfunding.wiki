# Requisitos

`node version >= 12.0.0`  
`npm >= 6.9.0`

# Herramientas

## Truffle
`npm install -g truffle`

## Ganache
1. Descargar la versión de ganache desde el [sitio oficial de truffle](https://www.trufflesuite.com/ganache).
2. Darle permisos de ejecución  
`chmod 755 ganache-2.4.0-beta.0-linux-x86_64.AppImage`  
3. Hacer doble click en la imagen para iniciar ganache.  

![](https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/otros/set_up/ganache_open.png)


## Metamask
1. Agregar la extensión de [Metamask](https://metamask.io/) al browser que se va a utilizar para interactuar con la aplicación.
2. Crear una wallet (siguiendo este [tutorial](https://www.youtube.com/watch?v=GNPz-Dv5BjM&t=120s&ab_channel=MetaMask)) para loguearse en el browser. 
4. Con ganache funcionado, [configurar la red correcta en metamask](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Configurar-red-en-metamask).
3. Con la red configurada y seleccionada, [importar cuentas desde ganache a metamask](https://github.com/tatianamolinari/semideas-crowdfunding/wiki/Agregar-account-a-metamask).  

![](https://github.com/tatianamolinari/semideas-crowdfunding/blob/main/documentation/otros/set_up/add_accounts_imported.png)
  
Las cuentas de ganache son las utilizadas en el script de creación de campañas de prueba. El owner de cada contrato siempre es la cuenta con index 0. Los contribuyentes son las siguientes siete cuentas. Por lo tanto, según que cuenta esté cargada y seleccionada en la wallet al utilizar la aplicación habrá diferentes funcionalidades disponibles (si se utiliza otras cuentas se verá la aplicación como usuario externo).


## Bajar código
`git clone https://github.com/tatianamolinari/semideas-crowdfunding.git`

## Instalar dependencias

`cd semideas-crowdfunding`  
`npm install`  
`cd client`  
`npm install`

# Aplicación y test

Tanto para correr los test del contrato como para levantar la aplicación local es necesario:

* Que Ganache esté corriendo
* En el archivo `truffle-config.js` que se encuentra en la raíz del proyecto, los valores del puerto, del host y de la network id de la red de development deben ser los mismos que los que figuran en la parte superior de Ganache (por defecto es son `7547`, `127.0.0.1` y `5777` respectivamente)

## Deploy
`cd semideas-crowdfunding`  
`npx truffle deploy`

## Correr test

### Test de contratos
`cd semideas-crowdfunding`  
`npx hardhat coverage`

### Test componentes de React
`cd semideas-crowdfunding/client`  
`npm run coverage`

## Levantar aplicación

### Crear campañas de prueba en diferentes estados
Es necesario crear las campañas de prueba en la red local ya que la blockchain es nuestro "blackend".  

`cd semideas-crowdfunding`  
`npx truffle exec scripts/createCampaigns.js`  

### Levantar el servidor
`cd semideas-crowdfunding/client`  
`npm start`    
  
Por defecto se levanta en `http://localhost:3000`  
