# BitTorrent

BitTorrent is a communication protocol for peer-to-peer file sharing which is used to distribute data and electronic files over the Internet.

BitTorrent defines a collection of files as a *torrent*. Each torrent is described in a torrent file, which contains a list of the files contained in that torrent and its corresponding cryptographic hash (using the SHA-1 algorithm). Torrent files are usually distributed out of band.

BitTorrent clients who are aware of the torrent download and then share the files associated with it. Files can be verified with the hash contained in the torrent file. Usually clients download the whole torrent (unless explicitly told not to, in clients that support this functionality).

Peer discovery is handed to dedicated servers called *trackers*. Each tracker keeps track of which clients (in the form of IP addresses) currently are participating in a torrent. The tracker is not directly involved in the data transfer and does not have a copy of the files. Usually, a list of trackers is contained in the torrent file.

There are also alternative ways to discover peers: DHT and Peer Exchange. Both require discovery of at least one other peer to be performed. Also, links called *magnet* links allow discovery of a torrent with just a hash, called BitTorrent Info Hash (BTIH).

## Similarities or advantages to WebR

- BitTorrent is distributed. This means that files are spread across multiple devices, which do not need to be trusted in order to exchange data (because it can be verified through the hash contained in the torrent files).

## Contrasts to WebR

- BitTorrent is just a file exchange protocol, while WebR also offers a browser-friendly interface and a name resolution system.
- BitTorrent does not automatically distribute content. Clients only download and share content they are explicitly told to. WebR needs automatic replication of data, which allows for a higher degree of availability.
- BitTorrent has no availability guarantees. If no client is serving a certain torrent, that torrent is unavailable. WebR requires that at least one client is serving a copy of each website at any time.

# Resources

- [Website](http://www.bittorrent.com/)
- [Wikipedia page](https://en.wikipedia.org/wiki/BitTorrent)
