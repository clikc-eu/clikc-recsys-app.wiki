These are the REST APIs available for the project.

### Backend Interface microservice endpoints (MUST USE THESE)
- Go to https://localhost:8080/api/v1/recsys-interface/docs (GET) to get the documentation about.
- Go to https://localhost:8080/api/v1/recsys-interface/status (GET) to get service status.
- Go to https://localhost:8080/api/v1/recsys-interface/train (POST) to manually train the model of Model Service.
- Go to https://localhost:8080/api/v1/recsys-interface/recommendations/user/{user_id} (GET) to get recommendations for a given user via its id.

### Model microservice Endpoints (used INTERNALLY by Backend Interface microservice to communicate with Model microservice)
- http://localhost:8080/api/v1/model/docs (GET).
- http://localhost:8080/api/v1/model/status (GET).
- http://localhost:8080/api/v1/model/train (POST).
- http://localhost:8080/api/v1/model/recommendations/user/{user_id} (GET).