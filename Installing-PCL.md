For installing PCL follow [this link](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php)
Use version [1.8.1](https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.8.1)

**IMPORTANT** Change the same files as in [this](https://github.com/PointCloudLibrary/pcl/pull/2338) github merge in the PCL folder to fix issue with Boost 1.67
### Dependencies
[Boost version 1.67](https://www.boost.org/users/history/version_1_67_0.html).
Install boost by downloading and unzipping version 1.67
Then enter the unzipped directory and run `./bootstrap.sh` and then `sudo ./b2 install`

[cmake 3.10](https://cmake.org/cmake/help/latest/release/3.10.html)

[VTK 7.1.1](https://vtk.org/download/)

[Eigen 3.3.4](http://eigen.tuxfamily.org/index.php?title=Main_Page)

[FLANN 1.9.1](https://github.com/mariusmuja/flann)

