Tested on Ubuntu 14.04

These instructions are derived from following links:

* [https://webrtc.org/native-code/development/](https://webrtc.org/native-code/development/)
* [https://webrtc.org/native-code/development/prerequisite-sw/](https://webrtc.org/native-code/development/prerequisite-sw/)
* [http://dev.chromium.org/developers/how-tos/install-depot-tools](http://dev.chromium.org/developers/how-tos/install-depot-tools)
* [https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md)

## Download dependencies
1.  Install dependencies

  ```bash
  sudo apt-get update
  sudo apt-get install default-jdk pkg-config git subversion make gcc g++ python
  sudo apt-get install libexpat1-dev libgtk2.0-dev libnss3-dev libssl-dev 
  ```

2.  Install the Chromium depot tolls

  _Before fetch depot_tools, confirm git is installed. git 2.2.1+ recommended._

  First, get the repository of WebRTC:
  
  ```bash
  git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
  ```
  Then, add depot_tolls to your PATH:

  ```bash
  export PATH=`pwd`/depot_tools:"$PATH"
  ```

## Download the source code
1.  Create a working directory, enter it, and run fetch webrtc:

  ```bash
  mkdir webrtc-checkout
  cd webrtc-checkout
  fetch --nohooks webrtc
  ```

2.  Optionally you can choose the stable release rather than the most recent release by enter:
  ```bash
  cd src
  git branch -r
  git checkout <branch_name>
  ```
3.  Download the code
  ```bash
  gclient sync
  ```

  **Note:** _The dowload will take a long time because it downloads the whole Chromium repository and dependencies, which are several gigabytes. Do not interrupt this step or you may need to start all over agan (a new gclient sync may be enough, but you might also need to start over cleanly)._

4.  Run dependencies installation script:
  ```bash
  ./build/install-build-deps.sh
  ```

## Building WebRTC library
1.  After downloading the code, you can start building the WebRTC library(standing in `src/`).

  Compile with:

  Debug:
  ```bash
  ninja -C out/Debug
  ```
  Release:
  ```bash
  ninja -C out/Release
  ```

2.  Extract the static library from out/Debug and out/Release. Currently the libraries we need are:
  
  ```bash
  libboringssl.a libboringssl_asm.a libfield_trial_default.a libjsoncpp.a 

  librtc_base.a librtc_base_approved.a librtc_p2p.a librtc_xmllite.a 

  librtc_xmpp.a
  ```

## Building ipop-tincan for Linux

1.  Copy static libraries extracted in previous step to `lib` directory of ipop-tincan repository.
2.  Build ipop-tincan by entering:

  ```bash
  make
  ```
3.  Then you can get the executable file called `ipop-tincan` in the root directory of the repository.