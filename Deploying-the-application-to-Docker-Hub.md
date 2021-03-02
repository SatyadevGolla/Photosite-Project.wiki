> Docker allows you to package up an application or service with all of its dependencies into a standardized unit which is called a Docker image.
> Once the Docker is installed and running successfully in your machine, Create a docker file.
Please follow the following steps to push an image to Docker Hub:

URL: https://www.youtube.com/watch?v=ObMNQ9Li2yA (from 08:31)

### Build a tag:
1. docker build -t satyadevgolla/photosite:2.0 .
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Build%20Tag.png)

### Run:
2. docker run satyadevgolla/photosite:2.0
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Run.png)

### Push to Docker-Hub:
3. docker push satyadevgolla/photosite:2.0
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Push.png)

### Build and run the image:

docker-compose build
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Compose%20Build.png) 

docker-compose run web rails db:create db:migrate
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Create%20Migrate.png)

docker-compose up
![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/Docker/Docker%20Compose%20Up.png)




