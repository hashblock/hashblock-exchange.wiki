# Overview
The #B distributed sawtooth transaction families provides: 
* Units family (hashblock-units) - Registry of Units of Measure (UOM) for on-chain validation
* UTXQ family (hashblock-utxq) - Balance verification and matching of on-chain exchanges of economic resources between two partner transactions and the prevention of double-matching in a transaction block. 

## Unit Reference model
At this stage of development, the sawtooth/family/settings transaction processor is based on managing voting and consensus agreement of changes to individual "settings" and forms a reasonable model for applying this framework for Units.

## Units behavior
The units family represents and manages units-of-measure in the distributed ledger and supports changes through a consensus model.

Units are defined as a triple: N/V/H where:
* N = Name of unit
* V = Value of unit
* H = Hash? (Unique, what is the hash of the transaction against the unit?)

## Units Family Registrations
The validator (or validator network) needs to be aware of the transaction family. When a transaction processor (TP) starts up, it contacts/binds itself to the validator and achieves registration.

## Unit Transactions
Supported transactions are noted above. A transaction is considered a _**"proposal to change on-chain UOM"**_ and for each proposal voting will occur to determine whether to accept the proposal (CRU) or not. 


### Unit Handlers
UOMHandler will be responsible for logic around UOM changes to units in the UOM family (sawtooth_UOM) relevant to the family version. For the most part, the single entry point of the handler, called by sawtooth, is the "apply" function. It is within this entry point we can test for the intent of the transaction (e.g. PROPOSE, VOTE, etc.).



