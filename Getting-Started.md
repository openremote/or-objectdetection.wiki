# Overview
This project is used for video object detection for monitoring traffic. A frontend has been created where the configuration is used for object detection. The backend receives the data from the frontend and then forwards it to the object discovery.

The project is structured in two parts: 
* Frontend which is made in React. 
* Backend which is made in Python with the Flask framework.

## Project Installation

The project works with four docker containers:
1. Frontend Container
2. Backend Container
3. RabbitMQ Container
4. Object Detection Container

To run these containers you have to execute the following commands:

_**Make sure you have the last version of the repository and have installed Docker. In the root folder which is: `or-objectdetection`**_

1. In a terminal execute `docker-compose build`
2. Next execute `docker-compose up`
3. You are good to go!
