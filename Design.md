# sawtooth-uom is...

A block chain transaction technology that enables units-of-measure management (e.g. the 'bag' in 'a bag of peanuts').

* An individual unit (e.g. bag) can be created, requested, updated and decommissioned (CRUD)
* Units have properties 
* Unit and property manipulations are proposed and voted on before an update to the UOM block-chain can occur
* Unit may be related to resources (e.g. 'peanuts')
* Resources are, themselves, other block chain entities. (project: sawtooth-resources)
* Transactions for a 'unit of resource(s)' are handled by qwerty? quelch? susquash? quantico?... whatever that project will be called

## Challenges
Oh yeah...

# sawtooth-settings as inspiration

The sawtooth Settings transaction processor supports the proposing and voting processing of changes to a block's settings. (i.e. the settings are name:value pairs for example: `sawtooth.config.authorization_type = 'ballot'`).

## Protobuffs

Protobuffs (protocol buffers) declares messages (verb) and their content layout (properties) to support serializing, de-serializing and inspection of payloads. There is a compiler which converts the file into language specific code as functions for working with the message payloads.

The supporting verbs are focused on actions handled by the Settings Transaction Processor (TP). For example, to handle the verb PROPOSE, protobuff declares:
```python
// Setting Proposal
//
// This message proposes a change in a setting value.
message SettingProposal {
    // The setting key.  E.g. sawtooth.config.authorization_type
    // is the first element in the payload of type string
    string setting = 1;

    // The setting value. E.g. 'ballot'
    string value = 2;

    // allow duplicate proposals with different hashes
    // randomly created by the client
    string nonce = 3;
} 
```
_**Axiom: We will need protobuff for sawtooth-uom.**_

 
