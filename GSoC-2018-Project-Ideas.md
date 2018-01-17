# Project Ideas for Google Summer of Code 2018

## Project: Security enhancements to IPOP

### Task: Dynamic VPN node revocation

In addition to a username/password authentication option, IPOP also allows nodes to authenticate to an XMPP service using X.509 public key certificates. This enables nodes to be dynamically added to an VPN by installing an X.509 certificate signed by a trusted CA into the VPN node. 

Revoking a node (Alice) requires not only removing Alice from the list of users in the XMPP server, but also terminating any peer-to-peer links that any other node (Bob, Carol, Dave) may have with Alice. 

This task is to implement a mechanism to disseminate and incorporate certificate revocation lists on IPOP nodes.

### Task: IPSEC end-to-end encryption

Individual IPOP links are secured with TLS/DTLS; in some applications, it is necessary to also support end-to-end encryption. It is possible to encapsulate IPOP over IPOP to provide both TLS/DTLS security per link, and end-to-end security using IPsec.

This project is to implement a module to programmatically configure IPsec endpoints of a virtual network using StrongSwan Versatile Internet Key Exchange (VICI)


