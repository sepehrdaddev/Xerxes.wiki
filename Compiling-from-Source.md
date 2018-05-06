### For Compiling from source you have to follow a couple steps:

For compiling from source you have two options:
1. Use installer script bundled with Xerxes
2. Manual compiling

1. If you like to use Installer script all you need to do is to clone the repository and run:
`cd Xerxes && ./installer.py [options]`

in the options section you have multiple options:
1. install: for installation
2. compile: for compilation
3. docker: for docker image creation

2. If you like to manually compile the program first you need to install dependencies

for doing so you need to run:

`apt-get update && apt-get -y install build-essential cmake libssl-dev pkgconf # for debian based`

`yum -y install cmake openssl-devel pkgconf gcc-c++ # for redhat based`

after installing the dependencies you need to clone the repository and change directory to the repository's folder

then run:
`mkdir build && cd build && cmake .. && make && cd ..`

your Program is compiled and is located in build folder