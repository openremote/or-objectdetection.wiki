# High level overview
Below is a simple high level overview of all the components that make up the or-objectdetection, every piece will get a small summary to explain the function behind the container.

![image](https://raw.githubusercontent.com/openremote/or-objectdetection/develop/wiki/drawio/overview/overview.png)

# Front-end
In this architecture, all services are combined in a single docker container. The great thing about this architecture is that it is easy to use for the end user. The only thing that the user needs to do is deploy the container, and it will automatically set up all necessary parts to run the software. The downside of this architecture is the scalability. Because all services are in a single container, they cannot scale separately. This is not great for very large systems.

# Back-end
The back-end is responsible for storing all the data about video feeds (name, feed_url, etc), currently we support two types of feeds: youtube live feeds  and IP Cams.

# Object-Detection
The object detection container is responsible for, you guessed it, the object detection. The current iteration available in develop is a small worker which listens for start/stop signals and starts analysing a feed when a signal is received. This only works when one feed is run at a time. 

The video feed is pulled from the url using a python wrapper around LibVLC, which has support for most common input types, currently we support two types of feeds:
   - youtube live feeds
   - ip cams

We have worked on a proper async threadmanager which can spawn multiple async video feed analysis threads to process multiple feeds at once. However this requires a change to the way rabbitMQ handles messaging, so this is not implemented in the current iteration. However would be a welcome improvement