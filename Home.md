#Install on Ubuntu 15.04

Clone repository

    git clone ...

Start cmake gui

    cmake-gui .

Leave build path and set

    CMAKE_INSTALL_PREFIX=/home/saalfeld/packages/vigra
    HDF5_CORE_LIBRARY=/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.so
    HDF5_HL_LIBRARY=/usr/lib/x86_64-linux-gnu/libhdf5_hl_cpp.so
    HDF5_INCLUDE_DIR=/usr/include/hdf5/serial/
    VIGRANUMPY_INSTALL_DIR=/home/saalfeld/packages/python2.7
    WITH_HDF5=true
    WITH_VIGRANUMPY=true

Then configure, generate Makefiles and

    make all install