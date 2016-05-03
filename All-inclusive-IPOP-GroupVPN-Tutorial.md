## Description

This tutorial guides you through the deployment of an IPOP GroupVPN virtual network to provide you with a hands-on experience of the system's functionality and how to configure/run IPOP. It is pre-configured to work within a single Ubuntu 15.04 VMware/VirtualBox VM to make it easy for anyone to reproduce it on their own computers and test-drive IPOP for the first time. The tutorial deploys all services IPOP uses (XMPP, STU, TURN), as well as 20 IPOP nodes on 20 LXC containers within the VM. 

## Usage

#### Preparing your virtual machine

You will need a 64-bit Ubuntu 15.04 VM to run this tutorial. It has been tested on [this VMware image](http://www.osboxes.org/ubuntu/#ubuntu-15_04-vmware)

##### Getting your virtual machine ready

You will need to install a few packages:

    sudo apt-get update
    sudo apt-get install git
    sudo apt-get install ssh
    sudo apt-get install python3-tk

##### Enable ssh from host to guest (virtual machine)
Create a public/private key pair on the host machine: 

    ssh-keygen -t rsa    (enter a blank passphrase)
    cd ~/.ssh
    cp id_rsa.pub authorized_keys
    chmod 600 authorized_keys

##### Configure sudo and ssh

Modify the `/etc/sudoers.tmp` file to add/uncomment following lines: 

    sudo visudo      (to open the file)
    remove `Defaults requiretty` (if this line exists; removes restriction that all ssh sessions must require a tty instance)
    add `Defaults !authenticate`
    add `osboxes ALL=(ALL) NOPASSWD: ALL` (user osboxes has root privileges and does not need to login)

Check that you can ssh and sudo locally to your VM - the following commands should work:

    ssh osboxes@localhost
    sudo ifconfig
    exit

#### Download the automated test script

This tutorial uses scale-test, an automated test script that install and configures all software needed to run a test IPOP network of a few nodes.

    cd
    git clone https://github.com/ssabogal/ipop-gvpn-scale-test.git

##### Setup the configuration

Now edit the scale.cfg file and configure it for your VM. 

    cd ipop-gvpn-scale-test
    vi scale/scale.cfg
    
    NODE      osboxes@IP1.IP2.IP3.IP4   - replace IP1.IP2.IP3.IP4 with your VM's eth0 address
    SERVER    osboxes@IP1.IP2.IP3.IP4
    FORWARDER osboxes@IP1.IP2.IP3.IP4
    SIZE      20

##### Run the bash script:

    bash scale/scale.bash

scale.bash has its own command prompt. Enter the following commands (not the comments) to prepare your environment:


    download      # retrieves the latest release of IPOP
    accept        # enter 'yes' if prompted
    install	  # install all dependencies
    init	  # initialize all Linux Containers (LXC) in the virtual machine
    source	  # copy configuration files to all LXCs

Now enter the following command to configure your IPOP network:

    config gvpn 2 3 8 10 60 30 180 60 128

The ```config``` command will configure the 20-node IPOP network with up to 2 successors, 3 chords, 8 on-demand links, and 10 in-bound links. Initializing links have a time-to-live of 60 seconds before they are trimmed; established links have a time-to-live of 30 seconds before they are trimmed; chords have a time-to-live of 180 seconds before they may be replaced; 
on-demand links have a time-to-live of 60 seconds before they undergoes a threshold test; and, on-demand links have a threshold of 128 transmitted bytes per second before they are trimmed. 

Please refer to the IPOP white paper for more information on these parameters. The syntax for the config command in scale-test is:

	config gvpn <num_successors> <num_chords> <num_on_demand> <num_inbound> 
                    <ttl_link_initial> <ttl_link_pulse> <ttl_chord> <ttl_on_demand> 
                    <threshold_on_demand>

#### Run IPOP

To run all 20 IPOP nodes in different containers, simply type the following command on the scale.bash prompt:

    run all

#### Using the visualizer:

In scale.bash:

    forward <forwarder port>
    visualize <forwarder port> gvpn

#### Misc

If you are using a different Ubuntu 15.04 image and cannot ssh to your VM, you may need to perform the following extra steps:

Modify the `/etc/ssh/sshd_config` file to add/uncomment the following lines: 

    change `PasswordAuthentiation yes` -> `PasswordAuthentiation no`
    uncomment `# AuthorizedKeysFile    %h/.ssh/authorized_keys`

Then:
    sudo systemctl restart sshd (restart ssh daemon)

#### References

[1] [IPOP](http://ipop-project.org/) 

[2] [IPOP GitHub](https://github.com/ipop-project) 

[3] [Scale-Test concept](https://github.com/ipop-project/ipop-project.github.io/wiki/Testing-Your-Build) 

[4] [More about scale-test](https://github.com/ipop-project/Release-Management/tree/master/Test/ipop-scale-test)
