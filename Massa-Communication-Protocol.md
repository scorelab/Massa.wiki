This document depicts how each part of Massa communication works.

## Creating an account
1. Simply login using GitHub account.

## Creating a new download
1. Create a new repository on GitHub.
1. Repo name `__Massa_Dwnld_{ddMMyyyyHHMMSS}_{UUID:4}`
    * Example repository name `__Massa_Dwnld_11032018073750_f64f`
    * UUID4 is used and first 4 characters are extracted from base16 representation. 
    * Time should be calculated to `UTC+0`
    * This repository will be hereby known as `Repo`
1. **TBD**: Private, Public repos, etc.

## Adding a user to group
1. Once a new download is created, main user can add others users to the group.
1. Github username will be used.

## Creating a group secret - Different locations
Assume that there are 3 members in the group. `Alice`, `Bob`, and `Cartman`.
1. In this scenario `Alice` is the one to create a group.
1. Alice generates a key pair `Gs=(Spr,Spub)`
    * `Gs`   - Group Secret
    * `Spr`  - Secret Private Key
    * `Spub` - Secret Public Key
1. Everyone will create their own key pair.
    * `kAlice` (`kAlice != Gs`)
    * `kBob`
    * `kCartman`
1. `ECDH` curve should be selected.
1. `Gs` will be shared using the `ECDH`
1. After ECDH is performed a symmetric key (`Sk`) is created.
1. `Sk` is used to encrypt and send the `Gs` to others.
1. **TBD**: How safe is this ?

## Creating a group secret - Same physical location
Assume that there are 3 members in the group. `Alice`, `Bob`, and `Cartman`.
1. In this scenario `Alice` is the one to create a group.
1. Alice generates a key pair `Gs=(Spr,Spub)`
    * `Gs`   - Group Secret
    * `Spr`  - Secret Private Key
    * `Spub` - Secret Public Key
1. Encode the key-pair to a QR Code.
1. Others will scan the QR Code and get the key pair.
1. http://blog.qr4.nl/page/QR-Code-Data-Capacity.aspx
1. **TBD**: QR Code version, Size, Error recovery.

## Block allocation 
A download will be broken to (equal sized where possible) blocks. Each and every block is assigned a unique ID.
Once all the blocks are downloaded they should me merged in a single destination where it can later be shared.

## Consensus
There is a need for Massa distributed agents to communicate to allocate blocks. However download progress sharing should also be considered. Agents shouldn't download same block. If one agent becomes unavailable others should be able to download half-downloaded blocks. This should be done without wasting too much data as we are trying to preserve internet bandwidth.

### Algorithms
* [PAXOS](http://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
* [RAFT](https://raft.github.io/)