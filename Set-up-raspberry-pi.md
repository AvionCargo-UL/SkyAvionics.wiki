## First step
This might take up to 20-45 minutes to do this action.
```bash
sudo apt-get update
sudo apt-get upgrade
```

## Clone the project
Move to the `Documents` directory:
```bash
cd /home/pi/Documents
```
Then clone the project
```bash
git clone https://github.com/AvionCargo-UL/SkyAvionics.git
```

Install the librairies
```bash
pip install -r requirements.txt
pip install -r dev-requirements.txt
```

## Configure Camera
```bash
sudo apt update
sudo apt install libcamera-tools
```
Install picamzero
```bash
sudo apt update
sudo apt install python3-picamzero
```

## Configure Serial Link
Use Tx/Rx and Ground on the RPI and on the serial device.

![RPI Pinout](https://github.com/user-attachments/assets/a5ecc347-5ee5-46de-a1ca-560775bbadbd)

Execute `sudo raspi-config` then go to `interface options`

Would you like a login shell to be accessible over serial? `<no>`

Would you like the serial port hardware to be enabled? `<yes>`


## Setup as hotspot
```bash
sudo nmcli device wifi hotspot ssid <hotspot name> password <hotspot password> ifname wlan0
```

## Download Pyenv
The instructions below are explained in detail here:
https://github.com/pyenv/pyenv?tab=readme-ov-file#a-getting-pyenv

**Before any installation of a new python version**
```bash
sudo apt update; sudo apt install build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl git \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

To install the last python 3.10. **This command might take a while, do not kill it if it's running.**
```bash
pyenv install 3.10.16
```
**This command might take a while, do not kill it if it's running.**

### To work with environnement

Create a virtual environnement
```bash
pyenv virtualenv 3.10.16 SkyAvionics-env-3.10.16
```
Activate
```bash
pyenv activate SkyAvionics-env-3.10.16
```
Install the librairies
```bash
pip install -r requirements.txt requirements-dev.txt
```
Deactivate
```bash
pyenv deactivate
```

## Watchdog Configuration for Raspberry Pi

This guide provides steps to enable and configure the watchdog on your Raspberry Pi to ensure the system can automatically restart if it becomes unresponsive.

1. Enable Watchdog in the Config File
   - Open the Raspberry Pi configuration file to enable the watchdog:
     ```bash
     sudo nano /boot/firmware/config.txt
     ```
   - Add the following line:
     ```bash
     dtparam=watchdog=on
     ```

2. Install the Watchdog Package
   - Update your system and install the watchdog package:
     ```bash
     sudo apt-get update
     sudo apt-get install watchdog
     ```

3. Configure Watchdog Settings
   - Edit the watchdog configuration file:
     ```bash
     sudo nano /etc/watchdog.conf
     ```
   - Modify the file with these settings:
     ```bash
     watchdog-device = /dev/watchdog
     watchdog-timeout = 60
     max-load-1 = 24
     ```

4. Enable and Start Watchdog Service
   - Enable the watchdog service to start on boot and start it immediately:
     ```bash
     sudo systemctl enable watchdog
     sudo systemctl start watchdog
     ```

5. Check Watchdog Status
   - Verify that the watchdog service is running:
     ```bash
     sudo systemctl status watchdog
     ```


# # 