# Blockstack

The design goals of Blockstack are the following:

- **Decentralized naming and discovery**: `End-users should be able to (a) register and use human-readable names and (b) discover network resources mapped to human-readable names without trusting any remote parties.`
- **Decentralized storage**: users should be able to store their data in a distributed fashion without revealing it to any remote parties.
- **Comparable Performance**: The end-to-end performance oof the system should be comparable to the traditional, centralized internet.

These goals lead the Blockstack team to the following design choices:
1. Survive failures of underlying blockchains by abstracting existing blockchain systems into *virtualchains*, so that the underlying blockchain can be replaced in case of failures.
Any blockchain that provides total order of operations is suitable for use with Blockstack (all blockchains do).
2. Keep complexity and logic outside of blockchains, which allows for better scalability and security.
Virtualchains can build arbitrary state machines on top of any current blockchain without requiring any modification to them.
3. A scalable index for global data. In the *Atlas* peer network, all the nodes maintain a 100% state replica of the index, which has no overhead for maintaining routing structure and is easier to implement.

## Architecture

The Blockstack architecture is divided into three components:

1. A blockchain, implemented using *virtualchains*, that serves as central trust provider and binds information such as domain names to public keys;
2. A peer network, called *Atlas*, used for information discovery;
3. A decentralized storage system, called *Gaia*, that provides a high-performance storage backend.

### The virtualchain

### Atlas

### Gaia


- [Website](https://blockstack.org/)
- [Whitepaper](https://blockstack.org/whitepaper.pdf)

