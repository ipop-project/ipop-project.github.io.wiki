## Description

This tutorial guides you through the deployment of an IPOP GroupVPN virtual network to provide you with a hands-on experience of the system's functionality and how to configure/run IPOP. It is pre-configured to work within a single Ubuntu 15.04 VMware/VirtualBox VM to make it easy for anyone to reproduce it on their own computers and test-drive IPOP for the first time. The tutorial deploys all services IPOP uses (XMPP, STU, TURN), as well as 20 IPOP nodes on 20 LXC containers within the VM. 

## Usage

#### Preparing your virtual machine

You will need a 64-bit Ubuntu 15.04 VM to run this tutorial. It has been tested on [this VMware image](http://www.osboxes.org/ubuntu/#ubuntu-15_04-vmware)

##### Getting your virtual machine ready

You will need to install a few packages:

    ```
    sudo apt-get update
    sudo apt-get install git
    sudo apt-get install ssh
    sudo apt-get install python3-tk
    ```

##### Enable ssh from host to guest (virtual machine)
Create a public/private key pair on the host machine: 

    ```
    ssh-keygen -t rsa    (enter a blank passphrase)
    cd ~/.ssh
    cp id_rsa.pub authorized_keys
    chmod 600 authorized_keys
    ```

##### Allow the nopasswd ssh
Modify the `/etc/ssh/sshd_config` file to add/uncomment the following lines: 
1. change `PasswordAuthentiation yes` -> `PasswordAuthentiation no`
2. uncomment `# AuthorizedKeysFile    %h/.ssh/authorized_keys`

Modify the `/etc/sudoers.tmp` file to add/uncomment following lines: 
1. `sudo visudo` to open the file
2. remove `Defaults requiretty` (removes restriction that all ssh sessions must require a tty instance)
3. add `Defaults !authenticate`
4. add `osboxes ALL=(ALL) NOPASSWD: ALL` (user osboxes has root privileges and does not need to login)
5. `sudo systemctl restart sshd` (restart ssh daemon)


#### Download the automated test script

This tutorial uses scale-test, an automated test script that install and configures all software needed to run a test IPOP network of a few nodes.

    ```
    cd
    git clone https://github.com/ssabogal/ipop-gvpn-scale-test.git
    ```

##### Setup the configuration

Now edit the scale.cfg file and configure it for your VM. 

    ```
    cd ipop-gvpn-scale-test
    vi scale/scale.cfg
    
    NODE      osboxes@IP1.IP2.IP3.IP4   - replace IP1.IP2.IP3.IP4 with your VM's eth0 address
    SERVER    osboxes@IP1.IP2.IP3.IP4
    FORWARDER osboxes@IP1.IP2.IP3.IP4
    SIZE      20
    ```

##### Run the bash script:

`bash scale/scale.bash`

Enter the following commands:

```
download  # retrieves the latest release of IPOP
accept    # enter 'yes' if prompted
install	  # install all dependencies
init	  # initialize all Linux Containers (LXC) in the virtual machine
source	  # copy configuration files to all LXCs
config <gvpn | svpn> [options]
run all   # run the test
```

#### Configuration

The ```config``` command supports user-configurable options for generating highly customized IPOP configurations.

+ For GroupVPN:

	```
	config gvpn <num_successors> <num_chords> <num_on_demand> <num_inbound> <ttl_link_initial> <ttl_link_pulse> <ttl_chord> <ttl_on_demand> <threshold_on_demand>
	```

	+ Example: ```config gvpn 2 3 2 8 60 30 180 60 128``` defines a GroupVPN topology with the follow characteristics:

		+ about 2 successors
		+ up to 3 chords
		+ up to 2 on-demand links
		+ about 8 in-bound links
		+ initializing links have a time-to-live of 60 seconds before they are trimmed
		+ established links have a time-to-live of 30 seconds before they are trimmed
		+ chords have a time-to-live of 180 seconds before they may be replaced
		+ on-demand links have a time-to-live of 60 seconds before they undergoes a threshold test
		+ on-demand links have a threshold of 128 transmitted bytes per second before they are trimmed

+ For SocialVPN:

	```
	config svpn
	```

	+ Example: ```config svpn``` defines a SocialVPN topology.


#### Using the visualizer:

Note: the visualizer depends on TKinter, use ```pacman -S tk``` (in Archlinux) or ```apt-get install python3-tk``` (in Ubuntu/Debian).

In scale.bash:

```
forward <forwarder port>
visualize <forwarder port> <gvpn | svpn>
```


#### References

[1] [IPOP](http://ipop-project.org/) 

[2] [IPOP GitHub](https://github.com/ipop-project) 

[3] [Scale-Test concept](https://github.com/ipop-project/ipop-project.github.io/wiki/Testing-Your-Build) 

[4] [More about scale-test](https://github.com/ipop-project/Release-Management/tree/master/Test/ipop-scale-test)
