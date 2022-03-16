# Compiling on your own
Want to compile roms for Moto G4 Plus on your own?                                      \
Tag Along!                                                                              \
\
_I tried to reduce amount of download size by minor tweaking in commands_

### ESTABLISH BUILD ENVIRONMENT - UBUNTU
\
_Copy and Paste in your terminal_

```bash

# Required packages
sudo apt-get install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 libncurses5 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig python

# Repo tool
mkdir -p ~/.bin
PATH="${HOME}/.bin:${PATH}"
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+rx ~/.bin/repo

```

### ARROW OS - 10.0

```bash

mkdir -p ~/arrow
cd ~/arrow
repo init --depth=1 -u https://github.com/ArrowOS/android_manifest.git -b arrow-10.0
repo sync --force-sync --no-clone-bundle -j2 -c -v

```
### GETTING DEVICE TREE


```bash

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Moto Specific files, some may take long time
git clone --depth=1 https://github.com/Ghost-Reborn/athene_ten_device device/motorola/athene
git clone --depth=1 https://github.com/Ghost-Reborn/athene_ten_kernel kernel/motorola/msm8952
git clone --depth=1 https://github.com/Ghost-Reborn/athene_ten_vendor vendor/motorola/athene

```

### COMPILING

**Compiling can take a looooong time**

```bash

. build/envsetup.sh
brunch arrow_athene-userdebug

```

### Output

The output will be located in out/target/product/athene folder as a zip file
