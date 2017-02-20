## Download Dependencies

1. Install Dependencies

 a. For Ubuntu

      sudo apt-get update
      sudo apt-get install git make gcc g++ python devtools
      sudo apt-get install libexpat1-dev 

 b. For CentOS

      yum install centos-release-scl-rh
      yum install devtoolset-3-gcc devtoolset-3-gcc-c++
      scl enable devtoolset-3 bash
      yum install expat-devel

## Download Source Code
      
      git clone https://github.com/ipop-project/ipop-tincan.git