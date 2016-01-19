### Prerequisites
In order to log in to Dashboard, you need to make sure SQLite database and Gatekeeper have been properly configured. If you are unsure how to do it, please consult the main [installation guide](https://github.com/icclab/cyclops-support). Please pay attention to Gatekeeper's configuration file, and use the same credentials when setting up Dashboard.

### Default account
Based on <code>DASHBOARD_ADMIN</code> configuration attribute an admin account will be created, which you can use to log in with. With this account you can also grant admin rights to other user accounts, all via Dashboard's User management tab.

### Web UI
Dashboard can now be accessed at <code>http://vm-ip:8080/dashboard/app</code>. Use the <code>DASHBOARD_ADMIN</code> and <code>DASHBOARD_PASSWORD</code> values you supplied in the previous steps to login.