An external configuration file is needed when running IPOP. A
sample configuration file is provided with the Controllers source code. Valid Xmpp
credentials are required. TURN and OverlayVisualizer credentials are optional,
keys should be removed if unused. Default configuration settings are provided in fxlib.py in the Controllers source code.


The external configuration file and the settings in fxlib.py are merged. If a key is provided in both files, the key in the external configuration file will take precedence.

#### Sample GroupVPN Configuration File 
```
{
  "CFx": {
    "Model": "GroupVPN" # Type of VPN (`"SocialVPN"` or `"GroupVPN"`)
  },
  "Logger": {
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
    "WebServiceAddress": "***:8081/insertdata",
    "NodeName": "***"
  }
}
```
#### Defaults (fxlib.py)
```
{
    "CFx": {
        "local_uid": "",  # Attribute to store node UID needed by Statreport and SVPN
        "uid_size": 40,   # No of bytes for node UID
        "ipopVerRel": ipopVerRel,
    },
    "Logger": {
        "Enabled": True,
        "LogLevel": "ERROR",      # Types of messages to log, <ERROR>/<WARNING>/<INFO>/<DEBUG>
        "LogOption": "File",      # Send logging output to <File> or <Console>
        "LogFilePath": "./logs/",
        "CtrlLogFileName": "ctrl.log",
        "TincanLogFileName": "tincan.log",
        "LogFileSize": 1000000,   # 1MB sized log files
        "BackupLogFileCount": 5,   # Keep up to 5 files of history
        "ConsoleLevel": None
    },
    "TincanInterface": {
        "buf_size": 65507,      # Max buffer size for Tincan Messages
        "SocketReadWaitTime": 15,   # Socket read wait time for Tincan Messages
        "ctrl_recv_port": 5801,     # Controller UDP Listening Port
        "ip6_prefix": "fd50:0dbc:41f2:4a3c",
        "localhost": "127.0.0.1",
        "ctrl_send_port": 5800,     # Tincan UDP Listening Port
        "localhost6": "::1",
        "dependencies": ["Logger"]
    },
    "LinkManager": {
        "Enabled": True,
        "TimerInterval": 10,                # Timer thread interval in sec
        "InitialLinkTTL": 120,              # Initial Time to Live for a p2p link in sec
        "LinkPulse": 180,                   # Time to Live for an online p2p link in sec
        "MaxConnRetry": 5,                  # Max Connection Retry attempts for each p2p link
        "dependencies": ["Logger", "TincanInterface"]
    },
    "BroadcastForwarder": {
        "Enabled": True,
        "TimerInterval": 10,                # Timer thread interval in sec
        "dependencies": ["Logger", "TincanInterface", "LinkManager"]
    },
    "ArpCache": {
        "Enabled": True,
        "dependencies": ["Logger", "TincanInterface", "LinkManager"]
    },
    "IPMulticast": {
        "Enabled": False,
        "dependencies": ["Logger", "TincanInterface", "LinkManager"]
    },
    "XmppClient": {
        "Enabled": True,
        "TimerInterval": 10,
        "MessagePerIntervalDelay": 10,      # No of XMPP messages after which the delay has to be increased
        "InitialAdvertismentDelay": 5,      # Initial delay for Peer XMPP messages
        "XmppAdvrtDelay": 5,                # Incremental delay for XMPP messages
        "MaxAdvertismentDelay": 30,         # Max XMPP Message delay
        "dependencies": ["Logger", "TincanInterface", "LinkManager"]
    },
    "BaseTopologyManager": {
        "Enabled": True,
        "TimerInterval": 10,            # Timer thread interval in sec
        "dependencies": ["Logger", "TincanInterface", "XmppClient"]
    },
    "OverlayVisualizer": {
        "Enabled": False,           # Set this field to True for sending data to the visualizer
        "TimerInterval": 5,                         # Timer thread interval
        "WebServiceAddress": ":8080/insertdata",    # Visualizer webservice URL
        #"TopologyDataQueryInterval": 5,             # Interval to query TopologyManager to get network stats
        #"WebServiceDataPostInterval": 5,            # Interval to send data to the visualizer
        "NodeName": "",                             # Node Name as seen from the UI
        "dependencies": ["Logger", "BaseTopologyManager"]
    },
    "StatReport": {
        "Enabled": False,
        "TimerInterval": 200,
        "StatServerAddress": "metrics.ipop-project.org",
        "StatServerPort": 8080,
        "dependencies": ["Logger"]
    }
}
```