
# px4-docker (WIP)

A Docker container for running SITL (Software in the loop) testing of PX4-based drones. 

This container wraps PX4 in a test harness which adds a number of advanced features, including environment-variable based configuration and improved logging.

> Note: The use case at Zydro Marine for this container is to test integrations _against_ PX4/Mavlink (eg. our autonomy and C2 software).
> Because of this, we've made architectural decisions that probably won't generalize to your project - use at your own risk!
