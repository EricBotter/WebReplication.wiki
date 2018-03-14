# Sia

Sia is a decentralized storage platform secured by blockchain technology. The Sia Storage Platform leverages underutilized hard drive capacity around the world to create a data storage marketplace that is more reliable and lower cost than traditional cloud storage providers.

Sia is private. Sia encrypts and distributes your files across a decentralized network. Users fully own their data, which is not accessible by replicas (because it's encrypted).

Sia uses a cryptocurrency to handle storage payments. Users pay replicas to host their content, and that currency can be traded on some exchanges.

Sia uses Reed-Solomon coding to split up files and to allow file reconstruction from partial data (reconstruction is done automatically by the client when replicas fall below 20 out of 30 hosts, and the minimum allowed number of replicas is 10 out of 30 hosts).

Sia rewards replicas with their cryptocurrencies, but replicas are required to pay a collateral fee if they fail to host the content (expected availability is 95%). Sia uses storage proofs to check that replicas are actually storing the content.

## Similarities or advantages to WebR

- Sia is distributed. This means that files are spread across multiple devices, which do not need to be trusted in order to exchange data (because it can be verified through decryption and storage proofs).
- Sia uses Reed-Solomon coding to split files and to recover them instead of fully replicating them, like in WebR.

## Contrasts to WebR

- Sia's goal is largely different from WebR. Sia is competing against cloud storage services like Google Drive or Microsoft OneDrive, while WebR aim to reproduce the Web as closely as possible.
- Sia is a file storage service, while WebR is a service similar to the Web. Sia by itself is just a way to store and access files, while WebR also offers a browser-friendly interface and a name resolution system.
- Sia does not automatically distribute content. In Sia, replication is left to the client, which splits its files in chunks: the chucks are then sent to 30 replicas (by default) chosen probabilistically (choice is based on a score computed from different data from each replica, including a process known as "proof-of-burn"). Once many replicas go offline, the client (which needs to be online) will trigger reconstruction of the file and will upload to more replicas until 30 is reached again. WebR needs automatic replication of data, which allows for a higher degree of availability.
- Sia content is encrypted. This means that to distribute that content (not the data) to the public, the creator needs to decrypt it first. This makes Sia unsuitable to be used with WebR, because the creator needs to be constantly online to decrypt content (while the Sia client should be connected to the network one night every month, on average).

# Resources

- [Website](https://sia.tech)
