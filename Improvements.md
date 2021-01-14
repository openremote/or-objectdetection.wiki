# Summary
Currently there are some parts of the application that could use improving, the ones we are aware of are as follows:
- RabbitMQ current implementation only supports one feed at a time, consider switching from queues to topics which split into queues based on identifiers.
- Object detection system is barebones, could be greatly improved with custom models and changes to the analysis code.
- Lines can be drawn on the front-end and are translated to the back-end, however line crossing detection code has not been written fully, furthermore the logic for other shapes (like rectangles for measuring density or count of detections within the rectangle) has not been written yet.
