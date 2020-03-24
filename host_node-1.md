**Préparation des volumes disques avec LVM**
 
`vgs`

`lvs`

` umount /dev/mapper/vg0-vmnol`

 `umount /vmimages`

 `lvresize -L -130G /dev/mapper/vg0-vmvol`

 `lvcreate -n vmiso -L 30g vg0`

 `lvcreate -n vmexpot -L 100g vg0`
 
**préparation des points de montage**

` mkdir /exports/`

 `mkdir /exports/data`

 `mkdir /exports/iso`

`mkdir /exports/export`

` systemctl start libvirtd`

 `systemctl enable libvirtd`

 `groupadd -g 36 kvm`

 `useradd -u 36 -g kvm  vdsm`

` chown -R 36:36 /exports/data`

 `chown -R 36:36 /exports/iso`

 `chown -R 36:36 /exports/export`

 `chmod 0755 /exports/data`

 `chmod 0755 /exports/iso`

 `chmod 0755 /exports/export`

**Autorisation SSH de host2 vers host1**

`cd .ssh`
 `vi authorized_keys`

 `cd /etc/ssh`
 `vi ssh_config`

 `systemctl restart sshd`

**Préparation du bridge**

` cd /etc/sysconfig/network-scripts/`

 `vi ifcfg-br0`
 `vi ifcfg-en01`

 `ifconfig`

**installation et démarrage NFS serveur**

` yum -y install nfs-utils nfs-utils-lib`

 `chkconfig nfs on`

 `service rpcbind start`

 `service nfs start`

**export des volumes**

 `vi /etc/exports`

 `exportfs -a`

 `service nfs restart`

 cd .ssh
 ls
 cd
 cd /exports/
 ls -all
 systemctl status nfs
 ls
 cd
 vi /etc/exports
 export
 exportfs -a
 vi /etc/exports.d/ovirt-engine-data-domain.exports
 exportfs -a
 wget https://resources.ovirt.org/pub/ovirt-4.3/src/ovirt-imageio-common/ovirt-imageio-common-1.5.3.2
 wget https://resources.ovirt.org/pub/ovirt-4.3/src/ovirt-imageio-common/ovirt-imageio-common-1.5.3.tar.gz
 gunzip ovirt-imageio-common-i.5.3.tat.gz
 ls
 gunzip ovirt-imageio-common-1.5.3.tar.gz
 tar -xvf ovirt-imageio-common-1.5.3.tar
 wget https://resources.ovirt.org/pub/ovirt-4.3/rpm/fc29/x86_64/ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 yum install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 yum install ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 yum install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 systemctl status vdsm.service
 service httpd status
  rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 wget https://cbs.centos.org/kojifiles/packages/python-webob/1.7.2/2.el7/noarch/python-webob-1.7.2-2.el7.noarch.rpm
 rpm -i python-webob-1.7.2-2.el7.noarch.rpm
 rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 rpm -e ovirt-imageio-common-1.6.3.el7.x86_64
 yum install ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 yum install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 m install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 rpm install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 ls
 rpm -i ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 rpm -i python-webob-1.7.2-2.el7.noarch.rpm
 rpm -i ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm
 ls
 rmp -i ovirt-imageio-common-1.5.3
 tar -xvf ovirt-imageio-common-1.5.3.tar
 yum install ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 wget https://resources.ovirt.org/pub/ovirt-4.3/rpm/el7/x86_64/ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 ls
 rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm
 exit
 systemctl status nfs
 systemctl status rpcbind
 cd /exports
 cd
 vi /etc/exports
 cd /exports/
 ls
 ls -all
 cd data
 ls
 cd
 exportfs -r
 service nfs reload
 systemctl status nfsd
 locate nfsd
 netstat -lntp
 locate iptables
 cat /etc/sysconfig/iptables-config
 firewall-cmd --zone=public --permanent
 firewall-cmd --permanent --add-service=nfs
 firewall-cmd --permanent --add-service=mountd
 firewall-cmd --permanent --add-service=rpc-bind
 firewall-cmd --reload
 df -h
 lvs
 cat /etc/mtab
 cat /etc/mtab | grep "data"
 vi /etc/exports
 cat /etc/exports.d/
 ls
 cd /etc/exports.d/
 ls
 vi ovirt-engine-data-domain.exports
 cd
 vi /etc/exports
 exportfs -r
 df -h
 vi /etc/exports
 exportfs -r
 commande agarcia@llr.in2p3.fr
 history | more
 history | mailx -s"commande oivrt" agarcia@llr.in2p3.fr
