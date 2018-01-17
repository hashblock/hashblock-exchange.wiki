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

It would appear that in order to conduct business, the validator (or validator network) needs to be aware of the transaction family. See [Configuring Transaction Family](https://github.com/arthurgreef/sawtooth-core/blob/master/docs/source/app_developers_guide/docker.rst#configuring-the-list-of-transaction-families)

If that is the case we would need to register a UOM family? Seems pretty straight forward but I am having trouble with the command as per the documentation in that it does not recognize `sawtooth setting --list ...`

## Transactions
Supported transactions are noted above. A transaction is considered a _**"proposal to change on-chain UOM"**_ and for each proposal voting will occur to determine whether to accept the proposal (CRU) or not. 

**Key Knowledge - Transaction Processing**
Transaction instructions are received by a TransactionProcessor Handler. When constructing a TransactionProcessor an entry point (url) is required. This can be either hardcoded in the image Dockerfile settings or provided at the `docker run...` command line, or both.

## Reference model
As part of this development, the sawtooth/family/settings transaction processor is based on managing changes to "settings" and forms a reasonable model for applying this framework to Units of Measure.

The core of this is a TransactionProcessor (vanilla) and a SettingTransactionHandler which, in our context, would be more like UOMTransactionHandler. This is where the action is...

### Handlers
UOMHandler will be responsible for logic around UOM changes to units in the UOM family (sawtooth_UOM) relevant to the family version. For the most part, the single entry point of the handler, called by sawtooth, is the "apply" function. It is within this entry point we can test for the intent of the transaction (e.g. PROPOSE, VOTE, etc.).

To be continued...



