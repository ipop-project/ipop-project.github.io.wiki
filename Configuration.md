### Configuration

An external configuration file is needed when running the IPOP controller. A
sample configuration file is provided in the Controllers Repo. Valid Xmpp
credentials are required. TURN and OverlayVisualizer credentials are optional,
their keys should be removed if unused.


#### Sample GroupVPN Configuration File
```
{
  "CFx": {
    "Model": "GroupVPN" # Type of VPN (`"SocialVPN"` or `"GroupVPN"`)
  },
  "Logger": {
    "Enabled": true,
    "LogLevel": "WARNING", # Level of logging verbosity (`"ERROR"`, `"INFO"`, `"DEBUG"`, `"WARNING"`)
    "LogOption": "File",
    "LogFilePath": "./logs/",
    "CtrlLogFileName": "ctrl.log",
    "TincanLogFileName": "tincan.log",
    "LogFileSize": 5000000,
    "BackupLogFileCount": 5
  },
  "TincanInterface": {
    "ctrl_recv_port": 5801, # Port number of the controller UDP local server
    "localhost": "127.0.0.1",
    "ctrl_send_port": 5800, # Port number of the Tincan UDP local server
    "localhost6": "::1",
    "dependencies": ["Logger"],
    "Vnets": [
      {
        "Name" : "ipop_tap0",
        "IP4": "10.254.0.10", # Virtual IPv4 address of the IPOP local
        "IP4PrefixLen": 16,
        "MTU4": 1200,
        "XMPPModuleName": "XmppClient",
        "TapName": "ipop_tap0",
        "Description": "Beta 2 Test Network",
        "IgnoredNetInterfaces": [ "ipop_tap0" ],
        "L2TunnellingEnabled": true
      }
    ],
    "Stun": [ "stun.l.google.com:19302" ], # List of usable STUN servers (defaults to the Google public STUN server)
    "Turn": [{ List of usable TURN servers with transport address, username, and password
        "Address": "***:19302",
        "User": "***",
        "Password": "***"
      }]
  },
  "XmppClient": {
    "XmppDetails": [
      {
        "AddressHost": "***",
        "Port": "5222",
        "TapName": "ipop_tap0",
        "AuthenticationMethod": "password",
        "Username": "***", # AuthenticationMethod="password" only
        "Password": "***", # AuthenticationMethod="password" only
        "TrustStore": "/etc/ssl/certs/ca-certificates.crt", # AuthenticationMethod="x509" only
        "CertDirectory": "/home/certs/", # AuthenticationMethod="x509" only
        "CertFile": "publickey.crt", # AuthenticationMethod="x509" only
        "Keyfile": "priavetkey.crt", # AuthenticationMethon="x509" only
        "AcceptUntrustedServer": true
      }
    ],
    "TimerInterval": 10 # Interval (in seconds) to invoke a module's timer handler
  },
  "OverlayVisualizer": {
    "Enabled": false,
    "WebServiceAddress": "***:8081/insertdata",
    "NodeName": "***"
  }
}
```
