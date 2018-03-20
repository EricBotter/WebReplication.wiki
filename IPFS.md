# IPFS

The InterPlanetary File System (IPFS for short) is a peer-to-peer distributed file system that seeks to connect all computing devices with the same system of files.

## IPFS design and architecture

The IPFS Protocol is divided into 7 sub-protocols, each one responsible for different functionality:

1. **Identities**: allows to identify and manage nodes within the network;
2. **Network**: this handles communication between nodes, using many network protocols underneath;
3. **Routing**: keeps information to locate peers and objects in the system;
4. **Exchange**: this is used to distribute content throughout the network;
5. **Objects**: represents aribtrary data structures, let it be files or other objects;
6. **Files**: the file system hierarchy;
7. **Naming**: a mutable name system.

### Identities

Each node in IPFS has a public and private key. Nodes are identified by a NodeId, which is a cryptographic hash of the owner's public key.

IPFS does not limit itself to a particular cryptographic set of functions, instead, to represent hashes, it uses a format called *multihash*, which allows for many protocols.
A multihash has a header, which specifies the hash function used and the length of the digest, followed by the digest itself.

### Network

IPFS networking is very flexible, allowing for many combinations of underlying protocols to be used.
For transport, IPFS is best suited for `WebRTC DataChannels` or `uTP`.
If IPFS is used on a non-reliable transport protocol, IPFS can provide reliability by adding uTP or SCTP on top of the used protocol.
IPFS also implements optional integrity (checksum checks) and authenticity (HMAC) features. 

Similarly to hash functions, IPFS uses the *multiaddr* format to represent addresses and their associated protocol.

### Routing



### Exchange



### Objects



### Files



### Naming



## Classification

- **System scope**: IPFS is a **file system**. It is also publicly distributed, meaning that the contents of the file system are shared between multiple components and are readable by anyone.

- **Trust level**:

- **Replication technique**: IPFS has **opportunistic replication**. Content is not replicated automatically: instead, IPFS nodes only obtain and share content that they are interested in.
Nodes are allowed to cache content indefinetely.

- **Underlying technology**: IPFS uses generalized **Merkle DAG** as its main data structure. This allows content to be verified by a cryptographic hash, which is also used to identify (or address) the content.

- **Usability**: IPFS has many clients, which can act as simple agents (allow interaction only through their interface), mount IPFS as a directory in a standard filesystem through FUSE, or allow access through unrelated protocols, such as HTTP (they are called gateways in this case).

## Summary

IPFS is content-addressed, which means that content is identified through a cryptographic hash of itself; this allows content to be identified and verified by the same string (the hash of the content).

IPFS is permanent and versioned. IPFS is based on a generalized Merkle DAG, which allows version tracking, similar to Git (which is based on the same data structure). This versioning also allows permanent storage of content.

The goal of IPFS is to replace HTTP.

## Similarities to WebR

- IPFS is distributed. This means that files are spread across multiple devices, which do not need to be trusted in order to exchange data (because it can be verified through its address). 

## Contrasts to WebR

- IPFS is a file system, while WebR is a service. IPFS by itself is just a way to store and access content, while WebR also offers a browser-friendly interface and a name resolution system. To add name resolution capabilities, we need to rely on [[IPNS]].
- IPFS does not automatically distribute content. Nodes autonomously replicate the content they are interested in ([source](https://github.com/ipfs/faq/issues/47#issuecomment-178177444)), so replication is not built-in. WebR needs automatic replication of data, which allows for a higher degree of availability.
- IPFS is permanent. Content on IPFS is stored permanently, in other words, deletion is not supported. In the current Web and in WebR, deletion is a perfectly acceptable operation. (See also the right to be forgotten on [wikipedia](https://en.wikipedia.org/wiki/Right_to_be_forgotten))

# Resources

- [Website](https://ipfs.io)
- [White paper (Download)](https://github.com/ipfs/papers/raw/master/ipfs-cap2pfs/ipfs-p2p-file-system.pdf)
