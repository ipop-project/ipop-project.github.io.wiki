### Configuration

In the page, we explain the flags of the configuration file in details. The default values are specified the fxlib.py file of the controller.

### Required Flags
These flags are required and must be defined in the configuration file.

Flag                        | Description
----------------------------|------------
ip4                         | Virtual IPv4 address of the IPOP local
xmpp_host                   | XMPP server domain or IP address
xmpp_port                   | XMPP port
xmpp_authentication_method  | Node Authentication Mode ("password or x509")
xmpp_accept_untrusted_server| Trusted XMPP server (Default= False) 
xmpp_username               | XMPP credential user ID (Present only when xmpp_authentication_method="password")
xmpp_password               | XMPP credential password(Present only when xmpp_authentication_method="password")
truststore                  | Truststore path containing XMPP server certificate file
certdirectory               | IPOP Node Certificate directory (Present only when xmpp_authentication_method="x509")
certfile                    | IPOP Node Public key filename (Present only when xmpp_authentication_method="x509")
keyfile                     | IPOP Node Private key filename (Present only when xmpp_authentication_method="x509")

### Optional Flags
**SocialVPN and GroupVPN flags**

Flag                  | Description
----------------------|------------
stun                  | List of usable STUN servers (defaults to the Google public STUN server)
turn                  | List of usable TURN servers with transport address, username, and password (i.e. `{"server": "host", "user": "username", "pass": "password"}`)
vpn_type              | Type of VPN (`"SocialVPN"` or `"GroupVPN"`)
ip6_prefix            | Prefix of IPv6 address
ip4_mask              | IPv4 address netmask (i.e. `16` for 172.31.0.0/16)
ip6_mask              | IPv6 address netmask
svpn_port             | Port number of the Tincan UDP local server
contr_port            | Port number of the controller UDP local server
tincan_logging        | Level of logging verbosity (`0` = error, `1` = info, or `2` = debug)
controller_logging    | Level of logging verbosity (`"ERROR"`, `"INFO"`, `"DEBUG"`, `"WARNING"`, or `"PKTDUMP"`)
stat_report           | Report statistics to a central server (`true` or `false`)
switchmode            | Operate in switchmode (`0` = disabled or `1` = enabled)
router_mode           | Operate in router mode (only works with OpenWRT) (`true` or `false`)
sec                   | DTLS security (`0` = disabled or `1` = enabled)
multihop              | Operate with multihop (`true` or `false`)
buf_size              | Size of the controller socket buffer
socket_read_wait_time | Wait time (in seconds) to receive a packet from the controller socket
trim_enabled          | Relay connections are trimmed when a STUN connection candidate is available (`true` or `false`)
timer_interval        | Interval (in seconds) to invoke a module's timer handler
dependencies          | List of dependent modules (i.e. TincanListener depends on TincanDispatcher)  
network_ignore_list   | Ignore the interfaces specified for the purpose of tunneling
use_central_visualizer| Enable sending network state information to the central visualizer module (see [testing your build](https://github.com/ipop-project/ipop-project.github.io/wiki/Testing-Your-Build))

**GroupVPN only flags**

Flag                  | Description
----------------------|------------
num_successors        | Number of successor links
num_chords            | Number of chord links
num_on_demand         | Number of on-demand links
num_inbound           | Number of inbound links (unrestricted for predecessor links)
ttl_link_initial      | Time-to-live (in seconds) for a new link to establish
ttl_link_pulse        | Time-to-live (in seconds) for an establish link to pulse
ttl_chord             | Time-to-live (in seconds) for an established chord link to potentially be replaced
ttl_on_demand         | Time-to-live (in seconds) for an established on-demand link to potentially be removed, depending on the transmission rate
threshold_on_demand   | Transmission rate (bytes sent per second) threshold for an established on-demand link to be kept alive or removed
num_pings             | Number of nodes to ping for availability
interval_ping         | Interval (in seconds) to ping other nodes for availability

### Examples
**Example 1**  Configuration for GroupVPN
```
{
  "CFx": {
    "tincan_logging": 2,
    "vpn_type": "GroupVPN",
    "ip4": "172.31.0.100",
    "ip4_mask": 16
  },
  "Logger": {
    "controller_logging": "DEBUG"
  },
  "TincanDispatcher": {
    "dependencies": ["Logger"]
  },
  "TincanListener" : {
    "socket_read_wait_time": 15,
    "dependencies": ["Logger", "TincanDispatcher"]
  },
  "TincanSender": {
    "switchmode": 0,
    "dependencies": ["Logger"]
  },
  "BaseTopologyManager": { 
    "sec": true, 
    "multihop": false, 
    "num_successors": 8, 
    "num_chords": 8, 
    "num_on_demand": 20, 
    "num_inbound": 40, 
    "ttl_link_initial": 60, 
    "ttl_link_pulse": 30, 
    "ttl_chord": 180, 
    "ttl_on_demand": 6000, 
    "threshold_on_demand": 128, 
    "timer_interval": 1, 
    "interval_management": 15, 
    "use_central_visualizer": false, 
    "interval_central_visualizer": 5, 
    "num_pings": 5, 
    "interval_ping": 300, 
    "dependencies": ["Logger"] 
  },
  "LinkManager": {
    "dependencies": ["Logger"]
  },
  "StatReport": {
    "enabled": true,
    "stat_server": "metrics.ipop-project.org",
    "stat_server_port": 8080,
    "timer_interval": 200,
    "dependencies": ["Logger"]
  },
  "CentralVisualizer": {
    "enabled": false,
    "name": "",
    "central_visualizer_addr": "",
    "central_visualizer_port": 51234,
    "dependencies": ["Logger"]
  },
"XmppClient": {
    "enabled": true,
    "xmpp_username": "xyz",
    "xmpp_password": "xyz",
    "xmpp_host": "xyz@xyz.com",
    "xmpp_port": 5222,
    "xmpp_authentication_method": "password",
    "xmpp_accept_untrusted_server": false,
    "truststore": "/etc/ssl/certs/ca-certificates.crt",
    "timer_interval": 15,
    "dependencies": ["Logger"]
  }
}
```
A network of users with this configuration creates a structured peer-to-peer topology with the following properties:

* about 8 successors (can temporarily be up to two times more)
* up to 8 chords
* up to 20 on-demand links
* about 40 in-bound links (max number of links can be up to 76 = 8+8+20+40) 
* initializing links have a time-to-live of 60 seconds before they are trimmed
* established links have a time-to-live of 30 seconds before they are trimmed
* chords have a time-to-live of 180 seconds before they may be replaced
* on-demand links have a time-to-live of 6000 seconds before they undergoes a threshold test
* on-demand links have a threshold of 128 transmitted bytes per second before they are trimmed


**Example 2**  Configuration for GroupVPN (Password based authentication)
```
{
  "CFx": {
    "tincan_logging": 2,
    "vpn_type": "GroupVPN",
    "ip4": "172.31.0.100",
    "ip4_mask": 16
  },
  "Logger": {
    "controller_logging": "DEBUG"
  },
  "TincanDispatcher": {
    "dependencies": ["Logger"]
  },
  "TincanListener" : {
    "socket_read_wait_time": 15,
    "dependencies": ["Logger", "TincanDispatcher"]
  },
 "TincanSender": { 
    "switchmode": 1, 
    "stun": ["stun.l.google.com:19302"],
    "turn": [{"server": "129.114.33.157:19302", "user": "svpnjingle", "pass": "password"}],
    "dependencies": ["Logger"] 
  }, 
  "BaseTopologyManager": { 
    "sec": true, 
    "multihop": false, 
    "num_successors": 20, 
    "num_chords": 0, 
    "num_on_demand": 0, 
    "num_inbound": 20, 
    "ttl_link_initial": 60, 
    "ttl_link_pulse": 30, 
    "ttl_chord": 180, 
    "ttl_on_demand": 6000, 
    "threshold_on_demand": 128, 
    "timer_interval": 1, 
    "interval_management": 15, 
    "use_central_visualizer": false, 
    "interval_central_visualizer": 5, 
    "num_pings": 5, 
    "interval_ping": 300, 
    "dependencies": ["Logger"] 
  },
  "LinkManager": {
    "dependencies": ["Logger"]
  },
  "StatReport": {
    "enabled": true,
    "stat_server": "metrics.ipop-project.org",
    "stat_server_port": 8080,
    "timer_interval": 200,
    "dependencies": ["Logger"]
  },
  "CentralVisualizer": {
    "enabled": false,
    "name": "",
    "central_visualizer_addr": "",
    "central_visualizer_port": 51234,
    "dependencies": ["Logger"]
  },
"XmppClient": {
    "enabled": true,
    "xmpp_username": "xyz",
    "xmpp_password": "xyz",
    "xmpp_host": "xyz@xyz.com",
    "xmpp_port": 5222,
    "xmpp_authentication_method": "password",
    "xmpp_accept_untrusted_server": false,
    "truststore": "/etc/ssl/certs/ca-certificates.crt",
    "timer_interval": 15,
    "dependencies": ["Logger"]
  }
}
```
A network of (up to 20) users with this configuration creates an all-to-all topology. The stun and turn flags are explicitly provided. IPOP is operating in switchmode.

**Example 3**  Configuration for GroupVPN (x509 Authentication Mode)
```
{
  "CFx": {
    "tincan_logging": 2,
    "vpn_type": "GroupVPN",
    "ip4": "172.31.0.100",
    "ip4_mask": 16
  },
  "Logger": {
    "controller_logging": "DEBUG"
  },
  "TincanDispatcher": {
    "dependencies": ["Logger"]
  },
  "TincanListener" : {
    "socket_read_wait_time": 15,
    "dependencies": ["Logger", "TincanDispatcher"]
  },
 "TincanSender": { 
    "switchmode": 1, 
    "stun": ["stun.l.google.com:19302"],
    "turn": [{"server": "129.114.33.157:19302", "user": "svpnjingle", "pass": "password"}],
    "dependencies": ["Logger"] 
  }, 
  "BaseTopologyManager": { 
    "sec": true, 
    "multihop": false, 
    "num_successors": 20, 
    "num_chords": 0, 
    "num_on_demand": 0, 
    "num_inbound": 20, 
    "ttl_link_initial": 60, 
    "ttl_link_pulse": 30, 
    "ttl_chord": 180, 
    "ttl_on_demand": 6000, 
    "threshold_on_demand": 128, 
    "timer_interval": 1, 
    "interval_management": 15, 
    "use_central_visualizer": false, 
    "interval_central_visualizer": 5, 
    "num_pings": 5, 
    "interval_ping": 300, 
    "dependencies": ["Logger"] 
  },
  "LinkManager": {
    "dependencies": ["Logger"]
  },
  "StatReport": {
    "enabled": true,
    "stat_server": "metrics.ipop-project.org",
    "stat_server_port": 8080,
    "timer_interval": 200,
    "dependencies": ["Logger"]
  },
  "CentralVisualizer": {
    "enabled": false,
    "name": "",
    "central_visualizer_addr": "",
    "central_visualizer_port": 51234,
    "dependencies": ["Logger"]
  },
"XmppClient": {
    "enabled": true,
    "xmpp_host": "xyz@xyz.com",
    "xmpp_port": 5222,
    "xmpp_authentication_method": "x509",
    "truststore": "/etc/ssl/certs/ca-certificates.crt",
    "certdirectory": "/home/certs/",
    "certfile": "publickey.crt",
    "keyfile": "priavetkey.crt",
    "timer_interval": 15,
    "dependencies": ["Logger"]
  }
}
```
A network of (up to 20) users with this configuration creates an all-to-all topology. The stun and turn flags are explicitly provided. IPOP is operating in switchmode.

**Example 4** Configuration for SocialVPN
```
{
  "CFx": {
    "tincan_logging": 2,
    "vpn_type": "SocialVPN",
    "ip4_mask": 24
  },
  "Logger": {
    "controller_logging": "DEBUG"
  },
  "TincanDispatcher": {
    "dependencies": ["Logger"]
  },
  "TincanListener" : {
    "socket_read_wait_time": 15,
    "dependencies": ["Logger", "TincanDispatcher"]
  },
  "TincanSender": {
    "dependencies": ["Logger"]
  },
  "Monitor": {
    "trigger_con_wait_time": 120,
    "use_central_visualizer": false,
    "dependencies": ["Logger"]
  },
  "BaseTopologyManager": {
    "link_trimmer_wait_time": 30,
    "on-demand_connection": false,
    "on-demand_inactive_timeout": 600,
    "multihop": false,
    "sec": true,
    "timer_interval": 15,
    "dependencies": ["Logger"]
  },
  "LinkManager": {
    "dependencies": ["Logger"]
  },
  "AddressMapper": {
    "ip4": "172.31.0.100",
    "dependencies": ["Logger"]
  },
  "Watchdog": {
    "timer_interval": 10,
    "dependencies": ["Logger"]
  },
  "StatReport": {
    "enabled": true,
    "stat_server": "metrics.ipop-project.org",
    "stat_server_port": 8080,
    "timer_interval": 200,
    "dependencies": ["Logger"]
  },
  "CentralVisualizer": {
    "enabled": false,
    "name": "",
    "central_visualizer_addr": "",
    "central_visualizer_port": 51234,
    "dependencies": ["Logger"]
  },
 "XmppClient": {
    "enabled": true,
    "xmpp_username": "xyz",
    "xmpp_password": "xyz",
    "xmpp_host": "xyz@xyz.com",
    "xmpp_port": 5222,
    "xmpp_authentication_method": "password",
    "xmpp_accept_untrusted_server": false,
    "truststore": "/etc/ssl/certs/ca-certificates.crt",
    "timer_interval": 15,
    "dependencies": ["Logger"]
  }
}
```
A network of users with this configuration creates a social network. Stat reporting is enabled to send statistical information to metrics.ipop-project.org.