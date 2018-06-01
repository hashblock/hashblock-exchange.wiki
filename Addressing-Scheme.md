
# Addresses

Data on the chain is referenced by hashed keys. The data itself is actually stored in a Radix Trie that uses chunks of the address to traverse, filter and resolve to data entities. The maximum length of an address is 35 bytes represented as a 70 character hex string.

With #B we've defined a segmentation convention to enable flexible but consistent address composition and decomposition. There are four primary address groups in #B:
1. Settings
2. Asset Proposals and Votes
3. Assets (unit of measure and resource)
4. Match (exchange of things)

A table guide will support each groups segmentation model. Where each segment is identified by a conceptual name along with the (bytes position) of the address it occupies.

## Settings
The settings determine consortium authorizations and voting thresholds for asset unit proposals. These are currently set in the genesis block during bootstrapping.

 (0-2) | (3-5) | (6-8) | (9-34)
----------|-------|--------|----------|
hashblock | setting | unit | filler |
hashblock | setting | resource | filler |

## Asset Proposals and Votes
Each asset unit has a dedicated proposal and voting storage address. These are currently set in the genesis block during bootstrapping.

 (0-2) | (3-5) | (6-8) | (9-11) | (12-34)
----------|-------|--------|----------|----------|
hashblock | asset | proposals | unit | filler |
hashblock | asset | proposals | resource | filler |

## Assets (Units of Measure and Resource)
When asset units are accepted via a voting consortium they are extracted from the proposal and published on the block. Terms in quotes are defined by the asset value provided by the proposer.

 (0-2) | (3-5) | (6-8) | (9-11) | (12-34)
----------|-------|--------|----------|----------|
hashblock | asset | unit | 'system' | 'key' |
hashblock | asset | resource | 'system' | 'key' |

## Match
Initiating (UTXQ) and reciprocating (MTXQ) exchanges are individually represented on the block.

### version 0.1.0

 (0-2) | (3-5) | (6-8) | (9-11) | (12-34) | Notes |
----------|-------|--------|----------|----------|-|
hashblock | match | utxq | _utxq verb_ | generated unique id | Data has unmatched/matched indicator
hashblock | match | mtxq | _mtxq verb_ | generated unique id |

### version 0.2.0

 (0-2) | (3-5) | (6-8) | (9-11) | (12) | (13-34) | Notes
----------|-------|--------|----------|-|----------|-|
hashblock | match | utxq | _utxq verb_ | 0 | generated unique id | 0 indicates unmatched initiate
hashblock | match | utxq | _utxq verb_ | 1 | generated unique id | 1 indicates matched initiiate
hashblock | match | mtxq | _mtxq verb_ | 0 |generated unique id |

Where:
* _utxq verb_ is one of `ask`, `offer`, `commitment` or `give`
* _mtxq verb_ is one of `tell`, `accept`, `obligation` or `take`

