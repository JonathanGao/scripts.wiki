# 1. Ubuntu installation
Check your application requirements to decide which version you want to install. Go to the following link to download the older versions if the latest version is not preferred. 

https://launchpad.net/ubuntu/+cdmirrors?_ga=2.27638011.653245225.1542959555-619594991.1541750444

You could easily find detailed instructions and guideline to install Ubuntu, I don't want to spend more time on this topic.
 
If you ran into issues related to the video card during Ubuntu installation, the server version is recommended. You could install the GUI desktop later after successfully installed the Ubuntu system. 

### Ubuntu GUI desktop installation
The following command could help you to install GUI desktop

    sudo apt-get update
    sudo apt-get install ubuntu-desktop

# 2. Nvidia driver installation
### Easy way to install
If the Nvidia card is the only video card in your system, it's easy to install driver as following:

    sudo apt-get install nvidia-384 nvidia-modprobe

If you run into the following conditions, you have to install driver from the run file which downloaded from Nvidia website

   1. You don't want to install the driver version which was compiled for Ubuntu distribution version
   2. The video card is not supported by the driver
   3. You have two video cards and the one you are connecting to display is not the Nvidia card (like Intel video card). Especially, when you are using Tesla series acceleration card without display output, you may run into GUI desktop login loop issue

### Install driver from run file
1. Download the driver from Nvidia 
https://www.nvidia.com/Download/index.aspx?lang=en-us
Choose Linux 64 bit from Operation System category, and then you will download a NVIDIA-Linux-x86_64-xxx.xxx.run file. 

2. Install Dependencies

    sudo apt-get install build-essential gcc-multilib dkms

3. Creat Blacklist for Nouveau Driver
Create a file at /etc/modprobe.d/blacklist-nouveau.conf with the following contents:

    blacklist nouveau
    options nouveau modeset=0

### Verify success driver installation
After successfully installed driver, you could verify through following command:

    nvidia-smi

The output should looks like:

    +-----------------------------------------------------------------------------+
    | NVIDIA-SMI 410.78       Driver Version: 410.78       CUDA Version: 10.0     |
    |-------------------------------+----------------------+----------------------+
    | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
    | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
    |===============================+======================+======================|
    |   0  Quadro K2100M       Off  | 00000000:01:00.0 Off |                  N/A |
    | N/A   65C    P5    N/A /  N/A |      0MiB /  1992MiB |      2%      Default |
    +-------------------------------+----------------------+----------------------+
    
    +-----------------------------------------------------------------------------+
    | Processes:                                                       GPU Memory |
    |  GPU       PID   Type   Process name                             Usage      |
    |=============================================================================|
    |  No running processes found                                                 |
    +-----------------------------------------------------------------------------+











