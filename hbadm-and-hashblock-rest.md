# General
To provide administrators and users with tools to interact with the #B system

# Design principles
* Reuse to the greatest extend possible
  1. Reusable code is located in the `utils/shared` folder 
  2. Protobufs are located in the `utils/protobufs` folder
  3. ETc

## hbadm

## hashblock-rest
#B's REST-API component
### endpoints
```
I need different URL's for PowerApps connectors.
CURL http://<URI>/hashblock/resource-settings/<address>
CURL http://<URI>/hashblock/resource-proposals/<address>
CURL http://<URI>/hashblock/resources/<address>
CURL http://<URI>/hashblock/unit-settings/<address>
CURL http://<URI>/hashblock/unit-proposals/<address>
CURL http://<URI>/hashblock/units/<address>
CURL http://<URI>/hashblock/asks/<address>
CURL http://<URI>/hashblock/tells/<address>
CURL http://<URI>/hashblock/utxqs/<address>
CURL http://<URI>/hashblock/mtxqs/<address>
```