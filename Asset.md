# Asset Operations

If you do not have a running blockchain network then start the network with the following command.
```bash
docker-compose -f docker/compose/hashblock-local.yaml up
```
Currently the asset propsal authorization list and threshold count transaction is added to the genesis block when the validator is started and processed by the hashblock-setting-tp. In order to propose and vote on asset unit types you will need to shell into the sawtooth-validator-local container to use the generated key(s) that are authorized to propose and vote.

```bash
docker exec -it sawtooth-validator-local bash
```

## Listing existing Proposals

You can view all outstanding asset proposals:
```bash
cd /projects/hashblock-exchange

hbasset proposal list -u   # List of all unit-of-measure asset proposals
hbasset proposal list -r   # List of all resource asset proposals
hbasset proposal list -a   # List of all asset proposals
```

## Creating a proposal

To get help run the following command.
```bash
hbasset proposal create -h
```
The following demonstrates creating a proposal for a new unit-of-measure asset unit.
```
hbasset proposal create \
  -k /root/.sawtooth/keys/my_key.priv \
  asset='unit' system='imperial' key='unity' value='1'
```
Run the following command to list the unit-of-measure assets that can be voted on.
```bash
hbasset proposal list -u
```

## Voting on a proposal

Continuing with accepting the proposed unit-of-measure asset, you will use the other generated key to accept/reject the proposed asset unit.
```bash
hbasset proposal list -u  # List outstanding proposal IDs
hbasset proposal vote <proposal-id> accept -u -k /root/.sawtooth/keys/your_key.priv
```


