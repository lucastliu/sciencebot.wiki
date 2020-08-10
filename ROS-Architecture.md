# sciencebot Architecture

![architecture](https://github.com/lucastliu/sciencebot/blob/master/images/arch.png)

sciencebot was built using ROS2, which operates on a principle of decentralized nodes. Each node has a specific responsibility, and knows and acts only on its very limited domain. Information is shared through topics, which nodes can publish to (send data) or subscribe to (recieve data). Actions serve as  


We begin on the left, whereby our sensor information from the imu and the dwm are collected by their respective nodes. The information is published to a heading and xy topic, which the pose_fusion node collects, and republishes to a topic named "pose." Currently, this is merely a packaging of the prior information into one topic, but one could envision in a more advanced implementation that the pose_fusion could combine the individual sensor inputs to create more accurate or more probable localization information, perhaps using techniques such as Kalman Filtering or AMCL. 


The [ROS2 Tutorials](https://index.ros.org/doc/ros2/Tutorials/) are a good place to better understand ROS2 concepts.