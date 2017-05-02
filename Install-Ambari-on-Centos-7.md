* Enable ntp: `yum install -y ntp`, 
Check ntp service: `systemctl is-enabled ntpd`, 
Set on-boot ntp service start: `systemctl enable ntpd`, 
Start ntp service: `systemctl start ntpd`
* Set PasswordLess ssh between nodes
`ssh-keygen`
Copy the SSH Public Key (id_rsa.pub) to the root account on your target hosts.
`.ssh/id_rsa`
`.ssh/id_rsa.pub`
Add the SSH Public Key to the authorized_keys file on your target hosts.
`cat id_rsa.pub >> authorized_keys`
Depending on your version of SSH, you may need to set permissions on the .ssh directory (to 700) and the authorized_keys file in that directory (to 600) on the target hosts.
`chmod 700 ~/.ssh`
`chmod 600 ~/.ssh/authorized_keys`
From the Ambari Server, make sure you can connect to each host in the cluster using SSH, without having to enter a password.
`ssh root@<remote.target.host>`
where <remote.target.host> has the value of each host name in your cluster.
If the following warning message displays during your first connection: Are you sure you want to continue connecting `(yes/no)? Enter Yes.`
* Increase file descriptors number
`ulimit -S 8192 && ulimit -n 32832`
* Update The Repository
`sudo yum -y update`
* Disable SELinux and PackageKit and check the umask Value
`setenforce 0`
* Change umask default value: `umask 0022 && echo umask 0022 >> /etc/profile`
* Edit the host file name
`vi /etc/hosts`
* Enable both forward and and reverse DNS: Add a line for each host in your cluster. The line should consist of the IP address and the FQDN. For example:
`192.168.41.21 bdsa.localhost.localdomain`,
Do not remove: `127.0.0.1 localhost.localdomain localhost \ ::1 localhost6.localdomain6 localhost6`
* Enable auto networking with hostname: `vi /etc/sysconfig/network`, Modify the HOSTNAME property to set the fully qualified domain name: `NETWORKING=yes \ HOSTNAME=<fully.qualified.domain.name>`
* Disable Firewall
`systemctl disable firewalld`
`service firewalld stop`
* Enable NTP on the Cluster and on the Browser Host
* Enable Transparent Hugepage Support
`echo never > /sys/kernel/mm/transparent_hugepage/enabled && echo never > /sys/kernel/mm/transparent_hugepage/defrag`
* Install wget
`sudo yum -y install scp curl unzip tar wget`
* Install jdk
`yum -y install java-1.8.0-openjdk.x86_64`
* Add max connections to tcp stack in /etc/sysctl.conf
`vm.swappiness=0`
* Disable swappiness in /etc/sysctl.conf
`vm.swappiness=0`
* Increase file-max and add it to /etc/sysctl.conf
`sysctl –w fs.file-max=6544018`
* Start the ambari server setup
`sudo ambari-server setup`
* Start the ambari server
`sudo ambari-server start`
* Follow next next next and use the SSH Key
