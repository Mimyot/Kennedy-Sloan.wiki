### Web01 setup
    > Firstly change the network adapter to LAN, then power on, and run nmtui
        > set the ip to 10.0.5.200/24
        > set gateway.DNS, domain name.
    > Then we have to join it to the domain:
* [[Joining a Linux domain]]
    > Then in DNS add in Entries for ad01, web01, and fw01
### Setup web01-kennedy
* change the network adapter to LAN, then power on, and run nmtui
* set the ip to 10.0.5.200/24
* set gateway, DNS, domain name, and hostname

## Configure fw01's SNMP Service
    > On your workstation go pfsense the IP is 10.0.5.2 
    > Go to settings services and SMNP and enable it. Make sure the bind Interfaces is on LAN as shown here:
 ![image](https://user-images.githubusercontent.com/62860262/107240070-825e7880-69f7-11eb-9e07-e527f18ca2be.png)
   
    > Then hit restart in the top right.
## Configure nmon01
    > Change network adapter to LAN
    > nmtui, IP address 10.0.5.11/24, gateway, DNS, Domain name, and hostname
    > Add nmon01 to DNS on ad01
    > Add a sudo user:
        > useradd kennedy --> passwd password --> usermod -aG wheel kennedy
* [[Joining a linux domain]]
* [[Securing SSH]]
    > From mgmt01, either ssh or powershell into nmon01
        > sudo yum install net-snmp-utils
        > run snmpwalk -Os -c SYS265 -v2c fw01-kennedy system
* On wks01-kennedy go to pfsense (10.0.5.2)
* Go to settings services and SMNP and enable it
* Make sure the bind Interfaces is on LAN
* Hit restart in the top right.

## Setup nmon01
* change the network adapter to LAN, then power on, and run nmtui
* set the ip to 10.0.5.11/24
* set gateway, DNS, domain name, and hostname
* useradd kennedy --> passwd password --> usermod -aG wheel kennedy
* edit /etc/ssh/sshd_config to PermitRootLogin no

### Install SNMPD on web01
    > ssh or putty into web01 and run sudo yum install net-snmp-utils net-snmp
    > The default snmp config doesn't suit us.
        > Make a backup copy so run cp /etc/snmp/snmpd.conf /etc/snmp/snmpbackup.conf remove the original version
    > Now make a new file /etc/snmp/snmpd.conf and add these lines in:
 ![image](https://user-images.githubusercontent.com/62860262/107241852-6065f580-69f9-11eb-827c-11a2d6c3fddc.png)
* ssh into web01 and run sudo yum install net-snmp-utils net-snmp
* edit /etc/snmp/snmpd.conf to only these lines
![image](https://user-images.githubusercontent.com/62860262/107241852-6065f580-69f9-11eb-827c-11a2d6c3fddc.png)
* run systemctl enable snmpd.service and systemctl start snmpd.service
* firewall-cmd --add-port=161/udp --permanent

    > Then run systemctl enable snmpd.service and systemctl start snmpd.service
    > Allow port 161/Udp service through the firewall.
        > firewall-cmd --add-port=161/udp --permanent 
### Install SNMP Service on AD01
    > AD01 --> roles and features --> under features find SNMP service and install it
* AD01 --> roles and features --> under features find SNMP service and install it
### Install SNMP Tools on MGMT01
    > On MGMt01 add roles and features. Look into the features and find SNMP-tools under remote administration
* On MGMT01 add roles and features. Look into the features and find SNMP-tools under remote administration
## Enable Remote Management on AD01
    > Under AD01-kennedy server manager hit remote computer management.
    > It won't work! So right-click on ad01 and open PowerShell 
    > On Powershell try, Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True 
    > Back on MGMT01 try to right-click on AD01 again and select computer management. 
    > Go to services and applications --> services --> SNMP service
        > Go into the security tab:
![image](https://user-images.githubusercontent.com/62860262/107243230-cb63fc00-69fa-11eb-951e-a6414267409b.png)
     > Then restart the SNMP service on ad01
* right-click on ad01 and open PowerShell 
* enter: Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True 
* on MGMT01 try to right-click on AD01 again and select computer management
* Go to services and applications --> services --> SNMP service
* Go into the security tab and add accepted community name
* restart the SNMP service on ad01

### Query AD01 from nmon01 
    > snmpwalk -Os -c SYS265 -v2c ad01-kennedy | wc -1
    > snmpwalk -Os -c SYS265 -v2c ad01-kennedy system
* snmpwalk -Os -c SYS265 -v2c ad01-kennedy | wc -1
* snmpwalk -Os -c SYS265 -v2c ad01-kennedy system

### Capturing snmp Packets nmon01 --> web01
    > On web01-kennedy run:
        > sudo tcpdump -i ens192 port 161 -c10 -AAA
    > On nmon01 run:
        > snmpwalk -Os -c SYS265 -v2c web01-kennedy system
* On web01-kennedy run: sudo tcpdump -i ens192 port 161 -c10 -AAA
* On nmon01 run: snmpwalk -Os -c SYS265 -v2c web01-kennedy system

## Terms to Know
### SNMP service
* Simple Network Management Protocol, an application layer protocol
* SNMP talks to the network to find out information related to the network activity.
### TCP Dump
* A data-network packet analyzer computer program that runs under a command-line interface
* It allows TCP/IP and other packets to be transmitted or received over a network to which the computer is attached 
### Remote Event Log Management
* Installed on systems in which you can then see basic logs from one system to another
* Creates a centralized location to show logs