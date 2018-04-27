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
CURL http://<URI>/hashblock/decode/<address> e.g. /hashblock/decode/UTXQ/*&ERUEJhUUU=  result: 5 bags of peanuts

I need different URL's for PowerApps connectors.
CURL http://<URI>/hashblock/decode/proposals/<address>
CURL http://<URI>/hashblock/decode/votes/<address>
CURL http://<URI>/hashblock/decode/settings/<address>
CURL http://<URI>/hashblock/decode/utxqs/<address>
CURL http://<URI>/hashblock/decode/mtxqs/<address>
```