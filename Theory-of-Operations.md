# Overview
The #B distributed sawtooth transaction families provides:
* Unit family (hashblock-unit) - Registry of Units of Measure (UOM) for on-chain reference data.
* Resource family (hashblock-resource) - Registry of Resources for on-chain reference data.
* Match family (hashblock-match) - Balance verification and matching of on-chain exchanges of economic resources between two partner transactions and the prevention of double-matching in a transaction block.

## Validation Consensus and Voting Consortiums

The #B system operates in both a validation consensus network, which is responsible for ensuring distributed fault tolerent ledger synchronization, and a voting consortium whereas additions of Unit and Resource are voted on by members of a consortium before being approved/set on the block-chain.

## Data Addressing

Asset, Setting and Match data constructs are read/written to on the chain using a standard addressing scheme described [Here](https://github.com/hashblock/hashblock-exchange/wiki/Addressing-Scheme)

Understanding the operational model starts with a description of the `hashblock-asset` family capabilities.

## Asset
The `hashblock-asset` family TP is oriented around voting operational data units on the block. At this time there are two asset unit types that are supported: Unit of Measure and Resource. These asset units exist to support exchange of value transactions, such as replying to an RFQ.

### Asset Transaction Processor Registration
The validator (or validator network) needs to be aware of the transaction family. When the  transaction processor (TP) starts up, it registers itself to the validator. In order to support a fault tolerant and distributed implementation the TP is registered on each applicable peer validator in the network.

### Unit of Measure (Unit for short)
Measurement is a process that uses numbers to describe some physical quantity based on what we can observe. This is done to be able to compare them to each other. We can measure how big things are, how warm they are, how heavy they are, and lots of other features as well. *Units of Measurement* provide standards for comparisons, so that the numbers from measurements refer to the same thing.

#### Unit Operation
The asset processor manages the proposing and voting for a unit of measurement to be added to the distributed ledger. When the voting consortium reaches the number of acceptance votes threshold, the unit is added to the block chain.

The unit data block itself is defined as S/K/V where:
* S = System of measure
* K = Key name of unit
* V = Value of unit

#### On Chain Unit
The *address* for an accepted unit is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 |
2 | 'asset' | 3-5 |
3 | 'unit' | 6-8 |
4 | 'system' | 9-11 | E.g. 'imperial', 'metric', etc. Can be user defined
5 | 'key name' | 12-34 | User defined

Conceptual example: 'hashblock.asset.unit.imperial.meter'

#### Unit Transactions
Supported unit transactions include:
* Proposals
* Voting

### Unit Genesis Block
The unit authorizations and voting threshold are established in the genesis block for the hashblock system. This is only applied at first time initialization of the system.

### Unit Transaction Processor
Processing of all transactions are encapsulated in the unit TP handler.

## Resource
A source of supply, support, or aid, especially one that can be readily drawn upon when needed.

### Resource Operation
The resource processor manages the proposing and voting for a resource to be added to the distributed ledger. When the voting consortium reaches the number of acceptance votes threshold, the resource is added to the block chain.

Resource are defined as: N/H/SN where:
* N = Name of Resource
* H = Hash (Prime number?)
* SN = Optional Serial Number (optional)

### On chain Resource
The *address* for an accepted resource is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 |
2 | 'resource' | 3-5 |
3 | 'SU' | 6-8 | E.g. 'imperial', 'metric', etc. Can be user defined
4 | 'resource name' | 9-34 | User defined

For example: 'hashblock.resource.imperial.peanuts'

### Resource Family Registration
Same behavior as [Unit](#unit-transaction-family-registration)

### Resource Transactions
Same transactions, with resource context, as [Unit](#unit-transactions)

### Resource Genesis Block
Authorizations and voting threshold are established in the genesis block similar to [Unit](#unit-genesis-block).

### Resource Transaction Processor
Processing of all transactions are encapsulated in the resource TP handler.

## Match
