## General
1. We created 2 example usecases as orientation.
    1. Transport for London: ```TfL_usecase_deployment``` branch.
    1. BoschTT IoT: ```Bosch_usecase_deployment``` branch.
1. Application configuration files are located under ```argos-deployment/config```

## Frontend
Inside the frontend configuration file (```frontend-config.js```) you can
* change the project title,
* adjust colors,
* customize texts and
* configure your statuses.

Do not:
* remove lines from the file
* change the values of ```useBackendMock```, ```backendRESTRoute``` or ```backendWebSocketURL```

## Backend, Unicorn, NGINX
In most of the cases you will not need to change anything inside
* ```argos-backend.properties```
* ```unicorn.properties```
* ```nginx.conf```
Everything should be preconfigured for you.