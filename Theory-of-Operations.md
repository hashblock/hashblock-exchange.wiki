# Overview
The #B distributed sawtooth transaction families provides:
* Unit family (hashblock-unit) - Registry of Units of Measure (UOM) for on-chain reference data.
* Resource family (hashblock-resource) - Registry of Resources for on-chain reference data.
* Match family (hashblock-match) - Balance verification and matching of on-chain exchanges of economic resources between two partner transactions and the prevention of double-matching in a transaction block.

Unit, resource and match constructs are addressed on the chain using a standard addressing scheme which can be see in [Addressing Scheme](https://github.com/hashblock/hashblock-exchange/wiki/Addressing-Scheme)

Understanding the operational model starts with a description of the `hashblock-unit` family capabilities.

## Unit
Measurement is a process that uses numbers to describe some physical quantity based on what we can observe. This is done to be able to compare them to each other. We can measure how big things are, how warm they are, how heavy they are, and lots of other features as well. *Units of Measurement* provide standards for comparisons, so that the numbers from measurements refer to the same thing.

### Units behavior
The units family represents and manages units of measurement in the distributed ledger and supports changes through a consensus model.

Units are defined as a triple: SU/N/V where:
* SU = System of measure
* N = Name of unit
* V = Value of unit

### On chain Units
Currently, a unit is accepted on the chain after an initial proposal is voted on. When consensus is reached the unit itself is established. The *address* for an accepted unit is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 |
2 | 'unit' | 3-5 |
3 | 'SU' | 6-8 | E.g. 'imperial', 'metric', etc. Can be user defined
4 | 'unit of measure' | 9-34 | User defined

For example: 'hashblock.unit.imperial.foot'

### Unit Transaction Family Registration
The validator (or validator network) needs to be aware of the transaction family. When the  transaction processor (TP) starts up, it registers itself to the validator. In order to support a fault tolerant and distributed implementation the TP is registered on each applicable validator in the network.

### Unit Transactions
Supported unit transactions include:
* Setting authorizations list
* Setting voting thresholds
* Proposals
* Voting

### Unit Genesis Block
The unit authorizations and voting threshold are established in the genesis block for the hashblock system. This is only applied at first time initialization of the system.

### Unit Transaction Processor
Processing of all transactions are encapsulated in the unit TP handler.

## Resource
A source of supply, support, or aid, especially one that can be readily drawn upon when needed.

### Resource behavior
The resource family represents and manages resources in the distributed ledger and supports changes through a consensus model.

Resource are defined as: N/H/SN where:
* N = Name of Resource
* H = Hash (Prime number?)
* SN = Optional Serial Number (optional)

### On chain Resources
Currently, a resource is accepted on the chain after an initial proposal is voted on. When consensus is reached the resource itself is established. The *address* for an accepted resource is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 |
2 | 'resource' | 3-5 |
3 | 'SU' | 6-8 | E.g. 'imperial', 'metric', etc. Can be user defined
4 | 'resource' | 9-34 | User defined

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
