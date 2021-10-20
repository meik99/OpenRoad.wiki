# Welcome to the OpenRoad wiki!

This project is currently developed as part of a university course.
Therefore, pull requests cannot be accepted at the moment.
However, at the end of the course, this restriction will be lifted.

On this site, a number of different documentation documents will be made available.
The next section discusses the aim and roadmap of this project.
Further sections list the plant requirements and testing scenarios, and the concept and technical design fragments.
The last section then is an evaluation of this project.
Prototypes are made available through GitHub releases.

## Aim

The goal of this project is to create an open-sourced navigation app for motorcycles.
Closed-source examples include Riser and calimoto.
These examples are applications that work perfectly fine, yet the non-existence of a well made open-source app, with a similar feature-set, is bothersome.
Furthermore, the cost of premium features of these applications is considerable.
Therefore, this project aims to get as close to feature parity to these applications as possible, while being maintained as an open-source and free to use program.

## Roadmap

With the end of October 2021, the goal is to find a list of open source routing servers to use as a back-end for OpenRoad.
For example, the OSRM server appears as a good choice, which can be found here: [https://github.com/Project-OSRM/osrm-backend](https://github.com/Project-OSRM/osrm-backend).
Mid-November, all routing done by OpenRoad should be done using a self-hosted, forked version of the chosen back-end server.
With the end of November, routing should be possible using two options, with toll roads and without them. 
Navigation should also be improved by them, since, at the time of writing (2021-10-20), the position indicator jumps around considerably which makes navigation almost unusable. 
Furthermore, dynamic recalculation of the route should be possible by then.

In December, the ability to manually plan a trip with multiple points of interests should be possible.
It is also planned, that these trips can be saved for a later date.
Another feature that is planned for the end of December is to track a trip, so that it can be shared with others.

In January, a feature to generate a trip according to parameters, such as desired length and difficulty, will be implemented.
This leaves February for now, which is planned to be a buffer, if features take longer to implement than initially planned.
After February, this project will start accepting Pull Request as previously discussed.