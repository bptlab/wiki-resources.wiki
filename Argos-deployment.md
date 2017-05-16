Prerequisites
1. Docker
1. 


Deployment

1. Clone the wiki-resources repository.

    ```git clone git@github.com:bptlab/wiki-resources.git```
1. Move into the argos-deployment directory.

    ```cd wiki-resources/argos-deployment```
1. Run docker compose.

    ```docker-compose run -e HOST=localhost:3001 -e MYSQL_ROOT_PASSWORD=toor```