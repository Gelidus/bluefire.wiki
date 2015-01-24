**This page is under construction**

## Why protocol?

While using TCP/IP, we must realize, it's _not_ packet protocol, but stream protocol. That means, your packet can be torn into multiple TCP/IP packets. That's why Bluefire uses it's own protocol _above_ TCP/IP.

## Modifications

_There are currently no options to apply own protocol on top of Bluefire protocol or replace it._

**Bluefire protocol consists of multiple modifications to basic stream**:
- each packet is prefixed with 32 bit unsigned integer which represents size of packet behind him
- each packet should have operation code(opcode) in the packet header, which represents what's the meaning of packet
- each string is null terminated

## Packet construction example

Let's assume, you want to send packet like this one (you already have in header `{opcode: 'uint8'}`):

It's structure: 
`{ opcode: 1, user_id: 'uint32le', user_name: 'stringle', user_parent_ids: 'uint8 array 2 }`

You send it with information:
`{ user_id: 150, user_name: 'Gelidus', user_parent_ids: [148, 149] }`

When this will come from the serializing pipeline, the structure will be:

`uint32(length) - uint8(opcode) - chars(user_name) - null_terminal - 2xuint8(user_parent_ids)`