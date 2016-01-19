Based on your overall deployment and configuration files, you are going to be able to work with OpenStack, CloudStack or Event based metering. All with an additional external meters, has to be configured via Dashboard's admin interface by following couple of steps:

So let's begin by login to cyclops-dashboard at <code>http://vm-ip:8080/dashboard/app</code>.

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/login.png "Use the correct credentials to login.")

Click on the <code>Cloud Services</code> tab

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/cloud-account.png "Click on the Cloud Services tab.")

Next click on the <code>OpenStack</code> button to associate a valid user account with the cyclops dashboard user. Press the green <code>Login</code> button to complete the association. In case of using CloudStack, do the same by clicking on CloudStack button.

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/openstack-account.png "Use the correct OpenStack credentials to attach.")

If you are not using OpenStack or CloudStack (where meters are pre-loaded automatically), specify external meters manually via <code>Meter Configuration</code> tab on the left. This would be relevant for Event based billing, or pushing PaaS or SaaS usage records via POST requests.

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/meters.png "Configure external meters one by one.")

Lets now go back to <code>Cloud Services</code> tab to associate a user for these external meters you have just added to cyclops dashboard.

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/external-user.png "Configure external user.")

Let's now configure the <code>Rates</code> for these external meters just added into cyclops. Click on the <code>Rate</code> tab under <code>RC Configuration</code>. From the <code>Rating Policy</code> selector on the top of the right panel, choose <code>Static Rating</code>. Then proceed to provide the desired rates for every external meter. DO NOT FORGET to hit <code>Save and switch to Static Rating</code> button at the end of this process.

![alt text](http://icclab.github.io/cyclops/assets/images/dashboard/rates.png "Configure MCN external meters rate.")