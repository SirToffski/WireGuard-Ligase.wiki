## Introduction
The main goal of this project is to simplify deploying a WireGuard VPN server using self-hosted solutions. Those can be an on-premise server with a publicly route-able address, or a third party vendor hosted solution (AWS, DigitalOcean, Vultr, etc). Often times spinning up a virtual private server instance and deploying a VPN tunnel are non-trivial tasks requiring a significant amount of time, effort, and concentration. WireGuard-Ligase is designed to change this.

### Background
If you are not familiar with WireGuard yet, here are some starting points to get yourself familiar with it:

* [Official Website](https://www.wireguard.com/)
* [Whitepaper](https://www.wireguard.com/papers/wireguard.pdf) by the project's author Jason A. Donenfeld
* A [formal research paper](https://hal.inria.fr/hal-02100345/document) presenting the first mechanised cryptographic proof of the protocol underlying WireGuard

To sum the above in a few words - _WireGuard_ is a __layer 3 network tunnel__. It uses _Curve25519_ points as pre-shared static keys to achieve mutual authentication, drawing it's inspiration from _OpenSSH_. The most attractive features of the protocol are:
* Simplicity
* Security
* Speed

Secure and speedy transport is accomplished by encapsulating packets sent over _UDP_ using  _ChaCha20Poly1305_ authenticated-encryption. To compare with _OpenVPN_ - using Amazon EC2 to host an _OpenVPN_ server, my clients were achieving a maximum of ~80 Mbps of down/uplink. Similar EC2 setup hosting _Wireguard_ server allows > 200 Mbps of down/uplink for clients. The performance increase is self explanatory.

### Use cases
Since the protocol is fairly new and in active development - it's purpose is not yet to replace other tunnelling solutions in an **enterprise** high-risk / high-stakes environment. **IPSEC** remains the _de facto_ golden standard for the enterprise.
However, the simplicity of the setup combined with high default security / performance makes _WireGuard_ an attractive solution for personal VPN servers.

### Implementation
The entire project consists of _bash_ scripts designed to speed up and to simplify tedious manual tasks involved in lifting a tunnel. Originally, _Ansible_ was considered as an alternative to _bash_, however it was decided to implement the scripts in _bash_ only. The reasons for choosing _bash_ are:
* _Bash_ is a default shell in most Linux distributions. Unlike _Ansible_ - which needs to be installed - bash is available out of the box.
* A lot of people are somewhat familiar with _bash_. The author hopes this will make it easier for more people to mod the scripts for their own needs.
* Finally - in a selfish way - this is a good platform for the author / anyone else to learn _bash_ scripting while contributing to the community.


