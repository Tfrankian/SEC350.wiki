### <img width="864" height="490" alt="{E38ACBE0-9761-4A24-B198-92BEF17AF5C8}" src="https://github.com/user-attachments/assets/ebee610e-156a-4733-ac5b-d3ea2a598845" />
### 

### 
**rw01 time settings**
-

make sure in /etc/rsyslog.conf #$ActionFileDefaultTemplate is commented out

### 
**web01 time settings**
-


make sure in /etc/rsyslog.conf the line that starts with #module(load="builtin:omfile" is commented out

### 
**log01 time settings**
-

make sure in /etc/rsyslog.conf the line #$ActionFileDefaultTemplate RSYSLOG should be commented out

# 
how to change a password - passwd
-
# 
how to use ssh keybased authentication
-
use ssh-keygen

ssh-copy-id name@ip


