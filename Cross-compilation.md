
 * Install Toolchain : 

        sudo git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git /opt/depot_tools
        echo "export PATH=/opt/depot_tools:\$PATH" | sudo tee /etc/profile.d/depot_tools.sh

        sudo git clone https://github.com/raspberrypi/tools.git /opt/rpi_tools

        echo "export PATH=/opt/rpi_tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin:\$PATH" | sudo tee /etc/profile.d/rpi_tools.sh
        source /etc/profile

 * Build sysroot : 

        sudo apt-get install qemu-user-static debootstrap
        sudo debootstrap --arch armhf --foreign --include=g++,libasound2-dev,libpulse-dev,libudev-dev,libexpat1-dev,libnss3-dev,libgtk2.0-dev wheezy rootfs
        sudo cp /usr/bin/qemu-arm-static rootfs/usr/bin/
        sudo chroot rootfs /debootstrap/debootstrap --second-stage
        find rootfs/usr/lib/arm-linux-gnueabihf -lname '/*' -printf '%p %l\n' | while read link target
        do
            sudo ln -snfv "../../..${target}" "${link}"
        done
        find rootfs/usr/lib/arm-linux-gnueabihf/pkgconfig -printf "%f\n" | while read target 
        do
            sudo ln -snfv "../../lib/arm-linux-gnueabihf/pkgconfig/${target}" rootfs/usr/share/pkgconfig/${target}
        done

 * Build : 

        export GYP_CROSSCOMPILE=1
        export GYP_DEFINES="target_arch=arm arm_float_abi=hard clang=0 include_tests=0 sysroot=$(pwd)/rootfs werror="
        export GYP_GENERATOR_OUTPUT='arm'

        fetch --no-history webrtc
        ninja -C src/$GYP_GENERATOR_OUTPUT/out/Release
