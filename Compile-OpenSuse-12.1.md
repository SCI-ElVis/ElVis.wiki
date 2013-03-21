OpenSUSE 12.1 is not as forgiving as other operating systems when it comes to compiling and running ElVis.  The following steps describe how to setup OpenSUSE 12.1.

## NVIDIA driver
The graphics driver that is shipped with OpenSUSE is not capable of running ElVis.  To run ElVis, you will need to obtain and install the driver from NVIDIA.

### Pre-requisites
Gcc is required to compile the driver/kernel integration (as well as to compile ElVis).  gcc 4.6 that is available through the package manager can be used to compile ElVis.  This is true even though this compiler is not on the list of officially supported compilers for OptiX.

![gcc](http://www.cs.utah.edu/~bnelson/ElVis/gcc.png)

You will need to also install the kernel development package (kernel-devel).  You may also need to install the kernel sources (kernel-source).  

![kernel](http://www.cs.utah.edu/~bnelson/ElVis/kernel.png)

### Installing the driver
Download the driver from http://www.nvidia.com/object/linux-display-amd64-310.40-driver.html.  Then, in a command shell, do the following:

> su
> <root password>
> init 3

This should break you out of your desktop and display a command prompt.  You may need to login as root again.

Next, go to the directory with the driver and execute the installer.

> cd Downloads

> ./NVIDIA-Linux-x86_64-310.40.run

This may prompt you about disabling the Nouveau kernel driver by allowing the installer to change some settings in a modprobe directory.  Allow the installer to do this and reboot.  Then restart the installer.

When prompted, allow the installer to update your X settings automatically.

When the installer is completed, you may return to your desktop with the command

> init 5

## Other required software
You will need Qt and cmake as well.  These can be installed with the package manager.
> sudo zypper install cmake-gui

> sudo zypper install libqt4-devel

## OptiX and Cuda
You will need OptiX 2.5.1 and Cuda 4.2.  OptiX 3.0 has not been successfully used in OpenSUSE.  Cuda 5 has also not been successful on OpenSUSE.

When downloading Cuda, select the OpenSUSE 11.2 installer package.  You will also need to install the cuda SDK.

When you are done installing the software, update your PATH variable in your login script.  My .bashrc file looks like this:

`export PATH=$PATH:/usr/local/cuda-5.0/bin`

You will also need to modify /etc/ld.so.conf to update how OpenSUSE finds shared libraries.  Mine looks like this:

    /usr/local/lib64
    /usr/local/lib
    include /etc/ld.so.conf.d/*.conf
    /usr/local/cuda/lib64
    /usr/local/cuda/lib
    /home/bnelson/dev/ElVis/master/build/dist/bin
    /home/bnelson/NVIDIA-OptiX-SDK-2.5.1-linux64/lib64`

## Compiling ElVis
First, clone ElVis from GitHub:

> bnelson@linux-7lik:~/dev/ElVis/master> git clone https://github.com/hotblack17/ElVis.git src

Next, run cmake.  You will need to specify the location of OptiX in OptiX_INSTALL_DIR, and the location of the Cuda SDK in CUDA_SDK_ROOT_DIR.

![cmake](http://www.cs.utah.edu/~bnelson/ElVis/cmake.png)

After generating, build and install ElVis with 

> make install
