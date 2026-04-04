installing ad on windows


```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName “trevor.local”
$pw = Read-Host -Prompt 'Enter a Password' -AsSecureString 
New-ADUser -Name trevor.frankian-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members savannah.ciak-adm
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkId “172.16.150.0/24” -ReplicationScope “Domain”
Add-DnsServerPrimaryZone -NetworkId “172.16.200.0/28” -ReplicationScope “Domain”
```

# fw-mgmt rules

MGMT-to-LAN
```
set firewall ipv4 name MGMT-to-LAN rule 40 action accept
set firewall ipv4 name MGMT-to-LAN rule 40 description "ad service ports"
set firewall ipv4 name MGMT-to-LAN rule 40 destination port "53,88,135,139,389,445,686,464,636,3268,49152-65535"
set firewall ipv4 name MGMT-to-LAN rule 40 protocol tcp_udp

set firewall ipv4 name MGMT-to-LAN rule 41 action accept
set firewall ipv4 name MGMT-to-LAN rule 41 description "dns service ports"
set firewall ipv4 name MGMT-to-LAN rule 41 destination port "389,53,88,123,137,138,636"
set firewall ipv4 name MGMT-to-LAN rule 41 protocol udp
```

LAN-to-MGMT
```
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 description "allow ad service ports"
set firewall ipv4 name LAN-to-MGMT rule 40 destination port "53,88,135,139,389,445,686,464,636,3268,49152-65535"
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 41 action accept
set firewall ipv4 name LAN-to-MGMT rule 41 description "allow dns service ports"
set firewall ipv4 name LAN-to-MGMT rule 41 destination port "389,53,88,123,137,138,636"
set firewall ipv4 name LAN-to-MGMT rule 41 protocol udp
```