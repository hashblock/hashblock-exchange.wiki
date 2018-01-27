# Overview
The application ? is based on the ability to CRU Units of Measure (UOM):
1. Creating a new unit(s) (example Bag of Peanuts)
2. Requesting information about existing unit(s)
3. Updating an existing unit (state changes such as active/deactive? etc.)

Units are what are tracked in the ledger.

Units are defined as a triple: N/V/H where:
* N = Name of unit
* V = Value of unit
* H = Hash? (Unique, what is the hash of the transaction against the unit?)

## Family Registration

The validator (or validator network) needs to be aware of the transaction family. When a transaction processor (TP) starts up, it contacts/binds itself to the validator and achieves registration.

## Transactions
Supported transactions are noted above. A transaction is considered a _**"proposal to change on-chain UOM"**_ and for each proposal voting will occur to determine whether to accept the proposal (CRU) or not. 

**Key Knowledge - Transaction Processing**
Transaction instructions are received by a TransactionProcessor Handler. When constructing a TransactionProcessor an entry point (url) is required. 

## Reference model
As part of this development, the sawtooth/family/settings transaction processor is based on managing changes to "settings" and forms a reasonable model for applying this framework to Units of Measure.

The core of this is a TransactionProcessor (vanilla) and a SettingTransactionHandler which, in our context, would be more like UOMTransactionHandler. This is where the action is...

### Handlers
UOMHandler will be responsible for logic around UOM changes to units in the UOM family (sawtooth_UOM) relevant to the family version. For the most part, the single entry point of the handler, called by sawtooth, is the "apply" function. It is within this entry point we can test for the intent of the transaction (e.g. PROPOSE, VOTE, etc.).

## Building sawtooth-uom

Assumes that you have cloned the repo to your user directory

### Prerequisites
* python3
* pip3
    * install grpc (`pip3 install grpcio`)
    * install grpc-tools (`pip3 install grpcio-tools`)

### Build
```console
$ cd ~/sawtooth-uom
$ bin/build_uom
```

### Docker

### Compose



