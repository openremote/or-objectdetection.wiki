# Single container containing all services
![image](https://user-images.githubusercontent.com/36260015/104001293-bac42a00-519f-11eb-8f35-3a581de47b2d.png)

In this architecture, all services are combined in a single docker container. The great thing about this architecture is that it is easy to use for the end user. The only thing that the user needs to do is deploy the container, and it will automatically set up all necessary parts to run the software. The downside of this architecture is the scalability. Because all services are in a single container, they cannot scale separately. This is not great for very large systems.


# RabbitMQ to backend
![image](https://user-images.githubusercontent.com/36260015/104001325-c3b4fb80-519f-11eb-9be9-2438336f1bf2.png)

In this variation, the message queue is only connected to the backend service and the YOLO algorithms, as seen in the diagram above. When an instance of the YOLO algorithm has parsed, a frame can push the data back into the message queue. This data can be picked up by the backend server whenever it is capable and passed to the frontend for the user to see it.


# Sequence Diagram
Below is a Sequence Diagram showing the basic working of all systems for the process of managing and displaying video feeds.

![image](https://user-images.githubusercontent.com/36260015/104001366-d4657180-519f-11eb-8ab0-f4ab984a9cf1.png)
