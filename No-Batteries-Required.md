
The hashblock-exchange repo is equiped with batteries for a quick start and demonstration of value.

Note: If you are a Windows user, see [[Windows Docker Users|Build-Locally#windows]]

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
The hashblock-exchange *_match_* transaction family (match-tp) uses Unmatched Transaction Quantity (UTXQ) and Matched Transaction Quantity (MTXQ) transactions to record the dual initiating and reciprocating events that comprise a asset exchange.

In order to demonstrate the match-tp it is necessary to leverage the hashblock-exchange *_asset_* transaction family (asset-tp), which is responsible for the proposal of and voting acceptance of new asset types (units-of-measure and resources) on the chain. There is a sample file to seed a few assets onto the chain. Open a new terminal window on your machine and shell into the `hashblock-admin` container to run the asset batch loader:

```bash
$ docker exec -it hashblock-admin bash
root@c03622398ff5:/path# hbadm batch asset --file /project/hashblock-exchange/sampledata/asset_batch.json
```

### 5. Confirm assets load
hashblock-exchange includes a RESTful application called `hashblock-rest` (ingenious, right?) supporting the viewing of existing assets and exchanges. From your browser window, load the generic hashblock-rest UI by entering either `localhost:8000`, `http://localhost:8000` or `http://127.0.0.1:8000`and:

1. Click on the 'List Operations' option on the right side of the screen. This will expand all the entry points to hashblock-rest
2. Find the 'GET /hashblock/resources' endpoint and expand by clicking on it
3. Click the 'Try it out!' button

You should see something similar to this:
```json
{
  "dimension": "resource",
  "family": "asset",
  "data": [
    {
      "link": "http://localhost:8000/hashblock/resource/95768292a8fd5bb58965ec1c84240392786f6c8903c835db341bf83ef9c99ef8166486",
      "name": "USD",
      "system": "currency",
      "value": "7"
    },
    {
      "link": "http://localhost:8000/hashblock/resource/95768292a8fd5bb589c235540af534e2566045444a5cf702da28a024de63e9e484cbb3",
      "name": "peanuts",
      "system": "food",
      "value": "3"
    },
    {
      "link": "http://localhost:8000/hashblock/resource/95768292a8fd5bb589c235546700f676551a0094ce8741fc30495c12d06cd25873ad28",
      "name": "hay",
      "system": "food",
      "value": "13"
    }
  ]
}
```
Confirm the units-of-measure assets have been loaded by using the 'GET /hashblock/units' endpoint. You should see results that resemble:
```json
{
  "dimension": "unit",
  "family": "asset",
  "data": [
    {
      "link": "http://localhost:8000/hashblock/unit/95768292a8fd95638293ece52b2922cf0b61dec428945a2c082d8a541c8430c6c83e79",
      "name": "bales",
      "system": "imperial",
      "value": "11"
    },
    {
      "link": "http://localhost:8000/hashblock/unit/95768292a8fd95638293ece57f71442842b94b05eb073f6262fbbe99719872add283e5",
      "name": "bags",
      "system": "imperial",
      "value": "2"
    },
    {
      "link": "http://localhost:8000/hashblock/unit/95768292a8fd95638293ece5840cfc6285878464c36c9aa819d8373729eda14c3e701f",
      "name": "$",
      "system": "imperial",
      "value": "5"
    },
    {
      "link": "http://localhost:8000/hashblock/unit/95768292a8fd95638293ece5a6c9aeaa1994d59a6cbd6c1447b91c74da5a9d1f969939",
      "name": "unity",
      "system": "imperial",
      "value": "1"
    }
  ]
}
```

For more information regarding assets see [[Assets|Theory-of-Operations#asset]]

### 6. Create an initiating transaction
As noted, the core value proposition of hashblock-exchange is recording of the dual initiating and reciprocating (dualities) events that comprise asset exchanges. To exemplify this, we will use a potential as in an 'ask'/'tell' duality.

An example would be:

One party 'asks': "How much for 5 bags of peanuts". (Where 5 is a quantity value, bags is a unit-of-measure and peanuts are the resource assets respectively).

To which the other party responds by 'telling' the first party: "10 $ USD" and which is based on the ratio of "5 $ USD for 1 bag of peanuts". (Where '$'' and 'bag' are units of measure and 'USD' and 'peanutes' are the resources).

Going back to the browser window:

1. Click on the 'POST /hashblock/ask'
2. In the 'payload' text entry control, paste in the following json:
```json
{
  "plus": "church",
  "minus": "turing",
  "quantity": {
    "value": "5",
    "unit": {
      "key": "bags",
      "system": "imperial"
    },
    "resource": {
      "key": "peanuts",
      "system": "food"
    }
  }
}
```