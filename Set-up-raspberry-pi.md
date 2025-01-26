## Clone the project
Move to the `Documents` directory:
```bash
cd /home/pi/Documents
```
Then clone the project
```bash
git clone https://github.com/AvionCargo-UL/SkyAvionics.git
```

## Configure Camera

## Configure Serial Link
Execute `sudo raspi-config` then go to `interface > haha`

## Setup as hotspot
```bash
sudo nmcli device wifi hotspot ssid <hotspot name> password <hotspot password> ifname wlan0
```

## Download Pyenv
The instructions below are explained in detail here:
https://github.com/pyenv/pyenv?tab=readme-ov-file#b-set-up-your-shell-environment-for-pyenv

1. Install Pyenv
```bash
curl https://pyenv.run | bash
```

2. Set up shell environnement
Run this first:
```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo ''[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init --path)"' >> ~/.bashrc
```
Then:
```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
echo ''[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
echo ''eval "$(pyenv init - bash)"' >> ~/.profile
```

3. Restart the shell
```bash
exec "$SHELL"
```

4. Install python
Before any installation of python version, you should do the following:

```bash
sudo apt update; sudo apt install build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl git \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

To install the last python 3.10
```bash
pyenv install 3.10.16
```
5. Clone the git repo
```bash
sudo apt install git
git clone https://github.com/AvionCargo-UL/SkyAvionics.git
```

6. Create a virtual environnement
Create:
```bash
pyenv virtualenv 3.10.16 SkyAvionics-env-3.10.16
```
Activate:
```bash
pyenv activate SkyAvionics-env-3.10.16
```
Install the librairies:
```bash
pip install requirements.txt requirements-dev.txt
```
Deactivate:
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