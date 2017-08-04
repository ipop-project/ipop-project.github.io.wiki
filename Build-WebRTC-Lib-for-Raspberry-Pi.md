**Note 1:** If you want to run IPOP right away, use the proper version of IPOP from [our latest release].

**Note 2:** There are some WebRTC libraries needed to build IPOP TinCan binary. They are already built and located in [Tincan/external/lib/]. You can use them to [build IPOP TinCan binary] yourself.

If you want to build WebRTC libraries for IPOP, follow the instructions. It has been tested on Ubuntu 16.04.2 Desktop

# Build WebRTC Libraries for Raspberry Pi

## Install Toolchain
```
sudo apt update && sudo apt install debootstrap qemu-user-static

mkdir -p ~/workspace/webrtc-checkout && cd ~/workspace/webrtc-checkout/

sudo git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git /opt/depot_tools
echo "export PATH=/opt/depot_tools:\$PATH" | sudo tee /etc/profile.d/depot_tools.sh

sudo git clone https://github.com/raspberrypi/tools.git /opt/rpi_tools
echo "export PATH=/opt/rpi_tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:\$PATH" | sudo tee /etc/profile.d/rpi_tools.sh

sudo chown whoami:whoami /opt/depot_tools /opt/rpi_tools
source /etc/profile

sudo debootstrap --arch armhf --foreign --include=g++,libasound2-dev,libpulse-dev,libudev-dev,libexpat1-dev,libnss3-dev,libgtk2.0-dev wheezy rootfs
sudo cp /usr/bin/qemu-arm-static rootfs/usr/bin/
sudo chroot rootfs /debootstrap/debootstrap --second-stage
find rootfs/usr/lib/arm-linux-gnueabihf -lname '/*' -printf '%p %l\n' | while read link target; do sudo ln -snfv "../../..${target}" "${link}"; done
find rootfs/usr/lib/arm-linux-gnueabihf/pkgconfig -printf "%f\n" | while read target; do sudo ln -snfv "../../lib/arm-linux-gnueabihf/pkgconfig/${target}" rootfs/usr/share/pkgconfig/${target}; done
```
## Get WebRTC
```
fetch webrtc
cd src/
git checkout branch-heads/57
gclient sync
```
## Build WebRTC
```
./build/install-build-deps.sh
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm

gn gen out/debug --args='target_os="linux" target_cpu="arm" enable_iterator_debugging=false is_component_build=false is_debug=true'
ninja -C out/debug boringssl field_trial_default protobuf_lite p2p base jsoncpp

gn gen out/release --args='target_os="linux" target_cpu="arm" enable_iterator_debugging=false is_component_build=false is_debug=false'
ninja -C out/release boringssl field_trial_default protobuf_lite p2p base jsoncpp
```
## Extract the Static Libraries for Building IPOP TinCan
```
ar -rcs /home/$USER/workspace/ipop-project/Tincan/external/lib/debug_x64/linux/libboringssl_asm.a out/debug/obj/third_party/boringssl/boringssl_asm/aes-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/aesni-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/bsaes-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/vpaes-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/rsaz-avx2.o out/debug/obj/third_party/boringssl/boringssl_asm/x86_64-mont.o out/debug/obj/third_party/boringssl/boringssl_asm/x86_64-mont5.o out/debug/obj/third_party/boringssl/boringssl_asm/chacha-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/p256-x86_64-asm.o out/debug/obj/third_party/boringssl/boringssl_asm/md5-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/aesni-gcm-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/ghash-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/rdrand-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/sha1-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/sha256-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/sha512-x86_64.o out/debug/obj/third_party/boringssl/boringssl_asm/x25519-asm-x86_64.o

ar -rcs /home/$USER/workspace/ipop-project/Tincan/external/lib/debug_x64/linux/libjsoncpp.a out/debug/obj/third_party/jsoncpp/jsoncpp/json_reader.o out/debug/obj/third_party/jsoncpp/jsoncpp/json_value.o out/debug/obj/third_party/jsoncpp/jsoncpp/json_writer.o

cp ./out/debug/obj/third_party/boringssl/libboringssl.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/debug/obj/webrtc/system_wrappers/libfield_trial_default.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/debug/obj/webrtc/base/librtc_base.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/debug/obj/webrtc/base/librtc_base_approved.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/debug/obj/webrtc/p2p/librtc_p2p.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/
cp ./out/debug/obj/third_party/protobuf/libprotobuf_lite.a ../../ipop-project/Tincan/external/lib/debug_x64/linux/


ar -rcs /home/$USER/workspace/ipop-project/Tincan/external/lib/release/linux/libboringssl_asm.a out/release/obj/third_party/boringssl/boringssl_asm/aes-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/aesni-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/bsaes-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/vpaes-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/rsaz-avx2.o out/release/obj/third_party/boringssl/boringssl_asm/x86_64-mont.o out/release/obj/third_party/boringssl/boringssl_asm/x86_64-mont5.o out/release/obj/third_party/boringssl/boringssl_asm/chacha-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/p256-x86_64-asm.o out/release/obj/third_party/boringssl/boringssl_asm/md5-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/aesni-gcm-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/ghash-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/rdrand-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/sha1-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/sha256-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/sha512-x86_64.o out/release/obj/third_party/boringssl/boringssl_asm/x25519-asm-x86_64.o

ar -rcs /home/$USER/workspace/ipop-project/Tincan/external/lib/release/linux/libjsoncpp.a out/release/obj/third_party/jsoncpp/jsoncpp/json_reader.o out/release/obj/third_party/jsoncpp/jsoncpp/json_value.o out/release/obj/third_party/jsoncpp/jsoncpp/json_writer.o

cp ./out/release/obj/third_party/boringssl/libboringssl.a ../../ipop-project/Tincan/external/lib/release/linux/
cp ./out/release/obj/webrtc/system_wrappers/libfield_trial_default.a ../../ipop-project/Tincan/external/lib/release/linux/
cp ./out/release/obj/webrtc/base/librtc_base.a ../../ipop-project/Tincan/external/lib/release/linux/
cp ./out/release/obj/webrtc/base/librtc_base_approved.a ../../ipop-project/Tincan/external/lib/release/linux/
cp ./out/release/obj/webrtc/p2p/librtc_p2p.a ../../ipop-project/Tincan/external/lib/release/linux/
cp ./out/release/obj/third_party/protobuf/libprotobuf_lite.a ../../ipop-project/Tincan/external/lib/release/linux/
```

[our latest release]: https://github.com/ipop-project/Downloads/releases
[Tincan/external/lib/]: https://github.com/ipop-project/Tincan/tree/master/external/lib
[build IPOP TinCan binary]: #