# Overview
The #B distributed sawtooth transaction processor families provides:
* Setting (hashblock-setting) - Registry for #B operational control (e.g. authorizations, voting thresholds)
* Asset (hashblock-asset) - Propose, Vote and Publish for Units of Measure and Resource Assets on-chain data.
* Match (hashblock-match) - Balance verification and matching of on-chain exchanges of economic resources between two partner transactions and the prevention of double-matching in a transaction block.

## Validation Consensus and Voting Consortiums

The #B system operates in both a validation consensus network, which is responsible for ensuring distributed fault tolerent ledger synchronization, and a voting consortium whereas additions of Unit and Resource are voted on by members of a consortium before being approved/set on the block-chain.

## Transaction Processor Registration
The validator (or validator network) needs to be aware of the transaction family. When any of the  transaction processors (TP) start up, it registers itself to the validator. In order to support a fault tolerant and distributed implementation the TP is registered on each applicable peer validator in the network.

## Genesis Block
In the #B system, the genesis block contains the batch necessary to support execution of transactions. The genesis block is bootstrapped in one, and only one, node of a validation peer network and contains transactions to:

* Establish `hashblock-setting` data on the block
* Create `hashblock-asset` proposal containers on the block

## Data Addressing

Setting, Match and Asset data is read from/written to the block (sawtooth merkle tree to be precise) using a standard addressing scheme described [Here](https://github.com/hashblock/hashblock-exchange/wiki/Addressing-Scheme)

Understanding the operational model starts with a description of the `hashblock-setting` family capabilities.

## Setting
The `hashblock-setting` family TP is provided to support containment of settings, currently focused on Assets, that include:
* Voting authorization keys
* Accept/Reject voting thresholds

## Asset
The `hashblock-asset` family TP is oriented around voting operational data units on the block. At this time there are two asset unit types that are supported: Unit of Measure and Resource. These asset units exist to support exchange of value transactions, such as replying to an RFQ.

### Asset Operations
The asset processor manages the proposing and voting for assets to be added to the distributed ledger. When the voting consortium reaches the number of acceptance votes threshold, the asset is added to the block.

Supported asset transactions include:
* Proposals - For either the creation or modification of a new asset
* Voting - Accepting, Rejecting or Rescinding a previously made vote.

### Unit of Measure (Unit for short)
Measurement is a process that uses prime numbers to describe some physical quantity based on what we can observe. This is done to be able to compare them to each other. We can measure how big things are, how warm they are, how heavy they are, and lots of other features as well. *Units of Measurement* provide standards for comparisons, so that the numbers from measurements refer to the same thing.

#### Unit Data
The unit data block itself is defined as S/K/V where:
* S = System of measure
* K = Key name of unit
* V = Value of unit (unique prime number in the unit domain)

Refer to the `asset.proto` file in the `/hashblock/protos` folder for details.

#### On Chain Unit
The *address* for an approved unit is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 | Fixed
2 | 'asset' | 3-5 | Fixed
3 | 'unit' | 6-8 | Fixed
4 | 'system' | 9-11 | E.g. 'imperial', etc. Can be user defined (but really shouldn't)
5 | 'key name' | 12-34 | User defined

Conceptual example: 'hashblock.asset.unit.imperial.bags'

### Resource
A source of supply, support, or aid, especially one that can be readily drawn upon when needed.

#### Resource Data

Resource are defined as: S/K/V where:
* S = System of measure
* K = Key name of resource
* V = Value of resource (unique prime number in the resource domain)

Refer to the `asset.proto` file in the `/hashblock/protos` folder for details.

#### On chain Resource
The *address* for an accepted resource is created from hashing multiple segments and joining to form a merkle tree valid node:

Segment | Value | Bytes | Notes
--------|-------| ----- | -----
1 | 'hashblock' | 0-2 | Fixed
2 | 'asset' | 3-5 | Fixed
3 | 'resource' | 6-8 | Fixed
4 | 'system' | 9-11 | E.g. 'food', etc. Can be user defined
5 | 'key name' | 12-34 | User defined

For example: 'hashblock.asset.resource.food.peanuts'

## Match

