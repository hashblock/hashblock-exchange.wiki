### Is sawtooth-core repository and operations parity required?
### Change repo from `sawtooth-eventchain` to `eventchain`
### Eliminate `sawtooth` terms and replace (if needed) with `hashblock`
* Files prefix/suffix
* Directories/Folders
* Class and function names
### Minimize dependency on sawtooth-core repository
### Rename hashblock-events family
* Rename 'initiate' to UTXQ and 'reciprocate' MTXQ
* Rename hashblock-events to hashblock-exchange

UTXQ - Ask, Offer, Commitment and Give

MTXQ - Tell, Accept, Obligation and Take

Arthur - CONSIDERATION?

### Change `eventsset` to `txq`
In addition (will be added to issues):

`txn [ask | tell | offer | accept | commitment | obligation | give | take] [list | <transaction>]`

