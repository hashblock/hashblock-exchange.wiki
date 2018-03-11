
The hashblock-match transaction model consists of two verb sets:
* UTXQ verb sets describe unmatched initiating transaction
* MTXQ verb sets describe matched reciprocating transactions

The intent is that for every UTXQ there is a reciprocating MTXQ.

These are used together to validate and match quantities that characterize initiating and reciprocating resource and trading partners exchange products for cash. Similar to UTXO/STXO (unspent transaction output and spent transaction output) the hashblock-exchange distributed application validates that UTXQ's transactions balance and that there is no double matching.

The following describe the two verb sets

UTXQ | MTXQ
-----|-----
ask  | tell
offer | accept
commitment | obligation
give | take

Start the hashblock network in one shell.
```bash
docker-compose -f docker/compose/hashblock-local.yaml up
```
Bash into the shell container in another shell.
```bash
docker exec -it hashblock-shell bash
```

Post initiating events. Value units are after the values and resource units are in parenthesis.
```bash
txq ask -x 5.bags{peanuts}
txq ask -x 10.bales{hay}
```
List initiating events.
```bash
# eventsset event list obsoleted should be deleted... it's worthless
txq list
```
Post reciprocating events using hte transaction addresses listed in the previous step.
```bash
txq tell -a <address> -x '$10{usd}' @ '$2{usd}' for 1.bag{peanuts}
txq tell -a <address> -x '$10{usd}' @ '$2{usd}' for 1.bale{hay}
```
If the values, value units, and resource units do not balance the transaction will not be committed to the blockchain.

_**The following is not usable and we should be deleting the rubble from the cli**_

List reciprocating events.
```bash
hashblock events list
```
Example output showing balancing equation.
```bash
ca2fee071a5ec81c8d118aa5a20cd760a5366d2e1648f018fb7a9bf968622ff4f92c11
        (5.bags{peanuts} * $2{usd}) / 1.bag{peanuts} = $10{usd}
```
