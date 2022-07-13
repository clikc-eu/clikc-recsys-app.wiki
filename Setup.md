### Pre-requisites

#### Necessary software
In order to run the project you must:

1. Install both Docker and Docker Compose.

#### Files to be added to the project
2. Own a TLS certificate. This must be composed of two files: a certificate file to be named 'dev_cert.pem' and the related key file to be named 'dev_key.pem'. These file are not included in the repository and you must get them in order to use them with the NGINX microservice.

3. Produce two configuration files in json format. Both files must be named 'configuration.json'.
 The first 'configuration.json' file will be used by the Model microservice and must have this structure:

 `{
    "access-token": "<insert-your-token>",
    "random_mode": false
}`

 For **"access-token"** you should replace <insert-your-token> with your own authentication token string.
 **"random_mode"** is a boolean field that can be used in order to enable random recommendations mode (if true).


