### Obtaining GroupVPN

1. Download GroupVPN from the [downloads repository](https://github.com/ipop-project/downloads/releases).

	```bash
	wget https://github.com/ipop-project/Downloads/releases/download/v16.01.0/ipop-v16.01.0_ubuntu.tar.gz
	tar xf ipop-v16.01.0_ubuntu.tar.gz
	```

### Configuring GroupVPN

1. Create a configuration file for GroupVPN

	```bash
	cp config/sample-gvpn-config.json config/gvpn-config.json
	```

2. Update `config/gvpn-config.json` according to your needs. The `ip4`, `xmpp_username`, `xmpp_password`, and `xmpp_host` flags are required; GroupVPN currently supports static IPv4 address assignment and thus `ip4` should be different for each machine. See the [configuration page](https://github.com/ipop-project/ipop-project.github.io/wiki/Controller-Configuration) for more information about the configuration options available for GroupVPN.

	```bash
	nano config/gvpn-config.json
	```

	```json
	...
	    "CFx": {
	        "xmpp_username": "username@dukgo.com",
	        "xmpp_password": "password123",
	        "xmpp_host": "dukgo.com",
	```
	```json
	...
	    "BaseTopologyManager": {
	         "ip4": "172.31.0.100",
	```

### Running GroupVPN

1.  Launch the ipop-tincan program

	```bash
	sudo sh -c './ipop-tincan &> tin.log &'
	```

2.  Run the controller using the `config/gvpn-config.json` configuration

	```bash
	cd controllers
	python -m controller.Controller -c config/gvpn-config.json &> ctl.log &
	```

3.  Check on the current status of your network using netcat

    ```bash
    echo -e '\x02\x01{"m":"get_state"}' | netcat -q 1 -u 127.0.0.1 5800
    ```

4.  Check the network devices and IPv4 address for your device

    ```bash
    ifconfig ipop
    ```

    [[ifconfig.png]]

**Run GroupVPN on another machine using the same credentials (but different `ip4` addresses) and they will connect to each other.**

### Stopping GroupVPN

1.  Kill GroupVPN

	```bash
	sudo killall ipop-tincan
	ps aux | grep -v grep | grep controller.Controller | awk '{print $2}' | xargs sudo kill -9
	```

------------------------------------------------------------------------------------------------------------------

### Obtaining SocialVPN

1. Download SocialVPN from the [downloads repository](https://github.com/ipop-project/downloads/releases).

	```bash
	wget https://github.com/ipop-project/Downloads/releases/download/v16.01.0/ipop-v16.01.0_ubuntu.tar.gz
	tar xf ipop-v16.01.0_ubuntu.tar.gz
	```

### Configuring SocialVPN

1. Create a configuration file for SocialVPN

	```bash
	cp config/sample-svpn-config.json config/svpn-config.json
	```

2. Update `config/svpn-config.json` according to your needs. The `xmpp_username`, `xmpp_password`, and `xmpp_host` flags are required; SocialVPN currently **doesn't** support static IPv4 address assignment (the IPv4 address here will not be used for actual communication). Please assign every machine the same `ip4` address as a baseline (e.g 172.31.0.100 for everyone) so that a unique address based on this baseline will be assigned to the machine for actual communication. For example, everyone itself is 172.31.0.**100**, then its first peer will be 172.31.0.**101**; the second peer will be 172.31.0.**102**; so on so forth... 
See the [configuration page](https://github.com/ipop-project/ipop-project.github.io/wiki/Controller-Configuration) for more information about the configuration options available for SocialVPN.

	```bash
	nano config/svpn-config.json
	```

	```json
	...
	    "CFx": {
	        "xmpp_username": "username@dukgo.com",
	        "xmpp_password": "password123",
	        "xmpp_host": "dukgo.com",
	```

### Running SocialVPN

1.  Launch the ipop-tincan program

	```bash
	sudo sh -c './ipop-tincan &> tin.log &'
	```

2.  Run the controller using the `config/svpn-config.json` configuration

	```bash
	cd controllers
	python -m controller.Controller -c config/svpn-config.json &> ctl.log &
	```

3.  Check on the current status of your network using netcat

    ```bash
    echo -e '\x02\x01{"m":"get_state"}' | netcat -q 1 -u 127.0.0.1 5800
    ```

4.  Check the network devices and IPv4 address for your device

    ```bash
    ifconfig ipop
    ```

    ![ifconfig_ipop](https://github.com/birdyhuang/ScreenShot/blob/master/ipop/ifconfig_ipop.png?raw=true)

**Run SocialVPN on another machine using the same credentials and they will be able to connect to each other.**

### Stopping SocialVPN

1.  Kill SocialVPN

	```bash
	sudo killall ipop-tincan
	ps aux | grep -v grep | grep controller.Controller | awk '{print $2}' | xargs sudo kill -9
	```
