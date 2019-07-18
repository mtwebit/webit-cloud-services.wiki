## Select your target directory carefully.
Consider what services will be needed. They may require tens of gigabytes of free space (e.g. the Cloud Storage module).  

## You can easily remove or reinstall services.
Just remove the container using "docker rm ...". The Web proxy automatically reconfigures itself.  
No data will be lost as config and data files will not be removed (it is always a good idea to create backups though).  
If you wish to enable the service again run the deployment tool and install it.  
All configuration and data files are stored in your target directory and they'll be reused during subsequent installations. This includes files, LDAP users and databases as well.
