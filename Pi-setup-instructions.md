# Base install
1. Use [Raspbian (minimal) unattended netinstaller](https://github.com/debian-pi/raspbian-ua-netinst) to install base system. Provide following custom settings in `installer-config.txt`:

    ```
    rootfs_mount_options='errors=remount-ro,noatime,data=journal,barrier=1,journal_checksum'
    ```

2. After base is installed configure locale and timezone:

    ```
    sudo dpkg-reconfigure locales
    sudo dpkg-reconfigure tzdata
    ```

3. Change /etc/fstab to:

    ```
    /dev/mmcblk0p1  /boot           vfat    defaults,ro          0       2
    /dev/mmcblk0p2  /               ext4    defaults,noatime,data=journal,journal_checksum,barrier=1  0       1
    ```

4. Enable fsck on every boot to fix errors by setting `FSCKFIX=yes` in /etc/default/rcS and

    ```
    sudo tune2fs -c 1 /dev/mmcblk0p2
    ```

5. Install [WiringPi](http://wiringpi.com/download-and-install/)

    ```
    sudo apt-get install git-core
    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build
    sudo rm /usr/local/lib/libwiringPi.so
    sudo ln -s /home/pi/wiringPi/wiringPi/libwiringPi.so.2.31 /usr/local/lib/libwiringPi.so
    ```

# Communication with the Air Conditioning unit

    ```
    cd ~
    git clone https://github.com/poolik/rpi-air-conditioner.git
    cd rpi-air-conditioner
    make
    sudo make install
    ```

# Temperature measuring setup

1. Install RRDTool that will start keeping the values
    ```
    cd ~
    sudo apt-get install rrdtool
    ```

2. Add the following line to `/boot/config.txt`
    ```
    dtoverlay=w1-gpio
    ```

3. Load the needed kernel modules
    ```
    sudo modprobe w1-gpio
    sudo modprobe w1-therm
    ```

4. Create the RRD database
    ```
    cd ~
    git clone https://github.com/poolik/ingliste.git
    mkdir temp
    cd temp
    bash /home/pi/ingliste/db_create_script.sh
    ```

5. Update the RRD with temp readings via cron job
    ```
    cd ~/ingliste
    echo -n "$API_KEY" > apikey.txt
    crontab crontab.txt
    ```

# Install lirc

1. Install package

    ```
    sudo apt-get install lirc  
    ```

2. Modify /etc/modules, add

    ```
    lirc_dev
    lirc_rpi gpio_out_pin=22
    ```

3. /etc/lirc/hardware.conf

    ```
    ########################################################
    # /etc/lirc/hardware.conf
    #
    # Arguments which will be used when launching lircd
    LIRCD_ARGS="--uinput"

    # Don't start lircmd even if there seems to be a good config file
    # START_LIRCMD=false

    # Don't start irexec, even if a good config file seems to exist.
    # START_IREXEC=false

    # Try to load appropriate kernel modules
    LOAD_MODULES=true

    # Run "lircd --driver=help" for a list of supported drivers.
    DRIVER="default"
    # usually /dev/lirc0 is the correct setting for systems using udev
    DEVICE="/dev/lirc0"
    MODULES="lirc_rpi"

    # Default configuration files for your hardware if any
    LIRCD_CONF=""
    LIRCMD_CONF=""
    ########################################################
    ```

4. /boot/config.txt
    ```
    dtoverlay=lirc-rpi,gpio_out_pin=22
    ```

5. Add the following to /etc/rc.local

    ```
    sudo /usr/sbin/lircd --driver=default --device=/dev/lirc0
    ```

# Connect with the server to listen for commands

1. Install [UTMSkeeper](http://mintakaconciencia.net/squares/umtskeeper/) for setting up and keeping the 3G connection.

    ```
    sudo apt-get install usb-modeswitch ppp
    cd ~
    mkdir umtskeeper
    cd umtskeeper
    wget "http://mintakaconciencia.net/squares/umtskeeper/src/umtskeeper.tar.gz"
    tar -xzvf umtskeeper.tar.gz
    chmod +x sakis3g umtskeeper
    ```

2. Add the following to the beginning of `/lib/udev/rules.d/40-usb_modeswitch.rules`

    ```
    # Huawei E173
    ATTRS{idVendor}=="12d1", ATTRS{idProduct}=="1446", RUN+="usb_modeswitch '%b/%k'"
    ```

3. Create the following file `/etc/usb_modeswitch.d/12d1:1446`

    ```
    DefaultVendor= 0x12d1
    DefaultProduct=0x1446

    TargetVendor=0x12d1
    TargetProductList="1506"

    MessageContent="55534243123456780000000000000011062000000100000000000000000000"
    WaitBefore=3
    ```

4. Start the connection on boot, by adding the following to `/etc/rc.local`

    ```
    /home/pi/umtskeeper/umtskeeper --sakisoperators "USBINTERFACE='0' OTHER='USBMODEM' USBMODEM='12d1:1506' SIM_PIN='0000' APN='CUSTOM_APN' CUSTOM_APN='internet.emt.ee' APN_USER='0' APN_PASS='0'" --sakisswitches "--sudo --console" --devicename 'Huawei' --log --silent --monthstart 1 --nat 'no' --nostats > /dev/null 2>&1 &
    ```

5. Install node.js

    ```
    wget http://node-arm.herokuapp.com/node_latest_armhf.deb
    sudo dpkg -i node_latest_armhf.deb
    cd ~/ingliste
    npm install
    ```

6. Start the node.js client on boot, by adding the following to `/etc/rc.local`

    ```
    su pi -c 'node /home/pi/ingliste/client.js > /dev/null 2>&1 &'
    ```