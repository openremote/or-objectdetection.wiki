# Research
For our project we wanted to examine whether a message queue implementation would be good enough for most hobby use cases which this project will most likely be used for, to determine this we tested whether or not RabbitMQ would be a limiting factor in passing frames to consumers from a published topic.

# Setup
This was tested on my personal pc
Ryzen 7 3700x
16GB DDR4 3200mhz
GTX 1080 8gb

# Test
The complete environment as is was run on my personal computer (all docker containers), after this i started a video detection queue as it would be run within the normal system, and monitored a local RabbitMQ instance to determine whether RabbitMQ would be a limiting factor, or my PC's capabilities would limit the messages send.


![RabbitMQ Chart](https://github.com/openremote/or-objectdetection/blob/develop/wiki/images/RabbitMQ/rabbitmq%20chart.PNG)
