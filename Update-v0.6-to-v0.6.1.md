## Update v0.6 to v0.6.1 on Debian 8 "Jessie"

## Rename old installation
```
mv /usr/share/phpietadmin /usr/share/phpietadmin_v0.6
```

## Download phpietadmin
```
wget https://github.com/HankIT/phpietadmin-gui/archive/v0.6.1.tar.gz
tar -xvf v0.6.1.tar.gz
rm v0.6.1.tar.gz
mv phpietadmin-gui-0.6.1 /usr/share/phpietadmin
```
## Copy database from old installation
```
cp /usr/share/phpietadmin_v0.6/app/config.db /usr/share/phpietadmin/app/config.db
```

## Set permissions
```
chown -R www-data:www-data /usr/share/phpietadmin/app
chown -R www-data:www-data /usr/share/phpietadmin/public
```

## Add logrotation
```
cp /usr/share/phpietadmin/install/logrotate /etc/logrotate.d/phpietadmin
```