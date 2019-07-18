After you clone the repo the toolkit and service install scripts are located under webit-cloud-services/.  
During the first deployment the installer creates a new directory tree (destination directory) with the following structure:  
* config/ - all global and service configuration files  
* config/site.conf - global configuration variables (used by all services)
* config/servicename.conf - service configuration (used by all instances)
* config/servicename/* - service configuration files (per instance)
* data/servicename - all data files for a given service (each instance has its own subdir)
* log/servicename - all log files for a given service (each instance has its own subdir)