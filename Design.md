## Challenges
Oh yeah...

# sawtooth-settings as inspiration

The sawtooth Settings transaction processor supports the proposing and voting processing of changes to a block's settings. (i.e. the settings are name:value pairs for example: `sawtooth.config.authorization_type = 'ballot'`).

## Protobuffs

Protobuffs (protocol buffers) declares messages (verb) and their content layout (properties) to support serializing, de-serializing and inspection of payloads. There is a compiler which converts the file into language specific code as functions for working with the message payloads.

The supporting verbs are focused on actions handled by the Settings Transaction Processor (TP). For example, to handle the verb PROPOSE, protobuff declares:
```python
// UOM Proposal
//
// This message proposes a change in a setting value.
message UOMProposal {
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
_**Axiom: We will provide protobuff for sawtooth-uom.**_

 
