_Phpietadmin currently only supports lvm volumes as iscsi targets. If you want to use images or normal block devices, it probably won't work._

## Installation on Debian 7 "Wheezy" 64bit

## **Step 1** Install the packages
<pre>
apt-get install -y git build-essential iscsitarget iscsitarget-dkms apache2 sudo libapache2-mod-php5 linux-headers-3.2.0-4-amd64
</pre>

* git: used to clone the phpietadmin repository
* iscsitarget: iet userland binarys
* iscsitarget-dkms: compiles the iet kernel modules
* apache2: webserver to deliver the content
* sudo: Some binarys get executed as root via sudo

If you experience the bug described here:
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=685422

You can fix this by, removing the iscsitarget-dkms package and manually cloning the iscsitarget svn repository.
<pre>
apt-get install subversion
svn co https://svn.code.sf.net/p/iscsitarget/code/
cd code/trunk; make; make install
</pre>

**Warning:** You have to build the iscsitarget modules again, if you upgrade your kernel!

## **Step 2** Enable the iscsitarget service
<pre>
sed -i 's/false/true/g' /etc/default/iscsitarget
</pre>

## **Step 3** Clone the git repository
```
cd /var/www
git clone https://github.com/MrCrankHank/phpietadmin.git
```
## **Step 4** Edit the config.php
<pre>
cd /var/www/phpietadmin
vi config.ini.php
</pre>

The paths to the binarys are appropriated for Debian 7. The only var you should change is the "$iqn".

## **Step 5** Permissions
### **Step 5.1** sudo
```
cat > /etc/sudoers.d/phpietadmin << "EOF"
            www-data ALL=NOPASSWD: /usr/sbin/service iscsitarget *, /sbin/vgs, /sbin/pvs, /sbin/lvs, /bin/lsblk -rn, /usr/sbin/ietadm --op *, /sbin/lvcreate, /sbin/lvremove -f *, /sbin/lvextend, /sbin/lvreduce
EOF
```

### **Step 5.2** Config files
Since the webserver user edits the files in /etc/iet change the permissions accordingly:
<pre>
chown -R root:www-data /etc/iet
chmod -R 770 /etc/iet
</pre>

Default, the iscsitarget daemon allows every initiator to connect to any target. Delete the "ALL ALL" rule to make your installation secure:
<pre>
sed -i '/ALL ALL/d' /etc/iet/initiators.allow
</pre>

## **Step 6** Apache2
### **Step 6.1** Virtual host
Enable the .htaccess
<pre>
sed -i 's/None/all/g' /etc/apache2/sites-enabled/000-default
</pre>

### **Step 6.2** Create a user
<pre>
htpasswd -c /etc/apache2/.htpasswd phpietadmin
</pre>

## **Step 7** Restart services
<pre>
service iscsitarget restart
service apache2 restart
</pre>
