# ZeroNet

ZeroNet is a Decentralized web platform using Bitcoin-like cryptography and BitTorrent network.

ZeroNet offers no hosting costs, is impossible to shut down and has no single point of failure.

ZeroNet is based on public-key cryptography. When you create a new site, a private and a public key are created. These are used to verify that content was not tampered with. The public key is actually a Bitcoin address.

ZeroNet uses [[BitTorrent]] to distribute content. Each website is described by a particular file named `content.json`. This file contains the hashes of every other file contained in the website, so that it can be verified when downloaded.

Since it uses BitTorrent, once a user downloads a website it also starts to serve it to other users.

It supports content updates: when an update is ready, the site owner pushes the new `content.json` to some people hosting the website. Once they checked that it's valid and newer, they start downloading the new files and to push them to other visitors. The browser is also immediately notified of the change through WebSocket API.

ZeroNet sites support multi-user edits. Users who want to edit the site request edit permissions from the website owner, which grants them edit signing permission on one or more files. These files are then published to the network.

ZeroNet is content addressed, meaning that sites have the public key of the website as URL, but supports [[Namecoin]] addresses.

# Similarities and advantages to WebR

- ZeroNet pretty much fits the requirements of WebR. It does not include a name resolution system, but resolves this by using Namecoin instead.

# Resources

- [Website](https://zeronet.io/)
- [GitHub repository](https://github.com/HelloZeroNet/ZeroNet)
