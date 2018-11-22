# ``composer install`` fails on MAC

* If you install Vagrant and Virtual Box on MAC the permissions given in the MAC filesystem are mapped into the virtual maschine for the  folder code provided by the environment provided on [GitHub](https://github.com/Digital-Media/fhooe-webdev/blob/master/Vagrantfile). 
* That can cause problem during ``composer install``
* After cloning with ``git clone ...`` 
* try ``sudo composer install``
* if even that does not help ``exit`` the vagrant shell
* You have to change permissions in the code-folder in a MAC-Terminal to map them into the image
* In MAC Terminal go to the installation path of your Vagrantfile
* ``cd code``
* ``sudo chmod 777 onlineshop``
* ``vagrant ssh``
* ``cd /var/www/html/code/onlineshop``
* ``sudo composer install``
* to fix the problem
