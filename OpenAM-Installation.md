## Requirements
OpenAM relies on Cookies and therefore needs to be accessible by a domain name. An IP alone will not work.

## Installation
To install OpenAM, an installation distribution including a setup script can be downloaded (see below). Please note that the installation script is not fully automated yet. Some user input during installation is necessary. After the setup script is done, some further OpenAM configuration needs to be done by hand. In the future, the script is planned to be fully automatic.

Step-by-step installation:

1. Download the OpenAM distribution from [here](https://github.com/icclab/cyclops-support/tree/master/dashboard/installation)
1. Download the setup script from [here](https://github.com/icclab/cyclops-support/tree/master/dashboard/installation)
1. Copy the distribution and setup script into the same location
1. Make sure the hosts-file contains a route to localhost, otherwise OpenAM setup will fail
  1. execute `cat /etc/hosts | grep $HOSTNAME`
  1. it should output a line similar to `127.0.0.1 localhost myhostname`
  1. If it doesn't, run this as root: `echo "127.0.0.1 installscripttest" >> /etc/hosts` 
1. Run the installation script as root: `sudo ./install.sh`
1. Follow the script instructions
1. Wait for the setup to complete
1. Follow the [configuration guide](https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration) to finish setting up OpenAM