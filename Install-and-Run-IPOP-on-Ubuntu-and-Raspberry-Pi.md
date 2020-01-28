# Install and Run IPOP on Ubuntu and Raspberry Pi

|  | Description |
|---|---|
| **Tested on** | Ubuntu 16.04 and 18.04 x64<br />Raspbian Buster on Raspberry Pi 3 and 4<br />Raspbian Buster on Raspberry Pi Zero |
| **Time** | ~ 5 Minutes |
| **Question(s)** | - How to install IPOP?<br /> - How to run IPOP?<br /> - How to remove IPOP? |
| **Objective(s)**| - Install IPOP<br /> - Run IPOP<br /> - Stop IPOP<br /> - Remove IPOP |

## Get IPOP deb Package
Download the latest release of IPOP VPN from [GitHub](https://github.com/ipop-project/Downloads/releases).

## Install IPOP deb Package
To install IPOP invoke `sudo apt install -y <path/to>/ipop-vpn_*.deb`. On Desktop Environments, you can install the deb package by double click.

## Edit IPOP Configuration File
After installation but before starting IPOP, complete `/etc/opt/ipop-vpn/config.json` by adding the XMPP credentials, setting the IP address, and applying other configurations as needed.  

## Run IPOP Service
Then start IPOP using `sudo systemctl start ipop`.  
Additionally, use `systemctl` to `start`/`stop`/`restart`/`status` `ipop`.

## Dependencies
The installer has dependencies on, and will install `python3.6`, `python3.6-dev`,  `python3-pip`, `iproute2`, `bridge-utils`. They will be automatically installed.

## Start on Boot
IPOP is configured to be started automatically on boot. You can disable it using `sudo systemctl disable ipop`.

## Related Files and Directories
By default, the following files and directories are created:
1. `/opt/ipop-vpn/ipop-tincan`
2. `/opt/ipop-vpn/controller/`
3. `/etc/opt/ipop-vpn/config.json`
4. `/etc/systemd/system`
5. `/var/logs/ipop-vpn/tincan_log`
6. `/var/logs/ipop-vpn/ctrl.log`

## Remove IPOP
You can remove IPOP running `sudo apt remove -y ipop-vpn`.