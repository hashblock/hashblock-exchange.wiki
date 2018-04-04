
# Addresses

Data on the chain is referenced by hashed keys. The data itself is actually stored in a Radix Trie that uses chunks of the address to traverse, filter and resolve to data entities. The maximum length of an address is 35 bytes represented as a 70 character string.

With #B we've defined a segmentation convention to enable flexible but consistent address composition and decomposition. There are four (4) primary address groups in #B:
1. Settings
2. Unit and Resoure
3. Match

A table header will provide a guide to a groups segmentation model. Each segment is identified by name along with which byte positions of the address it occupies.

## Settings

The settings determine consortium authorizations and voting thresholds for unit and resource proposals

Namespace 0-2 | Group 3-5 | Family 6-8 | Settings 9-11 | Unused 12-34
----------|-------|--------|----------|
hashblock | setting | unit | authorized_keys |
hashblock | setting | unit | approval_threshold |
hashblock | setting | resource | authorized_keys |
hashblock | setting | resource | approval_threshold |

## Unit and Resource

Namespace 0-2 | Group 3-5 | Family 6-8 | Settings 9-11 | Unused 12-34
----------|-------|--------|----------|


