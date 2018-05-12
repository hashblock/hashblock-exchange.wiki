
The hashblock-exchange repo is equiped with batteries for a quick start and demonstration of value.

Note: If you are a Windows user, see [Windows Users](https://github.com/hashblock/hashblock-exchange/wiki/Build-Locally)

### 1. Download the hashblock-exchange Github repository:

```bash
$ git clone https://github.com/hashblock/hashblock-exchange.git
```

### 2. Build the hashblock-exchange system

Build the hashblock administrative, REST and hashblock TP family docker images. The build will also generates the necessary python protobuf files. To begin, change to the root of the hashblock-exchange repo root directory on your machine and:

```bash
$ bin/build_all
```

### 3. Starting hashblock-exchange
While still in the hashblock-exchange root folder:


```bash
$ docker-compose -f docker/compose/hashblock-local.yaml up
```
The first execution may take a bit to start up due to the download of the `hyperledger/sawtooth` services from DockerHub. Subsequent executions should not take as long.

### 4. Seed hashblock assets
The hashblock-exchange _match_ transaction family uses Unmatched Transaction Quantity (UTXQ) and Matched Transaction Quantity (MTXQ) transactions to record the dual initiating and reciprocating events that comprise a asset exchange.

To load a predefined set of assets (units-of-measure and resources), open a new terminal window on your machine and shell into the `hashblock-admin` container to run the asset batch loader :

```bash
$ docker exec -it hashblock-admin bash
root@c03622398ff5:# hbadm batch asset --file /project/hashblock-exchange/sampledata/asset_batch.json
```
