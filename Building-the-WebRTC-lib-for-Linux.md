Tested on Ubuntu 14.04

These instructions are derived from following links:

* [https://webrtc.org/native-code/development/](https://webrtc.org/native-code/development/)
* [https://webrtc.org/native-code/development/prerequisite-sw/](https://webrtc.org/native-code/development/prerequisite-sw/)
* [http://dev.chromium.org/developers/how-tos/install-depot-tools](http://dev.chromium.org/developers/how-tos/install-depot-tools)
* [https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md)

## Download dependencies
1.  Install dependencies

  ```bash
  sudo apt-get -y update
  sudo apt-get install -y software-properties-common git make libssl-dev make g++-4.9
  sudo rm /usr/bin/g++
  sudo ln -s /usr/bin/g++-4.9 /usr/bin/g++ 
  ```

2.  Install the Chromium depot tools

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
  git checkout branch-heads/57
  ```
3.  Download the code
  ```bash
  gclient sync
  ```

  **Note:** _The download will take a while, but it no longer downloads the Chromium repository after branch-head/57. Do not interrupt this step or you may need to start all over again (a new gclient sync may be enough, but you might also need wipe your webrtc_checkout\src folder and start over)._


## Update your checkout
To update an existing checkout, you can run
```
git rebase-update
gclient sync
```
The first command updates the primary Chromium source repository and rebases any of your local branches on top of tip-of-tree (aka the Git branch origin/master). If you don't want to use this script, you can also just use git pull or other common Git commands to update the repo.

The second command syncs the subrepositories to the appropriate versions and re-runs the hooks as needed.

## Building WebRTC library
1.  After downloading the code, you can start building the WebRTC library(standing in `src/`).

  Compile with:

  The default configuration is for a 64-bit debug build:
  ```bash
  gn gen out/Debug_x64 "--args=use_rtti=true"
  ninja -C out/Debug_x64 rtc_base
  ninja -C out/Debug_x64 p2p
  ninja -C out/Debug_x64 field_trial_default
  ninja -C out/Debug_x64 protobuf_full
  ```  
  To create a 64-bit release build you must edit the GN args and set is_debug = true
  ```bash
  gn gen out/Release_x64 "--args=is_debug = false use_rtti=true"
  ninja -C out/Release_x64 rtc_base
  ninja -C out/Release_x64 p2p
  ninja -C out/Release_x64 field_trial_default
  ninja -C out/Release_x64 protobuf_full
  ```

## Extract the static libraries 

Currently the libraries we need from out/Debug_x64 and out/Release_x64 are: 
  
  ```bash
cp ./out/Debug_x64/libboringssl.so ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/webrtc/system_wrappers/libfield_trial_default.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/webrtc/base/librtc_base.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/webrtc/base/librtc_base_approved.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/webrtc/p2p/librtc_p2p.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/third_party/protobuf/libprotobuf_full.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/third_party/jsoncpp/jsoncpp/json_reader.o ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/third_party/jsoncpp/jsoncpp/json_writer.o ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/Debug_x64/obj/third_party/jsoncpp/jsoncpp/json_value.o ../../ipop-project/Tincan/external/lib/debug_x64/linux/


cp ./out/Release_x64/obj/third_party/boringssl/libboringssl.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/webrtc/system_wrappers/libfield_trial_default.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/webrtc/base/librtc_base.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/webrtc/base/librtc_base_approved.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/webrtc/p2p/librtc_p2p.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/third_party/protobuf/libprotobuf_full.a ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/third_party/jsoncpp/jsoncpp/json_reader.o ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/third_party/jsoncpp/jsoncpp/json_writer.o ../../ipop-project/Tincan/external/lib/release_x64/linux/
cp ./out/Release_x64/obj/third_party/jsoncpp/jsoncpp/json_value.o ../../ipop-project/Tincan/external/lib/release_x64/linux/
  ```

