# Clean reinstall if steps before didn't help

* Windows:
  * Delete ``C:\Users\<username>\.vagrant.d``
  * Delete ``C:\Users\<username>\.Virtualbox``
  * Delete the VM in ``C:\Users\<username>\VirtualBox VMs`` or use Virtual Box for this. Keep VMs you still need in this folder.
  * Delete ``<path-to>/hgb-phpdev-base/.vagrant``
  * ``vagrant up``
  
* MAC:
  * CMD - SHIFT shows hidden files and folders in finder
  * Delete ``/Users/\<username\>/.vagrant.d``
  * Delete ``/Users/\<username\>/Library/VirtualBox``
  * Delete the VM in ``/Users/\<username\>/VirtualBox VMs`` or use Virtual Box for this. Keep VMs you still need in this folder.
  * Delete ``<path-to>/hgb-phpdev-base/.vagrant``
  * ``vagrant up``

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
