# ZeroNet

ZeroNet is a decentralized web platform using Bitcoin-like cryptography and BitTorrent network.

ZeroNet offers no hosting costs, is impossible to shut down and has no single point of failure.

ZeroNet is based on public-key cryptography.
When you create a new site, a private and a public key are created.
These are used to verify that content was not tampered with.
The public key is conformant to Bitcoin cryptography, and can be used as a Bitcoin address.

ZeroNet uses [[BitTorrent]] to distribute content.
Each website is described by a particular file named `content.json`.
This file contains the hashes of every other file contained in the website, so that it can be verified when downloaded.

Since it uses BitTorrent, once a user downloads a website it also starts to serve it to other users.

It supports content updates: when an update is ready, the site owner pushes the new `content.json` to some people hosting the website.
Once they checked that it's valid and newer, they start downloading the new files and to push them to other visitors.
The browser is also immediately notified of the change through WebSocket API.

ZeroNet sites support multi-user edits.
Users who want to edit the site request edit permissions from the website owner, which grants them edit signing permission on one or more files.
These files are then published to the network.

ZeroNet is content addressed, meaning that sites have the public key of the website as URL, but supports [[Namecoin]] addresses.

# Classification

- **System scope**: ZeroNet is a full-fleged service very similar to the Web.
It can be accessed directly from a state-of-the-art browser, since it acts like a local Web server.
Web requests are taken from the browser and interpreted by the client which fetches the websites from the ZeroNet network.
- **Underlying technology**: ZeroNet is based on [[BitTorrent]] for file transfer, and on [[Namecoin]] for optional domain name resolution.
- **Trust level**: Since ZeroNet is based on BitTorrent, it inherits most of its assumptions on trust.
The client needs to find a single BitTorrent peer that has the data and is willing to share it: the data can be verified using the `content.json` file, which itself is verified with the website address.
Therefore, ZeroNet efefctively needs one trusted peer with the correct data.<br>
To find that peer, ZeroNet relies on BitTorrent trackers, which are assumed to be trusted.
This might pose a risk, since trackers can omit selected peers in the information they share; ZeroNet therefore can also use a DHT-based system to find peers, just like in BitTorrent.<!-- where did I read this? -->
- **Replication technique**: ZeroNet is based on **opportunistic replication**.
Content is not replicated automatically: the ZeroNet client downloads (and automatically shares) only the content that they are interested in, just like in BitTorrent.
When a site is created, the author can "push" it to some peers in the network: this allows for better availability than in the normal BitTorrent scenario, where a new torrent is shared only by its creator until someone actively downloads that torrent.

# Similarities and advantages to WebR

- ZeroNet pretty much fits the requirements of WebR. It does not include a name resolution system, but resolves this by using Namecoin instead.

# Resources

- [Website](https://zeronet.io/)
- [GitHub repository](https://github.com/HelloZeroNet/ZeroNet)
