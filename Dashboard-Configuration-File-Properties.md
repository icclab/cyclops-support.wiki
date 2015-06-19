**OPENAM_ADMIN_GROUP_NAME**  
The name of the OpenAM group that identifies dashboard administrators. Can be chosen freely, but must match the Group name later chosen in OpenAM (Default: CyclopsAdmin)
**OPENAM_ADMIN_USER_PATTERN**  
The pattern that is used by the dashboard to parse group members. Normally, the default configuration should be ready to use

**KEYSTONE_CYCLOPS_USERNAME** and **KEYSTONE_CYCLOPS_PASSWORD**  
The credentials for an OpenStack Admin User. This account needs to be set up manually before using the dashboard. The account is used to query the global meter list from ceilometer.

**KEYSTONE_CYCLOPS_DOMAIN**  
The Keystone "domain", should be set to _default_ for standard installations.

**OAUTH_CLIENT_NAME** and **OAUTH_CLIENT_PASS**  
The credentials for the OAuth application (the dashboard). These credentials can be chosen freely, but must match the settings later configured in OpenAM.

**OAUTH_SCOPE**  
All the OAUTH scopes that the dashboard needs. The default list is sufficient for the current version of the dashboard

**OAUTH_TOKEN_URL** / **OAUTH_TOKEN_INFO_URL** / **OAUTH_USER_INFO_URL** / **OPENAM_LIST_USERS_URL** / **OPENAM_LIST_ADMINS_URL** / **OPENAM_LIST_USERINFO_URL** / **OPENAM_AUTH_URL** / **OPENAM_PROFILE_URL**  
The URLs to OpenAM's JSON endpoints. The base domain and port of the URL needs to be adjusted for your domain.

UDR_USAGE_URL==http://127.0.0.1/udr/usage/users/
UDR_METER_URL==http://127.0.0.1/udr/meters
RC_RATE_URL==http://127.0.0.1/rc/rate
RC_RATE_STATUS_URL==http://127.0.0.1/rc/rate/status
RC_CHARGE_URL==http://127.0.0.1/rc/charge
BILLING_INVOICE_URL==http://127.0.0.1/billing/invoice
KEYSTONE_TOKEN_URL==http://127.0.0.1/v3/auth/tokens
KEYSTONE_METERS_URL==http://127.0.0.1.1/v2/meters
ERROR_REPORTER_ENABLED==false
ERROR_REPORTER_HOST==rabbitmq.example.com
ERROR_REPORTER_PORT==5672
ERROR_REPORTER_VIRTUAL_HOST==/
ERROR_REPORTER_USERNAME==username
ERROR_REPORTER_PASSWORD==password
BILLING_PDF_PATH==/path/to/bills
BILLING_DB_PATH==/path/to/bills