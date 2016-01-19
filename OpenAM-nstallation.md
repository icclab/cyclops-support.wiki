## Requirements
* OpenAM relies on Cookies and therefore needs to be accessible by a domain name. An IP alone will not work.
* OpenAM requires the following TCP ports: **1689**, **4444**, **50389**
* Tomcat requires the following TCP ports: **8080**, **8443**

## Installation

To install OpenAM, an installation distribution including a setup script can be downloaded (see below). Please note that the installation script is not fully automated yet. Some user input during installation is necessary. After the setup script is done, some further OpenAM configuration needs to be done by hand. In the future, the script is planned to be fully automatic.

**Note: If the installation of OpenAM or startup of Tomcat take extremely long, the problem might be that Tomcat is using /dev/random for random data. When there is not enough random data available, Tomcat will block. See [this blog post](http://www.leonli.co.uk/blog/739/tomcat-7-hangsfreezes-while-starting-in-ubuntu-14-04) for a possible workaround**

If you do not have a fully qualified domain name (FQDN), you can still install and test OpenAM and the Dashboard by adding a domain name in your hosts-File. This domain will only be valid locally on your machine, but is enough to test the installation.

### I don't have a domain for this installation

1. Add a local domain that points to localhost: `echo -e "127.0.0.1 cyclops.example.com" | sudo tee -a /etc/hosts` (in this example, the domain _cyclops.example.com_ will be added)
1. You now have a (local) domain and can continue with the following guide


### I already have a fully qualified domain

1. Check out this repository
1. Switch to the WEB-INF folder: `cd path/to/repository/dashboard/web/WEB-INF`
1. Open and edit the dashboard configuration file: `sudo nano configuration.txt`
    1. For a detailed description of the fields in the configuration file, see [this page](https://github.com/icclab/cyclops-support/wiki/Dashboard-Configuration-File-Properties)
1. Switch to the installation directory: `cd path/to/repository/dashboard/installation`
1. Make sure the hosts-file contains a route to localhost, otherwise OpenAM setup will fail
  1. execute `cat /etc/hosts | grep $HOSTNAME`
  1. it should output a line similar to `127.0.0.1 localhost myhostname`
  1. If it doesn't, run this as root: `echo -e "127.0.0.1 $(hostname)" | sudo tee -a /etc/hosts` 
1. Make the installation script executable: `sudo chmod +x install.sh`
1. Run the installation script as root: `sudo ./install.sh`
    1. **Note**: you have to choose different passwords for the users amAdmin and UrlAccessAgent, otherwise the installation will fail
1. Follow the script instructions
1. Wait for the setup to complete
1. Follow the [configuration guide](https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration) to finish setting up OpenAM