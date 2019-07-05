# Optogenetic Puzzlebox System
Uses ROS to optogenetically stimulate flies whenever they perform a certain behavior. The system runs in parallel for a given number of arenas, each containing a single animal. An overhead camera monitors the location of each fly in real time, and classifies whether it is performing the specified behavior. An LED controller can turn on an optogenetic stimulus for each fly.

## Generate a Background Image
For effective machine vision, we produce a background image before each experiment. After loading flies, secure the chamber in the setup and launch this to start the background image generator. It will grab frames every so often and update the background image by saving the maximum pixel value at each point. Because the background is always lighter than the fly and the fly will move around the arena over time, this process will ultimately produce a background image of the arena.

## Find Arena Centers
To account for slight differences in how the chamber is affixed to the setup, we run this process to locate the center pixel of each arena. This is accomplished by thresholding the image and looking at the centroid of each arena.

## Run an Experiment

## Convert bagfile to HDF5