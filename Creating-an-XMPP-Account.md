**Estimated Time: < 5 Minutes**

You need at least one XMPP user to run IPOP. If you don't have any, you may create one for free. There are several free XMPP services available such as [[https://xmpp.is]].

- Open [[https://xmpp.is]] in a web browser.
- Pick [Register > xmpp.is](https://xmpp.is/register/xmpp_is/) from the top menu.
- Choose a username and password and register your free account.

In order to use IPOP, you need to enter your XMPP username and password in the IPOP configuration file, `ipop-config.json`. For instance, it would be like this:

```json
.
.
.
  "XmppClient": {
    "XmppDetails": [
      {
        "AddressHost": "XMPP.IS",
        "Port": "5222",
        "TapName": "ipop_tap0",
        "AuthenticationMethod": "password",
        "Username": "YOUR_USERNAME@XMPP.IS",
        "Password": "YOUR_PASSWORD",
        "TrustStore": "/etc/ssl/certs/ca-certificates.crt",
        "CertDirectory": "/home/certs/",
        "CertFile": "publickey.crt",
        "Keyfile": "priavetkey.crt",
        "AcceptUntrustedServer": true
      }
    ],
    "TimerInterval": 10
  },
.
.
.
```