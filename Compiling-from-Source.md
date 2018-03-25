# Compiling from Source :

For Compiling from source you have to follow a couple steps:

### 1. Make your that you have the dependencies installed:

**Make sure that you have Clang or GNU C++ Compiler installed on your system, you can check that by running the following command in the terminal:**
* `g++ --version # for GNU C++ Compiler`
* `clang++ --version # for Clang Compiler`

**Make sure that you have make and cmake installed on your system, you can check that by running the following command in the terminal:**
* `make -v # for make`
* `cmake -version # for cmake`

**Make sure that you have libssl installed on your system, you can check that by running the following command in the terminal:**
* `ldconfig -p | grep libssl # if the output is nothing then you have to install it`

### 2. Download the Source file:
**You have two ways to do so:**
1. Download the compressed file from <a href="https://github.com/sepehrdaddev/Xerxes/archive/master.zip">Here</a> and then extract it.

2. Clone the repository by typing the following command in to the terminal (the following command requires git to be installed on your system)
`git clone https://github.com/sepehrdaddev/Xerxes.git`

### 3. Build
**For building the program you have many ways:**
1. You can use the install script in the source folder:\
all you have to do is to run the following command and it will build and install the program on your system:\
`cd <path of the source folder> && chmod +x installer.sh && ./installer.sh`

2. you can manually build it by typing the following commands in the terminal:\
`cd <path of the source folder> && mkdir build && cd build && cmake ../ && make && rm -rf CMakeCache.txt CMakeFiles cmake_install.cmake Makefile`
the executable will be located at: `<path of the source folder>/build`