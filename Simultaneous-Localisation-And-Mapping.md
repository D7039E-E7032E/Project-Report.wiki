**Simultaneous Localisation And Mapping** also known as **SLAM** is the problem of constructing or updating a map while at the same time keeping track of where the agent is located. This may look like a chicken-and-egg problem but there are many algorithms solving this problem such as *Particle filter*, *Extended Kalman filter*, *Covariance Intersection* and *GraphSLAM*. **SLAM** algorithms are not picked for an exact result but for the available computational power of the agent. 

There are mainly two different types of maps used in **SLAM**, either Topological maps which mainly capture the connectivity of the surroundings instead of a geometrically accurate map. The other type is a Grid map which use arrays of square or hexagonal discretized cells of the topological world, and makes conclusions of whether a cell is occupied or not.




### Sources
C. Cadena et al., "Past, Present, and Future of Simultaneous Localization and Mapping: Toward the Robust-Perception Age," in IEEE Transactions on Robotics, vol. 32, no. 6, pp. 1309-1332, Dec. 2016. doi: 10.1109/TRO.2016.2624754,
URL: http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7747236&isnumber=7747233