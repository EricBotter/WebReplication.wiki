# Filecoin

**Note**: This information is mostly based on third-party summaries, and not from the official website/white paper.

Filecoin is a decentralized storage network that turns cloud storage into an algorithmic market. The market runs on a blockchain with a native protocol token (also called Filecoin), which miners earn by providing storage to clients. Conversely, clients spend FileCoin hiring miners to store or distribute data.

Filecoin uses novel proof of storages (Proof-of-Replication and Proof-of-Spacetime) to ensure that replicas store content.

Filecoin is private. Filecoin encrypts and distributes your files across a decentralized network. Clients fully own their data, which is not accessible by replicas (because it's encrypted).

Filecoin clients reward replicas with cryptocurrency, but replicas are required to pay a collateral fee if they fail to host the content.

## Similarities or advantages to WebR

- Filecoin is distributed. This means that files are spread across multiple devices, which do not need to be trusted in order to exchange data (because it can be verified through decryption and storage proofs).
- Filecoin automatically replicates data when the number of replicas is low.

## Contrasts to WebR

- Filecoin's goal is largely different from WebR. Filecoin is competing against cloud storage services like Google Drive or Microsoft OneDrive, while WebR aim to reproduce the Web as closely as possible.
- Filecoin is a file storage service, while WebR is a service similar to the Web. Filecoin by itself is just a way to store and access files, while WebR also offers a browser-friendly interface and a name resolution system.
- Filecoin content is encrypted. This means that to distribute that content (not the data) to the public, the creator needs to decrypt it first. This makes Filecoin unsuitable to be used with WebR, because the creator needs to be constantly online to decrypt content.

# Resources

- [Website](https://filecoin.io/)
- [Filecoin white paper](https://filecoin.io/filecoin.pdf)
