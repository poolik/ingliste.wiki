# Base install
1. Use [Raspbian (minimal) unattended netinstaller](https://github.com/debian-pi/raspbian-ua-netinst) to install base system. Provide following custom settings in `installer-config.txt`:

    ```
    rootfs_mount_options='errors=remount-ro,noatime,data=journal,barrier=1,journal_checksum'
    ```

2. After base is installed configure locale and timezone:

    ```
    dpkg-reconfigure locales
    dpkg-reconfigure tzdata
    ```

3. Install [WiringPi](http://wiringpi.com/download-and-install/)

    ```
    sudo apt-get install git-core
    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build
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

# Connect with the server to listen for commands

