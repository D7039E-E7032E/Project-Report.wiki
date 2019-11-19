For installing PCL follow [this link](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php)
Use version [1.8.1](https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.8.1)

**IMPORTANT** Change the same files as in [this](https://github.com/PointCloudLibrary/pcl/pull/2338) github merge in the PCL folder to fix issue with Boost 1.67

when following the guide to building and installing when asked to run `cmake ..` run instead `cmake .. -DFLANN_USE_STATIC=ON`
## Dependencies

[cmake 3.10](https://cmake.org/cmake/help/latest/release/3.10.html)

[pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/)

[PCAP 1.8.1](https://ubuntu.pkgs.org/18.04/ubuntu-main-amd64/libpcap-dev_1.8.1-6ubuntu1_amd64.deb.html)

[Eigen 3.3.4](http://eigen.tuxfamily.org/index.php?title=Main_Page)

[FLANN 1.9.1](https://github.com/mariusmuja/flann)

[VTK 7.1.1](https://vtk.org/download/)

[Boost version 1.67](https://www.boost.org/users/history/version_1_67_0.html).
Install boost by downloading and unzip version 1.67
Then enter the created directory and run `./bootstrap.sh` and then `sudo ./b2 install`

### How to install the dependencies (except Boost, cmake, pcap and pkg-config)
`tar xvzf [archive]`

`cd [source dir] && mkdir build && cd build`

`cmake ..`

`make -j2`

`sudo make -j2 install`
