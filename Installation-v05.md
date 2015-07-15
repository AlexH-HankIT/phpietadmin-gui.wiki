_Phpietadmin currently only supports lvm volumes as iscsi targets. If you want to use images or normal block devices, it probably won't work._

## Installation on Debian 8 "Jessie" x64

## **Step 1** Download the code
```
apt-get -y install wget
cd /usr/share
wget https://github.com/MrCrankHank/phpietadmin/archive/v0.5.tar.gz
tar -xvf v0.5.tar.gz
mv phpietadmin-0.5 phpietadmin
rm v0.5.tar.gz
```


## **Step 2** Execute the bash script
The following packages will be installed by the install.sh script:

* git: used to clone the phpietadmin repository
* iscsitarget: iet userland binarys
* iscsitarget-dkms: compiles the iet kernel modules
* apache2: webserver to deliver the content
* sudo: Some binarys get executed as root via sudo

<pre>
cd /usr/share/phpietadmin/install # Please start the script only from this directory!
bash install.sh
</pre>