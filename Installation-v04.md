_Phpietadmin currently only supports lvm volumes as iscsi targets. If you want to use images or normal block devices, it probably won't work._

## Installation on Debian 7 "Wheezy" x64 or Debian 8 "Jessie" x64

## **Step 1** Download the code
```
apt-get -y install wget
cd /usr/share
wget https://github.com/MrCrankHank/phpietadmin/archive/v0.4.tar.gz
tar -xvf v0.4.tar.gz
mv phpietadmin-0.4 phpietadmin
rm v0.4.tar.gz
```