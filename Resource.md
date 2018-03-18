# Propose and vote on resources that characterize events in the event chain
If you do not have a running blockchain network then start the network with the following command.
```bash
docker-compose -f docker/compose/hashblock-local.yaml up
```
Currently the resource propsal authorization transaction is added to the genesis block when the validator is started. The approval threshold is set to 2. Shell into the validator container to use the generated key that is authorized to propose.
```bash
docker exec -it <name of validator container> bash
```
Run the following commands to list the resource transactions.
```bash
cd /projects/hashblock-exchange
bin/hashblock resource list
```
To get help run the following command.
```bash
bin/hashblock -h
```
Create a resource proposal using the following command.
```
bin/resset proposal create \
  -k /root/.sawtooth/keys/my_key2.priv \
  hashblock.resource.vote.proposals.peanuts='[{"code": "description"}, {"value": "peanuts"}]'
```
Run the following commands to list the resource transactions.
```bash
bin/hashblock resource list
```

Run the following command to list the resources that can be voted on.
```bash
bin/resset proposal list
```
Get the proposal ID from the list. Then run the following command to vote.
```bash
bin/resset proposal vote <proposal-id>  accept -k /root/.sawtooth/keys/your_key2.priv
```
Then run the following command to see the accepted unit.
```bash
bin/hashblock resource list
```


