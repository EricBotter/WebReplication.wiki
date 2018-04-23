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

The routing system in IPFS is used to find other peers' network addresses and peers who can serve the needed objects.
Routing in IPFS is based on a custom DHT that combines features from both the Coral DHT and the S/Kademlia DHT, but can again be adapted to different use cases (for example, it can use static hash tables in local networks).

### Exchange

IPFS uses a custom built protocol to exchange data: BitSwap.
BitSwap is inspired by BitTorrent, but instead of splitting block exchange between different torrents, IPFS has a global "marketplace" where each block could be exchanged.

Each node in IPFS has a `have_list`, a list of blocks already owned by the node, and a `want_list`, a list of blocks that the node wants to acquire.
It may happen (and is often the case) that a peer needs a block (i.e. that block is in its `want_list`) and that none of its neighbors has it.
In this case, a node is allowed to search a block for some other peer and to send it, expecting that peer to return the favor.
But, it may happen that a node just ask for blocks without ever sharing any data (this is called a *leecher* node).
To avoid this, peers track a "balance" with other nodes that have debts and send a block to those peers probabilistically, according to some function, called the *strategy*.

There is no predefined strategy in IPFS, instead different clients might implement different strategies.
Since the strategy is fundamental for the performance and efficiency of the block exchanges, it must be chosen carefully.
Ideally, a strategy should aim to:
1. maximize the performance of trades for the node and the whole network;
2. prevent leechers from exploiting the network;
3. be both effective and resistant to other, possibly unknown strategies;
4. be forgiving to trusted peers.

Instead of having a public global ledger that keeps track of debts (or credits) of every single node in the network (implemented with a blockchain for example), each node keeps its own ledger.

When peers connect to each other, they first exchange their ledgers.
If they don't match, the ledgers may be reset (but it can be considered as an attempt to cancel debts, so it's up to the nodes whether to reset the ledger or not).

Once the legders have been verified (or rebuilt), the connection is open.
Peers then advertise their `want_list` (this happens also every random amount of time or when the `want_list` changes).
Peers store the `want_list`s of other peers and check if they have any block that is contained in the list.
If so, they can choose to send it, according to their strategy.
After the transfer is complete, the block is verified againts its multihash.
If the hash matches, a confirmation is sent and the peers update their ledgers; otherwise, the other peer is either malfunctioning or performing an attack: this could lead to refusal of futher block trades.
The node that successfully received the block moves it from the `want_list` to the `have_list`.

After exchanging blocks, peer can close the connection. A connection should be closed on two conditions:
- There has been no communication over a period of time, and the peers may reconnect immediately;
- The node is leaving the network (client being shut down) and the peers should not reconnect.

Some strategies can allow peers to ignore each other for a period of time (10 seconds is a proposed default).
This can happen either when ledgers don't match, or when a peer decides to not send a block to another peer (possibly because of too much pre-existing debt).
Other custom strategies might ignore peers for other reasons.

Although each connection start with the ledger synchronization, if a peer receives a block it might want to keep it if it's needed and valid.
The peer that received the block will always try to reset the connection by sending the 'closing connection by timeout' message.

### Objects



### Files



### Naming



## Classification

- **System scope**: IPFS is a **file system**. It is also publicly distributed, meaning that the contents of the file system are shared between multiple components and are readable by anyone.

- **Underlying technology**: IPFS uses generalized **Merkle DAG** as its main data structure.
This allows content to be verified by a cryptographic hash, which is also used to identify (or address) the content.
Routing in IPFS is based on a *Distributed Hash Table* by default.

- **Trust level**: The amount of trust required in nodes for IPFS to function is difficult to determine.
You could have two perspectives on this: from the point of view of a node, IPFS always functions, even without other trusted nodes.
You could also look at what function you are trying to accomplish. If you want to obtain a block that you don't own, you need to find that block, and that requires some trusted nodes in the network to effectively perform node discovery.
As for block transfer, all that is needed to successfully obtain a valid (verifiable) block is one node.
Once that node is found, the block can be obtained and verified against its public key (which is known, given that it's part of the address of the block).

- **Replication technique**: IPFS has **opportunistic replication**. Content is not replicated automatically: instead, IPFS nodes only obtain and share content that they are interested in.
Nodes are allowed to cache content indefinetely.

<!--- **Usability**: IPFS has many clients, which can act as simple agents (allow interaction only through their interface), mount IPFS as a directory in a standard filesystem through FUSE, or allow access through unrelated protocols, such as HTTP (they are called gateways in this case).-->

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
