## Description

This tutorial guides you through the deployment of an IPOP GroupVPN virtual network to provide you with a hands-on experience of the system's functionality and how to configure/run IPOP. It is pre-configured to work within a single Ubuntu 15.04 VMware/VirtualBox VM to make it easy for anyone to reproduce it on their own computers and test-drive IPOP for the first time. The tutorial deploys all services IPOP uses (XMPP, STUN, TURN), as well as 20 IPOP nodes on 20 LXC containers within the VM. 

## Usage

#### Preparing your virtual machine

You will need a 64-bit Ubuntu 15.04 VM to run this tutorial. It has been tested on [this osboxes.org VMware image](http://www.osboxes.org/ubuntu/#ubuntu-15_04-vmware)

##### Getting your virtual machine ready

You will need to install a few packages (note: if you use the osboxes.org VMware Ubuntu 15.04 image, the default root password is: osboxes.org )

    sudo apt-get update
    sudo apt-get install git
    sudo apt-get install openssh-server 
    sudo apt-get install python3-tk  
  
Now, you have to enable ssh on GuestVM, to do this follow the below steps  
  
`sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults`  
`sudo chmod a-w /etc/ssh/sshd_config.factory-defaults`  
   
If using Ubuntu 14.04  
    `sudo restart ssh`  
If using Ubuntu15.04 or higher  
   `sudo systemctl restart ssh`  
Logout and Login to the guest, find out the address on which guest is running-  
```bash
osboxes@osboxes:~$ ifconfig -a
eth0      Link encap:Ethernet  HWaddr 00:0c:29:a9:31:84  
          inet addr:172.16.215.129  Bcast:172.16.215.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fea9:3184/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:29546 errors:0 dropped:0 overruns:0 frame:0
          TX packets:13160 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:43722537 (43.7 MB)  TX bytes:835758 (835.7 KB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:485 errors:0 dropped:0 overruns:0 frame:0
          TX packets:485 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:55516 (55.5 KB)  TX bytes:55516 (55.5 KB)
```  
Now you should be able to ssh normally to the Guest from Host with the password of your Guest.  
```bash  
ssh osboxes@172.16.215.129
```  
 
##### Enable Public-key based ssh from host to guest (virtual machine)
Create a public/private key pair on the host machine and load it to Guest: 

    ssh-keygen -t rsa    (enter a blank passphrase)
    cat ~/.ssh/id_rsa.pub | ssh osboxes@172.16.215.129 "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"  
Now you should be able to ssh into the guest from host without needing to enter the password, also on your first ssh attempt, your OS will add "172.16.215.129" to list of known hosts.

##### Configure sudo on the Guest

On the Guest modify the `/etc/sudoers.tmp`: 

    sudo visudo      (to open the file)

Add the following lines (replace "osboxes" by the proper user name if you are using a different Ubuntu image)

    Defaults !authenticate
    osboxes ALL=(ALL) NOPASSWD: ALL

Remove the following line (if it exists):

    Defaults requiretty

Check that you can ssh and sudo locally to your VM - the following commands should work,type them in the guest:

    ssh osboxes@localhost
    sudo ifconfig
    exit

#### Download the automated test script on Host

This tutorial uses scale-test, an automated test script that install and configures all software needed to run a test IPOP network of a few nodes.

    cd
    git clone https://github.com/ssabogal/ipop-gvpn-scale-test.git

##### Setup the configuration

Now edit the scale.cfg file and configure it for your VM. 

*Note 1*: replace IP1.IP2.IP3.IP4 with your VM's eth0 address

*Note 2*: make sure you configure v16.01.1

    cd ipop-gvpn-scale-test
    vi scale/scale.cfg
    
    NODE      osboxes@IP1.IP2.IP3.IP4   # your eth0 IP address here
    SERVER    osboxes@IP1.IP2.IP3.IP4
    FORWARDER osboxes@IP1.IP2.IP3.IP4
    SIZE      20

    CONTROLLER v16.01.1   # make sure you have this version
    TINCAN     v16.01.1

##### Run the bash script:

    bash scale/scale.bash

The scale.bash script has its own command prompt. Enter the following commands (not the comments) to prepare your environment (it may take a while for each command to complete)


    download      # retrieves the latest release of IPOP
    accept        # enter 'yes' if prompted
    install	  # install all dependencies
    init	  # initialize all Linux Containers (LXC) in the virtual machine
    source	  # copy configuration files to all LXCs

Now enter the following command to configure your IPOP network:

    config gvpn 2 3 8 10 60 30 180 60 128

The ```config``` command will configure the 20-node IPOP network with up to 2 successors, 3 chords, 8 on-demand links, and 10 in-bound links. With this configuration, each node is expected to have at least 5 links (2+3), will initiate on-demand links based on virtual IP traffic to up to 8 other nodes, and will have a maximum of 23 (2+3+8+10) links. 

The remaining configuration deals with policy/trimming time-outs. Initializing links have a time-to-live of 60 seconds before they are trimmed; established links have a time-to-live of 30 seconds before they are trimmed; chords have a time-to-live of 180 seconds before they may be replaced; on-demand links have a time-to-live of 60 seconds before they undergoes a threshold test; and, on-demand links have a threshold of 128 transmitted bytes per second before they are trimmed. 

Note that these values are used as an example to illustrate the workings of IPOP for this tutorial - in a real deployment, you will want to customize these based on your target application/environment. Please refer to the IPOP white paper for more information on these parameters. The syntax for the config command in scale-test is:

	config gvpn <num_successors> <num_chords> <num_on_demand> <num_inbound> 
                    <ttl_link_initial> <ttl_link_pulse> <ttl_chord> <ttl_on_demand> 
                    <threshold_on_demand>

#### Run IPOP

To run all 20 IPOP nodes in different containers, simply type the following command in the scale.bash prompt:

    run all

#### Visualizing the IPOP topology

The scale-test script also has a topology visualizer that shows which nodes are online/offline, and their links to other nodes. This will give you a peek into how IPOP nodes self-organize into a structured P2P overlay topology:

In the scale.bash command prompt, use the following two commands to start the graphic visualizer (it will show in a separate window):

    forward 44444
    visualize 44444 gvpn


When you see a structured P2P topology formed with all the 20 nodes displayed as green circles, proceed to the next step

#### Check IPOP nodes within containers

There are 20 LXC containers running in your VM now, named node0 - node19. You can attach to the terminal of one of them; from a new terminal window:

    sudo lxc-attach --name node2

Check its IPOP virtual address:

    ifconfig ipop

Now ping other IPOP nodes, e.g. nodes 10 and 15. By default, in this tutorial, IPOP addresses are in the 172.31.0.xx address space, and the node number matches the last byte xx of the virtual IP address in the tap ipop device

    ping 172.31.0.10
    ping 172.31.0.15

#### Emulating faults, churn, and establishing on-demand links

You can kill and run individual IPOP nodes, and check how the topology reacts:

Open another terminal, and run scale.bash:

    bash scale/scale.bash
    accept
    kill 3 5
    (wait several seconds, and check that the nodes are red and disconnected in the visualizer)
    run 3 5
    (wait several seconds, and check that the nodes are green and reconnected in the visualizer)

To establish an on-demand link, check two nodes in the visualizer that do not have a direct link to each other. lxc-attach to one of them, and ping the other. You should see an on-demand link appear in the visualizer after a few seconds. The following color coding is used for links in the visualizer:

1. Yellow: successor link
2. White: Chord link
3. Orange: on-demand link

#### Reconfiguring an all-to-all topology 

Let's stop IPOP on all nodes, reconfigure the overlay, and restart with an all-to-all mesh topology:

Open another terminal, and run scale.bash:

    bash scale/scale.bash  
    accept
    kill all
    config gvpn 20 20 20 20 60 30 180 60 128
    run all

Wait until the visualizer stabilizes to show all the links in the new topology

#### Miscellaneous hints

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