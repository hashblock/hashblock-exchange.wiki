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





