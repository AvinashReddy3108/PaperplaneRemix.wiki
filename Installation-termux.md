# Installation on Android devices using [Termux](https://wiki.termux.com/wiki/Main_Page#Introduction)

**First things first**: Install Termux from [Google Play](https://play.google.com/store/apps/details?id=com.termux) or [FDroid](https://f-droid.org/repository/browse/?fdid=com.termux).

- Open Termux (duh!) and update it's package repositories
```bash
apt update
apt upgrade -y
```

- Install Python and Git
```bash
apt install -y python git
```
_Do note that the `python` package includes `pip` and `setuptools` too!_

- Install packages required by userbot.
```bash
apt install -y curl wget git ndk-sysroot clang make nano python zlib libwebp libpng libjpeg-turbo
```

- Set up the userbot repository on the device.
```bash
# Clone the userbot repo.
git clone --depth 1 https://github.com/AvinashReddy3108/PaperplaneRemix.git

# Move into the cloned repo.
cd PaperplaneRemix/

# Make your config file using the inbuilt sample.
cp sample_config.ini config.ini
```

- Install required Python packages from PyPI.
```bash
pip install --upgrade -r requirements.txt
```

- Configure the userbot's credentials using the `config.ini` file.
```bash
nano config.ini
```

- Finally, run the userbot using
```bash
python -m userbot
```