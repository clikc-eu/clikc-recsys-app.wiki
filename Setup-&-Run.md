### How to configure and execute the project

#### Basic steps
In order to run the project you must:

0. Clone this repository.

1. Install both Docker and Docker Compose.

2. Add configuration files and local dataset to the cloned project (see below sections).

3. Open the Terminal (or prompt) application and go to ~/clikc-recsys-app/

4. Start Docker, type _**"docker-compose up -d"**_ in the terminal and press enter.

5. Open your browser and go to https://localhost:8080/api/v1/recsys-interface/docs to access the documentation
and try out the functionalities of the recommender system.

#### Configuration files to be added to the project
- Get a TLS certificate. This must be composed of two files: a certificate file to be named 'dev_cert.pem' and the related key file to be named 'dev_key.pem'. These file are not included in the repository and you must get them in order to use them with the NGINX microservice.
Place these two files into this path: clikc-recsys-app/nginx-service/cert/. If 'cert' directory does not exist, just create it.

- Produce two configuration files in json format. Both files must be named 'configuration.json'.
 The first 'configuration.json' file will be used by the **Model microservice** and must have this structure:

 `{
    "access-token": "<insert-your-model-token>",
    "random_mode": false,
    "db": "<insert-your-db-name>",
    "user": "<insert-your-db-user>",
    "pw": "<insert-your-db-password>",
    "ip": "<insert-your-db-ip>",
    "port": "<insert-your-db-port>"
}`

 For **"access-token"** you should replace <insert-your-model-token> with your own authentication token string.
 **"random_mode"** is a boolean field that can be used in order to enable random recommendations mode (if true).

 Place this file into this path: clikc-recsys-app/model-service/

 The second 'configuration.json' file will be used by the **Backend Interface microservice** and must have this structure:

 `{
    "access-token": "<insert-your-backend-interface-token>",
    "model-token": "<insert-your-model-token>"
}`

 For **"model-token"** you should replace <insert-your-model-token> with the same authentication token string used for the previous 'configuration.json' file (the one used for the Model microservice).
 For **"access-token"** you should replace <insert-your-backend-interface-token> with your own authentication token string, possibly different from the previous one.

 Place this file into this path: clikc-recsys-app/recsys-interface-service/

#### Dataset to be used

##### Local Dataset (Users and Labour Market Learning Units)
The project currently runs by using a local dataset stored in a pickle file for users and Labour Market Learning Units. Anyway a human-readable version of data is always available in json format (in development phase).

The local dataset (pickle file) is built starting from one json file (for users) which is mandatory in order to make the project runnable:

1. In clikc-recsys-app/model-service/ create a folder and name it 'local_dataset'.
Here is where you will find the built local dataset.

2. Go to clikc-recsys-app/model-service/local_dataset/. Create a folder and name it 'base_data'.

3. Generate a 'users.json' (use this naming) json file and place it in clikc-recsys-app/model-service/local_dataset/base_data/.
This json file contains user data and must have the following structure:

`[{"id":1,"first_name":"Mario","last_name":"Rossi","username":"m_rossi_1","email":"mario_rossi@email.com","gender":"Male"}, {...}, ...]`

where "id" is an integer number (i.e. 1, 2, etc..) and other files are strings (these strings are not useful for the recommender).

##### Online Dataset (items)
4. Items (Learning Units) must be provided via an online Database (parameters inserted in the above part of this file)
Learning Units must be provided according to a DB table having a structure (schema) as described in the clikc-recsys-app/model-service/app/api/repository/learning_unit.py.

### Random mode (JUST IN CASE)
If necessary, the recommendation system can be started in "random" mode. This mode allows you to provide recommendations randomly. Here no trained model is used.
To do this you need to open the "configuration.json" file, in click-recsys-app/model-service, and set the "random_mode" field to "true". Then start (or re-start) the recommendation system as previously described.