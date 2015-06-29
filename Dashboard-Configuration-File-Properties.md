**OPENAM_ADMIN_GROUP_NAME**  
The name of the OpenAM group that identifies dashboard administrators. Can be chosen freely, but must match the Group name later chosen in OpenAM (<a href="https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration#subjects">https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration#subjects</a>) (Default: CyclopsAdmin)

**OPENAM_ADMIN_USER_PATTERN**  
The pattern that is used by the dashboard to parse group members. Normally, the default configuration should be ready to use

**KEYSTONE_CYCLOPS_USERNAME** and **KEYSTONE_CYCLOPS_PASSWORD**  
The credentials for an Keystone ID (service or admin with access to all the tenants). This account needs to be set up manually before using the dashboard. The account is used to query the global meter list from OpenStack's Ceilometer service.

**KEYSTONE_CYCLOPS_DOMAIN**  
The Keystone "domain", should be set to _default_ for standard installations.

**OAUTH_CLIENT_NAME** and **OAUTH_CLIENT_PASS**  
The credentials for the OAuth application (the dashboard). These credentials can be chosen freely, but must match the settings later configured in OpenAM (<a href="https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration#agents">https://github.com/icclab/cyclops-support/wiki/OpenAM-Configuration#agents</a>).

**OAUTH_SCOPE**  
All the OAUTH scopes that the dashboard needs. The default list is sufficient for the current version of the dashboard

**OAUTH_TOKEN_URL** / **OAUTH_TOKEN_INFO_URL** / **OAUTH_USER_INFO_URL** / **OPENAM_LIST_USERS_URL** / **OPENAM_LIST_ADMINS_URL** / **OPENAM_LIST_USERINFO_URL** / **OPENAM_AUTH_URL** / **OPENAM_PROFILE_URL**  
The URLs to OpenAM's JSON endpoints. The base domain and port of the URL needs to be adjusted for your domain.

**UDR_USAGE_URL** / **UDR_METER_URL** / **RC_RATE_URL** / **RC_RATE_STATUS_URL** / **RC_CHARGE_URL** / **BILLING_INVOICE_URL**  
The URLs to the endpoints of the different <a href="http://icclab.github.io/cyclops">cyclops</a> microservices.

**KEYSTONE_TOKEN_URL**  
URL to OpenStack's Keystone service

**KEYSTONE_METERS_URL**  
URL to OpenStack's Ceilometer service

**ERROR_REPORTER_ENABLED** / **ERROR_REPORTER_HOST** / **ERROR_REPORTER_PORT** / **ERROR_REPORTER_VIRTUAL_HOST** / **ERROR_REPORTER_USERNAME** / **ERROR_REPORTER_PASSWORD**  
Credentials and settings for the error reporter. The reporter connects to a RabbitMQ instance, but can be disabled if not needed (using ERROR_REPORTER_ENABLED==false)


**BILLING_PDF_PATH** / **BILLING_DB_PATH**  
Path where the bill PDFs and SQLite database are stored. <u>This directory needs to exist and be writable by the Tomcat process</u>. Both paths can point to the same folder.