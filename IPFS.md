# IPFS

The InterPlanetary File System (IPFS for short) is a peer-to-peer distributed file system that seeks to connect all computing devices with the same system of files.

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
