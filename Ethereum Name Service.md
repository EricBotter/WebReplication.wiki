# Ethereum Name Service

Ethereum Name Service (ENS) offers a secure and decentralised way to address resources both on and off the blockchain using simple, human-readable names. 

ENS eliminates the need to copy - and worse, type - long hexadecimal addresses. With ENS, you'll be able to send money to your friend at `aardvark.eth` instead of `0x4cbe58c50480...`, interact with your favorite contract at `mycontract.eth`, or visit a Swarm-hosted site at `swarmsite.eth`.

ENS is built on smart contracts on the Ethereum blockchain, meaning it doesn't suffer from the insecurity of the DNS system. You can be confident names you enter work the way their owner intended.

ENS operates in a distributed fashion for both its infrastructure and governance. Anyone can register a .eth domain name for themselves by participating in an auction process, mediated by the blockchain.

# Similarities and advantages to WebR

- ENS allows anyone to register a name and to associate it with a resolver. A resolver can be implemented as a contract and carries out the actual resolution from names to addresses. It may be possible to implement a WebR ENS resolver. **This needs to be investigated**.
- ENS handles registration of names through auctions. This allows for competition to obtain names, and is much better than an FCFS system, as initially planned in WebR.

# Resources

- [Website](https://ens.domains/)
- [Documentation](https://docs.ens.domains/en/latest/)
