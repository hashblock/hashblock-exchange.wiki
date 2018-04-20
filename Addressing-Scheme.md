
# Addresses

Data on the chain is referenced by hashed keys. The data itself is actually stored in a Radix Trie that uses chunks of the address to traverse, filter and resolve to data entities. The maximum length of an address is 35 bytes represented as a 70 character hex string.

With #B we've defined a segmentation convention to enable flexible but consistent address composition and decomposition. There are four primary address groups in #B:
1. Settings
2. Asset Proposal and Votes
3. Assets (unit of measure and resource)
4. Match (exchange of things)

A table guide will support each groups segmentation model. Where each segment is identified by a conceptual name along with the (bytes position) of the address it occupies.

## Settings
The settings determine consortium authorizations and voting thresholds for asset unit proposals. These are currently set in the genesis block during bootstrapping.

 (0-2) | (3-5) | (6-8) | (9-34)
----------|-------|--------|----------|
hashblock | setting | unit | filler (9-34) |
hashblock | setting | resource | filler (9-34) |

## Asset Proposals and Votes
Each asset unit has a dedicated proposal and voting storage address. These are currently set in the genesis block during bootstrapping.

 (0-2) | (3-5) | (6-8) | (9-11) | (12-34)
----------|-------|--------|----------|----------|
hashblock | asset | proposals | unit | filler |
hashblock | asset | proposals | resource | filler |

## Asset Units

Asset include Unit of Measure and Resource units. Addressing for assets includes X Y Z:

1. Unit and Resource entities
2. Proposal and Voting entities

Refer to the protobuf declaration files in the `proto` folder for more detail.

Namespace (0-2) | Family (3-5) | SU (6-8) | ID (9-14) | Unused (15-34) | Examples
----------|-------|--------|----------|-----------|-----------|
hashblock | unit | user defined | user defined | | hashblock.unit.meters.unity
hashblock | resource | user defined | user defined | | hashblock.unit.food.peanuts
