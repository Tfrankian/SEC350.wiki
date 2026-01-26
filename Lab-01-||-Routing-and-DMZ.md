# VYOS
Valuable commands:

Configue-allows you to modify system settings

Commit- Pushes any changes you have made

Save-saves anything you've done

set interfaces ethernet ethx description X- writes the description for your set ethernet 

set interfaces ethernet ethX address IPADDRESS/MASK- how to setup ip for your set ethernet

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2- basically sets the default gateway for the router

set system name-server 10.0.17.2- configures the dns

set nat source rule 10 description "NAT FROM DMZ to WAN"- creates a descripton for the rule

set nat source rule 10 outbound-interface name eth0- means that the rule applies to traffic leaving through interface eth0

set nat source rule 10 translation address masquerade- Masquerade automatically uses whatever IP is assigned to eth0


***


# SYSLOG
On log01 you should add port 514 for both udp and tcp by running the commands firewall-cmd --add-port=514/tcp --permanent and firewall-cmd --add-port=514/udp --permanent. 

Then go into /etc/rsyslog.conf and make sure it looks like this:

<img width="501" height="178" alt="image" src="https://github.com/user-attachments/assets/02b87d1f-b527-405e-9e6e-47d5bdd4fabd" />

Run the command sudo ss -lntup | grep 514 to make sure it worked correctly
### 
On Web01 make a file called /etc/rsyslog.d/sec350.conf and make a line called user.notice @172.16.50.5


For Log01 and Web01 if syslog isnt installed you can use the command sudo yum install rsyslog