The deployment tool also looks for service files in any subdirectory of its working directory.

The best way to create a new service is to copy an existing one (e.g. the hello-world service).  
Then edit setup.sh and ...  
* change the service title and description
* specify the Docker image (our create your by creating a Dockerfile)
* review what kind of configuration is needed for the service
* test your service by installing it using the deployment tool

Multi-instance services
The framework allows singleton and multi-instance services.  
If you would like to allow multiple service instances to run at the same time (like separate database or Web servers), use the "service_setup_instance" method to configure the instance.  
This kind of services have their config and user data stored in separate subdirectories. (You don't have to worry about this, the framework handles them automatically.)

## Sharing folders between services
Symbolic links may not work. You have to bind mount directories. E.g.:
```sh
cd $servicedatadir
mount -o bind other_dir local_dir
```