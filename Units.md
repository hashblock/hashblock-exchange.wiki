# List units commited to the blockchain
If you do not have a running blockchain network then start the network with the following command.
```bash
docker-compose -f docker/compose/hashblock-dev-units.yaml up
```
Open a second bash shell and run the following command.
```bash
bin/hashblock units list
```
To get help run the following command.
```bash
bin/hashblock -h
```
Create keys before you propose a unit using [sawtooth keygen](https://sawtooth.hyperledger.org/docs/core/releases/1.0.1/cli/sawtooth.html#sawtooth-keygen).
```
sawtooth keygen alpha
```
Create a proposal using the following command.
```
bin/unitsset proposal create \
  --key ./keys/alpha.priv \
  --url http://rest-api:8008
  sawtooth.uom.vote.proposals='[{"code": "meter"}]'
```
Getting the following exception.
```
hashblock-dev-units-tp | [2018-02-08 04:00:14.798 WARNING  core] AuthorizationException: Tried to get unauthorized address: ['565f6fa87cb5eafdcca6a89983e5f233628b65ab274474a6aa82c12840f169a04216b7']
```



