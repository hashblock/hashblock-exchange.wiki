# Propose and vote on units of measure referenced by quantities that characterize events in the event chain
If you do not have a running blockchain network then start the network with the following command.
```bash
docker-compose -f docker/compose/hashblock-local.yaml up
```
Currently the units propsal authorization transaction is added to the genesis block when the validator is started. The approval threshold is set to 1. Shell into the validator container to use the generated key that is authorized to propose.
```bash
docker exec -it <name of validator container> bash
```
Run the following commands to list the units transactions.
```bash
cd /projects/sawtooth-eventchain
bin/hashblock units list
```
To get help run the following command.
```bash
bin/hashblock -h
```
Create a proposal using the following command.
```
bin/unitsset proposal create \
  -k /root/.sawtooth/keys/your_key.priv \
  hashblock.units.vote.proposals.unity='[{"code": "unity"}, {"value": "1"}]'
```
Run the following commands to list the units transactions.
```bash
bin/hashblock units list
```

Run the following command to list the units that can be voted on.
```bash
bin/unitsset proposal list
```
Get the proposal ID from the list. Then run the following command to vote.
```bash
bin/unitsset proposal vote <proposal-id>  accept -k /root/.sawtooth/keys/your_key.priv
```
Then run the following command to see the accepted unit.
```bash
bin/hashblock units list
```


