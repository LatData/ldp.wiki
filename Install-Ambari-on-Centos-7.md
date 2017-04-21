* Increase file descriptors number
`ulimit -n 10000`
* Create DamStream User
`adduser damstream`
* Set a Password
`passwd 1234`
* Give Sudo Permission
`gpasswd -a username wheel`
* Update The Repository
`sudo yum -y update`
* Disable SELinux and PackageKit and check the umask Value
`setenforce permissive`
* Edit the host file name
`vi /etc/hosts`
* Add a line for each host in your cluster. The line should consist of the IP address and the FQDN. For example:
`192.168.41.21 DSambari.novalocal hortonworks`
* Disable Firewall
`systemctl disable firewalld`
`service firewalld stop`
* Enable NTP on the Cluster and on the Browser Host
`sudo yum -y install ntp`
`systemctl enable ntpd`
`sudo systemctl start ntpd`
* Enable Transparent Hugepage Support
`echo never > /sys/kernel/mm/transparent_hugepage/enabled`
* Install wget
`sudo yum install -y wget`
* Get the latest repo address from https://ambari.apache.org/ and get it, i.e:
`sudo wget -nv http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.2.2.0/ambari.repo -O /etc/yum.repos.d/ambari.repo`
* Update repolist
`yum repolist`
* Start Ambari setup
`yum install ambari-server`
* Setup Ambari Server
`ambari-server setup`
* Create SSH Key
`ssh-keygen`
`cd home/damstream/.ssh`
`cat id_rsa.pub > authorized_keys`
`chmod 700 ~/.ssh`
`chmod 600 ~/.ssh/authorized_keys`
* Start the ambari server setup
`sudo ambari-server setup`
* Start the ambari server
`sudo ambari-server start`
* Follow next next next and use the SSH Key
