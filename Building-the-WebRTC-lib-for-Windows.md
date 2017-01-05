Tested on Windows 10 64bit

These instructions are derived from following links:

* [https://webrtc.org/native-code/development/](https://webrtc.org/native-code/development/)
* [https://webrtc.org/native-code/development/prerequisite-sw/](https://webrtc.org/native-code/development/prerequisite-sw/)
* [http://dev.chromium.org/developers/how-tos/install-depot-tools](http://dev.chromium.org/developers/how-tos/install-depot-tools)
* [https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md)

## Download dependencies
1.  Install dependencies

  Install Visual Studio 2015 Update 2 or later - Community Edition should work if its license is appropriate for you. Use the Custom Install option and select:

    * Visual C++, which will select three sub-categories including MFC
    * Universal Windows Apps Development Tools > Tools
    * Universal Windows Apps Development Tools > Windows 10 SDK (10.0.10586)

2.  Install the Chromium depot tolls

  1. Download [depot_tools.zip](https://storage.googleapis.com/chrome-infra/depot_tools.zip) and decompress it.
  2. Add depot_tools to the end of your PATH:
    * With Administrator access:

      * `Control Panel > System and Security > System > Advanced system settings`

      * Modify the PATH system variable to include depot_tools

    * Without Administrator access:

      * `Control Panel > User Accounts > User Accounts > Change my environment variables`

      * Add a PATH user variable: `%PATH%;C:\path\to\depot_tools`

  3. Run `gclient` from the cmd shell (Run as Administrator). The first time it is run, it will install its own copy of svn and other   tools.

  4. Run following commands to set necessary environment variables:
  
    ```bash
    set DEPOT_TOOLS_WIN_TOOLCHAIN=0
    set GYP_MSVS_VERSION=2015
    set GYP_DEFINES=component=shared_library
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
  Example: `git checkout branch-heads/56`
3.  Download the code
  ```bash
  gclient sync
  ```

  **Note:** _The dowload will take a long time because it downloads the whole Chromium repository and dependencies, which are several gigabytes. Do not interrupt this step or you may need to start all over agan (a new gclient sync may be enough, but you might also need to start over cleanly)._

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

  To build 64-bit libs, you need to run the following command first:
  ```bash
  python webrtc/build/gyp_webrtc.py -Dtarget_arch=x64
  gn gen out/Deug_x64
  ```
  **Note:** _Please run this command with Python2.x, Python3 is currently not supported._
  
  Then compile with:

  Debug:
  ```bash
  ninja -C out/Debug_x64
  ```
  Release:
  ```bash
  ninja -C out/Release_x64
  ```

  If you meet errors like this:

  `warning C4334: '<<': result of 32-bit shift implicitly converted to 64 bits (was 64-bit shift intended?)`

  You need to add modify tag `'OS=="win" and MSVS_VERSION == "2015"'` in file `/src/build/common.gypi`by adding following lines:
  ```bash
  'msvs_disabled_warnings': [
  4334,  # result of 32-bit shift implicitly converted to 64 bits 
  ],
  ```
  So this warning will be ignored during building.

2.  Extract the static library from out/Debug_x64 and out/Release_x64. Currently the library we need are:
  
  ```bash
  boringssl.dll.lib boringssl_asm.lib field_trial_default.lib jsoncpp.lib 

  rtc_base.lib rtc_base_approved.lib rtc_p2p.lib rtc_xmllite.lib 

  rtc_xmpp.lib
  ```