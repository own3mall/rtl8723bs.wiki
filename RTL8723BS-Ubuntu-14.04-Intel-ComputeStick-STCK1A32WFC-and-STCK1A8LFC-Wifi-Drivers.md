# RTL8723BS module building instructions for Ubuntu 14.04

## Switch to latest version of kernel



2. Install backports kernel

  `# apt-get update`

  `# apt-get -t jessie-backports install linux-image-amd64`

3. Reboot the system to run new kernel

  `# reboot`

4. Verify kernel version after reboot

  `# uname -r`

  `4.1.0-0.bpo.2-amd64`

## Make and install the module

1. Install build support packages, note that "4.1.0-0.bpo.2" below should be replaced by the result of running "uname -r"

  `# apt-get install unzip build-essential linux-headers-4.1.0-0.bpo.2-all-amd64`

2. Download the module

  `# cd /usr/local/src`

  `# wget https://github.com/hadess/rtl8723bs/archive/master.zip`

3. Make the module

  `# unzip master`

  `# cd rtl8723bs-xxx`

  `# make`

4. Install the module

  `# sudo make install`

  `# sudo depmod -a`

  `# sudo modprobe r8723bs`
