instructions for 2019-04-08-raspbian-stretch-lite

# enlarge disk & change timezone
sudo raspi-config

sudo apt-get update

sudo apt-get install lirc

sudo nano /etc/lirc/lirc_options.conf

sudo nano /boot/config.txt

sudo systemctl status lircd

sudo cp lircd.conf /etc/lirc/lircd.conf

sudo systemctl restart lircd

sudo apt-get install rrdtool

sudo apt-get install git-core

git clone https://github.com/poolik/ingliste.git
mkdir temp
cd temp
bash /home/pi/ingliste/db_create_script.sh

cd ~/ingliste
echo -n "$API_KEY" > apikey.txt
crontab crontab.txt

cd ~
wget https://nodejs.org/dist/v10.16.3/node-v10.16.3-linux-armv6l.tar.xz
tar -xf node-v10.16.3-linux-armv6l.tar.xz
export PATH="/home/pi/node-v10.16.3-linux-armv6l/bin/:$PATH"
cd ~/ingliste
npm install

sudo nano /etc/rc.local
su pi -c '/home/pi/node-v10.16.3-linux-armv6l/bin/node /home/pi/ingliste/client.js > /dev/null 2>&1 &'