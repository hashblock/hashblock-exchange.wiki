Overviews, notes, etc. for sawtooth-uom development

# Housekeeping

How I reset my environment to get to version 1.0 of HL/ST. 

## Sawtooth platform

1. Remove all docker images using this command `docker rmi -f $(docker images -a -q)`
2. Bring down the latest sawtooth compose file `sawtooth-default.yaml`
3. Execute compose `docker-compose -f ~/sawtooth.misc/sawtooth-default.yaml up`

## Sawtooth repo development

1. Clone the latest repository
2. Go to the root directory of the repo `cd ~\sawtooth-core`
3. At a minimum do `bin\build_all -l python`
4. I am using java so I do a `bin\build_all -l java` as well

# Sawtooth development

Contrary to previous beliefs, one does not need to develop from within a sawtooth sdk image.

## uomkey (macos)

### Building the uomkey image

```console
$ cd ~/sawtooth/core/sdk/java
$ mvn install
$ cd ~/sawtooth-uom/examples/uom_intkey
$ mvn package
$ docker build . -t uomkey
```

### Incorporating uomkey as part of the sawtooth composition

```console

# Locate the local composition instructions

$ cd ~/sawtooth/core/docker/compose

# Using pico or favorite editor

$ pico sawtooth-local.yaml

# Add the following block somewhere in the file and save

  uomkey-tp:
    image: uomkey
    container_name: uomkey-local
    volumes:      
      - ~/sawtooth-uom/examples/uom_intkey:/uomkey
    depends_on:
      - validator
    command: tcp://validator:4004
```

### Start the local composition

```console

$ cd ~/sawtooth-core
$ docker-compose -f docker/compose/sawtooth-local.yaml up

# You will see this beautiful line in the log being produced

sawtooth-validator-local | [2018-01-22 08:45:38.652 INFO     processor_handlers] registered transaction processor: connection_id=307972120e668399cd386bd106076e5d19f1512b1a7b0232098cd65bc9ba980ef189090455599a1a901cf4980c61c15c33ceae5c4077878e5b89cea9d7fd6cab, family=uomkey, version=1.0, namespaces=['f526a9']
uomkey-local        | UOM TP Ready for execution. Entering event thread

```

### Drive transactions (hijacked intkey)

```console

# log into the client image

$ cd ~/sawtooth-core

$ docker-compose -f docker/compose/sawtooth-local.yaml exec client bash

root@a0d42cccf53a:/project/sawtooth-core# apt-get update
root@a0d42cccf53a:/project/sawtooth-core# apt-get install nano
root@a0d42cccf53a:/project/sawtooth-core# cd ./sdk/examples/intkey_python/sawtooth_intkey/client_cli/
root@a0d42cccf53a:/project/sawtooth-core/sdk/examples/intkey_python/sawtooth_intkey/client_cli# nano create_batch.py
# Find the family 'intkey' and change to 'uomkey', save the file
root@a0d42cccf53a:/project/sawtooth-core/sdk/examples/intkey_python/sawtooth_intkey/client_cli# cd ~/

# Generate and run a transaction batch
root@a0d42cccf53a:~# intkey create_batch --count 10 --key-count 5
root@a0d42cccf53a:~# intkey load -f batches.intkey -U http://rest-api:8008
```
At this point you will see something like the following which needs to be resolved
```console
uomkey-local        | UOM in apply!!!
uomkey-local        | UOM decodePayload called
sawtooth-rest-api-local | [2018-01-22 08:59:59.791 INFO     helpers] POST /batches HTTP/1.1: 202 status, 1638 size, in 0.030785 s
uomkey-local        | xWpprO
uomkey-local        | apply verb set
uomkey-local        | Jan 22, 2018 8:59:59 AM sawtooth.sdk.processor.TransactionProcessor process
uomkey-local        | WARNING: Invalid Transaction: sawtooth.sdk.processor.exceptions.InvalidTransactionException: Tried to get unauthorized address [f526a95b6ada2d24eef7d1cea9e478fda900535a359af172d6d892c8070abc6d336b39]

sawtooth-validator-local | [2018-01-22 08:59:59.889 DEBUG    publisher] Batch 3ecc8f6017fa3ac8579a63c00f5ba361e87b58a7f282061151f84d3442fc752c1a34266a8e734076a42a96f388ee7e428c431bcbd4a5489d3d45e86449eeff54 invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.890 DEBUG    publisher] Batch fffc3038a353945b6b95dbfc36caf4616ca8da802cbc21ef603a0e27b75e4e8e398e0411fbabcfac49474c3164af668890ed0fc33a0f7cb776ddb1ef8ad4dda3 invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.891 DEBUG    publisher] Batch 295b0d5432babda9e28bdc8d3a1038e793fa11cf77c0b47badb3dffa1121bb92003914e0d9bb5001056f569ece16b4da912300ee2c7c874eb70b0374d5390c07 invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.891 DEBUG    publisher] Batch de26a48ba2d6ede69a496ef0fd36dcbb213993fbf720bc395cd0e3954e3ebf8415685be2c13e9bc7f602cd8bf6368d0b1c86589b1cf00edf55c4405d6ad98e76 invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.892 DEBUG    publisher] Batch 4603b13f978c98b35b032e7965f51e4ffdc563a816fbf2d560af79a0bd61bac6363896e19eee86ef575b04e9428515b1e5cc296e82d9f581fbbe35d638392fce invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.892 DEBUG    publisher] Batch 08edf36080102d97eb4e30475e361878aa02a514fcfc1fb80daaf8bc63a65e1c3445a440b421c039f25a096199ab7a721801c04f6ac6a0b38c27164f265a2563 invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.893 DEBUG    publisher] Batch a6fb559a5f821b2dc99616ffbd5ea1d5214fe2900dbeecbd3f10fb931c18d8a724a1a3a5e2dc43d537634b11b78e0331f1f9cb0be6c3eba60ce4c2de10d52dbb invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.893 DEBUG    publisher] Batch 65d17271e146b58b39687249a50d985a920df009dab321db5c3dbac33cea648b7c66c6292ad60fd551db4db8e975b783c0ce50a29fe7c08fb411f64bfd013bbb invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.893 DEBUG    publisher] Batch 9a2d6f14601f6773107537d478df7cd75e85afcca2673bbdaccfdd341b5831a3146625801be35fcdc3a71f33f7c86d6e30657837d0679059bd451634d91ae1dd invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.894 DEBUG    publisher] Batch 0826e2f173e6f0d124f366cadd32e34ca65863ae08057ae906284a38a202e0830afdabd1f2be4a064d9ac105d29c0367391ae3f05eddcda379af345beaa129fb invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.894 DEBUG    publisher] Batch dd4bfcfa73262c5a7ecfc2174547bd921d45fe5c9e8cb6e63986c835188312b04110acae49b2008cec2f08bfc5f66a1db90c861260fc5dda08f8cf8a91d8dc6e invalid, not added to block.
sawtooth-validator-local | [2018-01-22 08:59:59.895 DEBUG    publisher] Abandoning block (1, S:, P:4f22b27b): no batches added
```