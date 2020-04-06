# From fresh install of Ubuntu 18.04.4 x64 on Raspberry Pi 4 (4gb):

> login to ubuntu account, change password if you haven't already.
>
> all other commands assume you're logging in to ubuntu default account

## Download and install docker:
```
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker ubuntu
sudo reboot
```
## After rebooting, log back in and download and install docker-compose
```
sudo apt-get install -y libffi-dev libssl-dev
sudo apt-get install -y python3 python3-pip
sudo apt-get remove python-configparser
sudo pip3 install docker-compose
```
## Clone ACE from github
```
git clone https://github.com/ACEmulator/ACE.git
cd ACE
```
### To change name of world to whatever you want, usually leave everything else unchanged. ACE_WORLD_NAME=YourNameHere
```
pico docker.env
```
### if want to download dats instead of copying them in from elsewhere
```
sudo apt-get install -y megatools p7zip-full
megadl 'https://mega.nz/#!Q98n0BiR!p5IugPS8ZkQ7uX2A_LdN3Un2_wMX4gZBHowgs1Qomng'
7z x ac-updates.zip -oDats *.dat
rm ac-updates.zip
```
# Start ACE
```
docker-compose -f docker-compose.arm64 up -d

```
# Stop ACE
```
docker-compose -f docker-compose.arm64 down
```
# Update ACE to latest master
```
git stash
git pull
docker-compose -f docker-compose.arm64 up -d --build
```