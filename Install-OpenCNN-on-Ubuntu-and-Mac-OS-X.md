
## Introduction

OpenCNN depends on [protobuf][1] and [glog][2]. Before compiling OpenCNN, you have to
install these dependencies.

We assume that you have already installed a suitable C++ compiler and CMake.
Installation instructions on Ubuntu and Mac OS X are given in the following.

## Installation
### Install Dependencies on Ubuntu

```sh
sudo apt-get install libprotobuf-dev protobuf-compiler libgoogle-glog-dev
```

### Install Dependencies on Mac OS X
```sh
brew install glog
brew install protobuf
```

### Compile OpenCNN from source
```sh
git clone https://github.com/csukuangfj/OpenCNN.git
cd OpenCNN
mkdir build
cd build
cmake ..
make -j2
```

[2]: https://github.com/google/glog
[1]: https://developers.google.com/protocol-buffers/