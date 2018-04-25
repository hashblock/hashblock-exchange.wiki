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
CURL GET http://hashblock-rest/decode/<protobuf>/<encoding>   e.g. /decode/UTXQ/*&ERUEJhUUU=  result: 5 bags of peanuts
```