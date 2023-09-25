This project aims to provide a tool that interconnects common cryptographic interfaces, e.g., [PKCS#11](https://docs.oasis-open.org/pkcs11/pkcs11-base/v3.0/csprd01/pkcs11-base-v3.0-csprd01.html), or FIDO2, with threshold platforms, e.g., [MeeSign](https://meesign.crocs.fi.muni.cz/). Such interconnection results in highly customizable threshold authentication in originally intended single-party authentication environments.

## Components

The MPC Bridge consists of multiple components:

- [Bridge Controller](.%2FBridge-Controller) ([GitHub](https://github.com/KristianMika/bridge-controller))
- [Cryptoki Bridge](.%2FCryptoki-Bridge) ([GitHub](https://github.com/KristianMika/cryptoki-bridge))
- [FIDO2 Bridge](.%2FFido2-Bridge) (tbd)
- [Web eID Bridge](.%2FWeb-eID-Bridge) (tbd)
