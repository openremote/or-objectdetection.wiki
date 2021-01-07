# Overview
This project is used for video object detection for monitoring traffic. In the frontend we can configure the detection options what will be sent to the backend. The backend forwards it to the video object detection who does the actual detection.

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
