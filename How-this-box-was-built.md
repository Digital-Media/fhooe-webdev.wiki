# How this box was built

* ``vagrant up`` with [fhooe-webdev-base](https://github.com/Digital-Media/hgb-phpdev/tree/master/hgb-phpdev-base)
* connect via ``vagrant ssh``
* In ssh-Terminal: ``sudo dpkg-reconfigure keyboard-configuration``
* In ssh-Terminal: Follow the instructions to switch keyboard layout to german
* Install databases for Exercises of [OnlineShop](https://github.com/Digital-Media/onlineshop) 
  * for [MariaDB](https://github.com/Digital-Media/onlineshop/blob/master/src/onlineshop.sql) 
  * and [ElasticSearch](https://github.com/Digital-Media/onlineshop/blob/master/src/ESCreateIndex.sh)
* In ssh-Terminal: ``mysql -uonlineshop -pgeheim < onlineshop.sql``
* In ssh-Terminal: ``startES.sh``
* In ssh-Terminal: ``./ESCreateIndex.sh``
* In ssh-Terminal: ``history -c && history -w``
* ``exit``
* In Powershell: ``vagrant halt``
* In Powershell: ``vagrant package --output fhooe-webdev.box``
* Upload the box to [vagrantcloud](https://app.vagrantup.com/fhooe/boxes/hgb-phpdev)


