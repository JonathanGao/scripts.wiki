# 1. Ubuntu installation
Check your application requirements to decide which version you want to install. Go to the following link to download the older versions if the latest version is not preferred. 

https://launchpad.net/ubuntu/+cdmirrors?_ga=2.27638011.653245225.1542959555-619594991.1541750444

You could easily find detailed instructions and guideline to install Ubuntu, I don't want to spend more time on this topic.
 
If you ran into issues related to the video card during Ubuntu installation, the server version is recommended. You could install the GUI desktop later after successfully installed the Ubuntu system. 

#### Ubuntu GUI desktop installation
The following command could help you to install GUI desktop if you installed server not desktop version Ubuntu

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

#### Turn off Secure Boot option is the BIOS if you are booting from UEFI 

#### Download the driver from Nvidia 

https://www.nvidia.com/Download/index.aspx?lang=en-us

Choose Linux 64 bit from Operation System category, and then you will download a NVIDIA-Linux-x86_64-xxx.xxx.run file. 

#### Install Dependencies

    sudo apt-get install build-essential gcc-multilib dkms

#### Creat Blacklist for Nouveau Driver
Create a file at /etc/modprobe.d/blacklist-nouveau.conf with the following contents:

    blacklist nouveau
    options nouveau modeset=0

#### Then, execute following command and reboot

    sudo update-initramfs -u
    sudo reboot

#### After the system reboot, stop desktop manager. You could use Ctrl+Alt+F1 to switch to terminal mode

    sudo service lightdm stop

#### Finally you could execute the downloaded run file from Nvidia

    chmod +x NVIDIA-Linux-x86_64-xxx.xxx.run
    sudo ./NVIDIA-Linux-x86_64-xxx.xxx.run --dkms -s
NOTE: Change xxx to the specific  number of your downloaded run file

NOTE: Remember to add --no-opengl-files parameter in case you have a non-NVIDIA (AMD or Intel) graphic is used for display while NVIDIA graphics are used for computing acceleration.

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

# 2. CUDA install (9.0)
Go to following link to select older version 9.0, then choose your corresponding OS type and runfile from installer type. 

https://developer.nvidia.com/cuda-toolkit-archive

    chmod +x cuda_9.0.176_384.81_linux.run
    ./cuda_9.0.176_384.81_linux.run --extract=$HOME
    cd $HOME
    sudo ./cuda-linux.9.0.176-22781540.run
    sudo bash -c "echo /usr/local/cuda/lib64/ > /etc/ld.so.conf.d/cuda.conf"
    sudo ldconfig

Add CUDA path into search path

    sudo vi /etc/environment

Append :/usr/local/cuda/bin to the PATH search list

    source /etc/environment
    which nvcc

It should display as following, then the CUDA is successfully installed!

    /usr/local/cuda/bin/nvcc

# 3. cuDNN install (7.05)

Go to following link, and you need to register an account to proceed. Select cuDNN v7.0.5 Library for Linux to download file cudnn-9.0-linux-x64-v7.solitairetheme8 

https://developer.nvidia.com/rdp/cudnn-archive

Install cuDNN

    sudo cp cudnn-9.0-linux-x64-v7.solitairetheme8 /usr/local
    sudo tar zxvf cudnn-9.0-linux-x64-v7.solitairetheme8


# 3. NCCL install (1.x)

git clone https://github.com/NVIDIA/nccl.git
cd nccl
git checkout aa8f669

