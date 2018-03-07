# Unmatched Transaction Quantities (UTXQ)

The UTXQ is used to validate and match quantities that characterize initiating and reciprocating resource and trading partners exchange products for cash. Similar to UTXO (unspent transaction output) the UTXQ distributed application validates that UTXQ's balance and that there is no double matching.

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
initiate 5.bags{peanuts}
initiate 10.bales{hay}
```
List initiating events.
```bash
eventsset event list
```
Post reciprocating events using hte transaction addresses listed in the previous step.
```bash
reciprocate <address> '$10{usd}' @ '$2{usd}' for 1.bag{peanuts}
reciprocate <address> '$10{usd}' @ '$2{usd}' for 1.bale{hay}
```
If the values, value units, and resource units do not balance the transaction will not be committed to the blockchain.

List reciprocating events.
```bash
hashblock events list
```
Example output showing balancing equation.
```bash
ca2fee071a5ec81c8d118aa5a20cd760a5366d2e1648f018fb7a9bf968622ff4f92c11
        (5.bags{peanuts} * $2{usd}) / 1.bag{peanuts} = $10{usd}
```
