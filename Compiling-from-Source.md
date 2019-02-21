### For Compiling from source you have to follow a couple steps:

If you like to manually compile the program first you need to install dependencies

for doing so you need to run:

`apt-get update && apt-get -y install build-essential cmake libssl-dev pkgconf # for debian based`

`yum -y install cmake openssl-devel pkgconf gcc-c++ # for redhat based`

after installing the dependencies you need to clone the repository and change directory to the repository's folder

then run:
`mkdir build && cd build && cmake .. && make && cd bin`

your Program is compiled and is located in build/bin folder

### For Arch Linux users package build file is available just download PKGBUILD file and then run:
`makepkg -si`