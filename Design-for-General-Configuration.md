Problem
======
Virt-who  general settings can only be written as environment vars to be set and  read during runtime of virt-who as a service in /etc/sysconfig/virt-who.
Some of these settings can also be set on the command line.
All  configuration for connecting to the various supported virt backends  (ESX, vCenter, HyperV, etc) is done in (one or many) configuration files  of the fomat specified in the seciton following this one


General Virt-who Configuration
========================

With this solution we would have virt-who config parser look for a special file at /etc/virt-who.conf
lines of setting=value would specify values to be used globally.
These  items can be settings such as reporter_id (a label for that particular  instance of virt-who, primarily used for debugging which virt-who  reported on which hypervisors etc) (A)
or
defaults for items that could be later overridden by configs for the backends (B).

Items of type (A):
-  Are values that can be accessed anywhere in the main virt-who object.  Preferably as attributes of the options attribute, or attributes of self.
- Are not used as part of the configuration of virt backends
    - Subsequently, they cannot be overridden by a config for a virt backend
- Are defined in the section [global]

Items of type (B):
-  Are essentially default values that will be applied individually to  each config object created as a result of the existance of a section  defined in /etc/virt-who.d/<CONF>.conf
- Using these sort of config options one could specify an owner for all configs that doesn't specify one.
- Are defined under the section [defaults] in /etc/virt-who.conf

Ways a setting / option can be set:
- command-line argument ('-i 60' for an interval of 60 seconds)
- environment variable
     - Can be set in any way including in /etc/sysconfig/virt-who (those in  this file are only used if virt-who is started as a service)
- in a config file of the format (C) (no general options can be defined here)

**Hierarchy** of methods of setting options (with regard to the same option):
For relevant fields, command line overrides environment variables.
Environment variables will override /etc/virt-who.d/*.conf.
./etc/virt-who.d/*.conf will override virt-who.conf (the new general configuration file)


Current Format for configuration of virt backends (C)
=======================================
cat /etc/virt-who.d/virt-who.conf  

[fake_localhost]  
type=fake  
file=/home/csnyder/Documents/report1.json  
is_hypervisor=True  
owner=admin  

[libvirt_localhost]  
type=libvirt  
owner=admin  

More generally  
[Name_of_config_for_backend]  
setting=value  


### Example of proposed /etc/virt-who.conf:

[global]
reporter_id=csnyder's_cool_virt-who_instance
interval=60

[default]
owner=admin
rhsm_username=admin
rhsm_password=admin


Changes to be made
===============
1) Implement the above hierarchy in VirtWho  
2) Make a more abstract config object  
3) Change our present 'config' object to be a subclass of the more abstract one  
4) Make our config file parser aware of /etc/virt-who.conf and how to parse it (set defaults for that config etc)  
5) document it (help, man page, ...)  