FROM osrf/ros:humble-desktop-full

RUN apt-get update && apt-get install -y \
    ros-humble-gazebo-ros \
    ros-humble-turtlebot3 \
    ros-humble-turtlebot3-simulations \
    ros-humble-nav2-bringup \
    && rm -rf /var/lib/apt/lists/*

ENV TURTLEBOT3_MODEL=burger

WORKDIR /ws

RUN echo "source /opt/ros/humble/setup.bash >> /root/.bashrc"