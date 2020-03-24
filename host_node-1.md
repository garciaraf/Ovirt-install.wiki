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

`firewall-cmd --zone=public --permanent`

 `firewall-cmd --permanent --add-service=nfs`

 `firewall-cmd --permanent --add-service=mountd`

 `firewall-cmd --permanent --add-service=rpc-bind`

 `firewall-cmd --reload`

**export des volumes**

 `vi /etc/exports`

 `exportfs -a`

 `service nfs restart`

**installation des packages supplémentaires**

` wget https://resources.ovirt.org/pub/ovirt-4.3/src/ovirt-imageio-common/ovirt-imageio-common-1.5.3.2`

 `wget https://resources.ovirt.org/pub/ovirt-4.3/src/ovirt-imageio-common/ovirt-imageio-common-1.5.3.tar.gz`

 `gunzip ovirt-imageio-common-1.5.3.tar.gz`

 `tar -xvf ovirt-imageio-common-1.5.3.tar`

 `wget https://resources.ovirt.org/pub/ovirt-4.3/rpm/fc29/x86_64/ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm`

 `wget https://cbs.centos.org/kojifiles/packages/python-webob/1.7.2/2.el7/noarch/python-webob-1.7.2-2.el7.noarch.rpm`

 `rpm -i python-webob-1.7.2-2.el7.noarch.rpm`

 `rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`

 `rpm -e ovirt-imageio-common-1.6.3.el7.x86_64`

 `yum install ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`

 `yum install ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm`

 `rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`
 
 `rpm -i ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm`

 `rpm -i python-webob-1.7.2-2.el7.noarch.rpm`

 `rpm -i ovirt-imageio-common-1.5.3-0.fc29.x86_64.rpm`

 `rmp -i ovirt-imageio-common-1.5.3`

 `tar -xvf ovirt-imageio-common-1.5.3.tar`

 `yum install ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`

 `wget https://resources.ovirt.org/pub/ovirt-4.3/rpm/el7/x86_64/ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`
 
 `rpm -i ovirt-imageio-common-1.5.3-0.el7.x86_64.rpm`


 
