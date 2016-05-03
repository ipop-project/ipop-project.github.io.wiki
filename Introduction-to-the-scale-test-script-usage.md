Scale-Test for IPOP
---

## Description

This project composes a set of scripts for automating the deployment and simulation of IPOP networks. Scale-Test supports both GroupVPN (using a structured peer-to-peer topology) and SocialVPN (using an unstructured, social topology),

#### References

[1] [IPOP](http://ipop-project.org/) 

[2] [IPOP GitHub](https://github.com/ipop-project) 

[3] [Scale-Test concept](https://github.com/ipop-project/ipop-project.github.io/wiki/Testing-Your-Build) 

## Usage

#### Preparing physical nodes (using either remote or local virtual machine, tested on CloudLab and VirtualBox)

---
>The following steps are used for creating remote virtual machines on CloudLab
>
>If you are testing on a local machine, please make sure you can ssh to it from your host machine. 

##### Pre-defined profiles

Use any of the following pre-defined profiles:

```
IPOP_SCALE_TEST_1_VIVID
IPOP_SCALE_TEST_2_VIVID
IPOP_SCALE_TEST_5_VIVID
```

##### Create a profile

Create a profile, with at least one node and each node containing the following properties:

* Node Type ```raw-pc```

* Hardware Type ```c220g2```

* Disk Image ```Other...``` with URN ```urn:publicid:IDN+emulab.net+image+emulab-ops:UBUNTU15-04-64-STD```

* Check the ```Publicly Routable IP``` option

##### Create an experiment

Note: ensure that the host's SSH keys are added to the CloudLab account.

Instantiate this profile as to create an experiment.

>End of creating virtual machine on CloudLab

---
>The following are steps you may take to setup your local virtual machine

##### Install the ssh service: 
    ```
    sudo apt-get install ssh
    ```
##### Enable the ssh from host to guest (virtual machine)
Create a public&private key pair on the host machine: `ssh-keygen -t rsa`. Then copy it into the `~/.ssh/authorized_keys` (create one if not exists).

##### Allow the nopasswd ssh
Modify the `/etc/ssh/sshd_config` file to add/uncomment following lines: 
1. change `PasswordAuthentiation yes` -> `PasswordAuthentiation no`
2. uncomment `# AuthorizedKeysFile    %h/.ssh/authorized_keys`

Modify the `/etc/sudoers.tmp` file to add/uncomment following lines: 
1. `sudo visudo` to open the file
2. remove `Defaults requiretty` (removes restriction that all ssh sessions must require a tty instance)
3. add `Defaults !authenticate`
4. add `$USER ALL=(ALL) NOPASSWD: ALL` (user `$USER` has root privileges and does not need to login)
5. `sudo systemctl restart sshd` (restart ssh daemon)

>End of setting up virtual machine locally (VirtualBox)

---
#### Using the automated test script

##### Setup the configuration
> If you are using only remote machines such as the CloudLab:

Open the ```List View``` tab to view the connections. Copy the connections (of the form ```<username>@<hostname>```) into ```scale/scale.cfg``` as ```NODE```, ```SERVER```, or ```FORWARDER```. Also specify the ```SIZE``` (the number of IPOP instances)

> If you are using only a local machine such as the VMware:

Make sure you can ssh from your host machine to the local virtual machine. Then please copy the `username@ip` of the virtual machine (which can be reached from the host machine) into `scale/scale.cfg` as `NODE`,`SERVER`, and `FORWARDER`(optional for visualizer). Also specify the `SIZE` (the number of IPOP instances)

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

### Other

#### Using the Ubuntu 14.04 LTS

By default, Scale-Test only supports Ubuntu 15.04. To use Ubuntu 14.04 LTS, modify ```scale/node/node.bash``` and set the variable ```NEW_TEST``` to ```false``` prior to deployment. The usage for Scale-Test is the same.

A reference profile with one physical-node and 20 LXC-nodes is available: ```IPOP_SCALE_TEST_1_TRUSTY```
