# Installation
SverigeLinux is aiming to be a complete deployment system for Linux servers and clients. It is based on Debian and the project Debian-LAN. The system consists of several pieces:
* Debian Wheezy
* FAI for remote installation of Debian, Ubuntu, Elementary OS
* OpenLDAP for directory services
* Kerberos
* FusionDirectory for user management etc.
* Bind for DNS
* isc-dhcp-server
* tftp-hpa for PXE-boot
* Dovecot for IMAP
* Roundcube for webmail
* ownCloud for cloud storage
* CUPS for printer management
* Munin and Icinga for monitoring

The goal is to have most configuration info in the LDAP directory, such as DHCP-leases, DNS-entries, user profiles and email addresses. We're not there yet though. Another goal of the project is to be able to install all these things with no or minimal interaction. We also have a rather lengthy roadmap.

**A note of caution: This system is by no means production ready!** As of now, it contains several ugly hacks.

## Install prerequisites
* The installation process requires an active DHCP-server to assign an IP address to communicate with the Internet.
* The ideal situation would be to do the testing of the system on a separate network hidden behind a router/firewall. 
* 20 Gbyte diskspace minimum recommended. The installed machine uses LVM and divides the disk into 5 volumes. 
* A free static IP address for the server to use.

## Virtual Machine
To install SverigeLinux in a virtual machine environment follow these steps.
### Download .iso-file
Grab an .iso of it here: https://www.dropbox.com/s/zdfar4lbrslfp3d/sverigelinux-0.0.5-prealpha.iso?dl=0
### Create virtual machine
VirtualBox, KVM, VMware, Proxmox or what ever you like. Create a virtual machine, mount the iso-file as a CD, and start the installation.
### Instructions
As of now, the instructions are partly in swedish. Hopefully you will be able to follow along anyhow. If not, the dialogs are as follows:

1. Standard install or Special. Choose Special to customize IP, domain etc. Use **space** to select.

1. Fixed IP address of the server to be used after the installation

1. Gateway to reach the internet

1. Subnet mask for the network

1. Domain name for the domain/LDAP/Kerberos etc. 

## After installation
1. Open your browser and go to [https://IP-address-of-server/](https://IP-address-of-server/) where the starting point of the system is. Add this IP address as DNS-server to the computer you are using. Expect a warning in your browser due to a self-signed certificate.

1. Log in via SSH using **root** and the password you supplied in the installation process.

1. For the built-in DHCP-server to function correctly during PXE-boot, all other DHCP-servers on the network must be turned off/deactivated. Otherwise the installation of clients will most probably fail. 

1. Edit /etc/dhcp/dhcpd.conf on the server and modify the MAC address entry on for example "workstation00" to fit your needs. To be really wild and crazy, rename "workstation00" to "elementary00". For my KVM network the MAC addresses follow the pattern 52:54:00:xx:xx:xx YMMV.

1. Restart the DHCP-service with `service isc-dhcp-server restart` to reload the config.

1. Create another virtual machine and set it to PXE-boot. Give the network adapter the MAC address from the above step

1. Power up the virtual machine and watch it be automatically installed.

1. Login to the newly installed machine with **sverigelinux** and the root password set in the server installation.

## Docs
Read [FAI documentation](http://fai-project.org/fai-guide/) to get a grip on remote installation with FAI.

Read [Debian-LAN wiki](https://wiki.debian.org/DebianLAN/)

## Notable places to start digging
`/srv/fai/config`

`/etc/dhcp/dhcpd.conf` 

`/srv/tftp/fai`