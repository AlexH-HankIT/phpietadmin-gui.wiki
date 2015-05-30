_Phpietadmin currently only supports lvm volumes as iscsi targets. If you want to use images or normal block devices, it probably won't work._

## Installation on Debian 7 "Wheezy" 64bit

## **Step 1** Download the code
```
apt-get -y install wget
cd /usr/share
wget https://github.com/MrCrankHank/phpietadmin/archive/v0.3.tar.gz
tar -xvf v0.3.tar.gz
mv phpietadmin-0.3 phpietadmin
rm v0.3.tar.gz
```

The following packages will be installed by the install.sh script:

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

## **Step 2** Execute the bash script
<pre>
cd /usr/share/phpietadmin/app/install
bash install.sh
</pre>

Insert a password for the user admin here.

After these steps you can browse to yourserverip/phpietadmin and you should see the phpietadmin login form.

After login, you should change the default iqn under Config/IET to your domain.

If you have problems or questions, please open an issue!