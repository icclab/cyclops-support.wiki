# Communication Flow beween Dashboard and Microservice

The communication flow between the dashboard and microservices begins with the user logging into the dashboard. The user submits his credentials to the dashboard. (It is highly recommended to use SSL-protected connections to protect the user's password)

![](https://github.com/icclab/cyclops-support/blob/master/dashboard/doc/images/dashboard_udr.jpg)

In step 2, the dashboard uses the credentials to request an access token from OpenAM, which will be returned if the credentials are valid (step 3). Using this access token, the dashboard can then request data from the UDR microservice, as seen in step 4. 

Before the UDR service returns any data, it needs to make sure that the user is authorised to make requests and access the requested data. To do this, it has to first validate the token with OpenAM (step 5 + 6). OpenAM answers with the token validity. Only if the token is valid will the UDR microservice send back the data to the dashboard.