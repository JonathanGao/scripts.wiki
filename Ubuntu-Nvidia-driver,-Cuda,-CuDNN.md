# 1. Ubuntu installation
Check your application requirements to decide which version you want to install. Go to the following link to download the older versions if the latest version is not preferred. 

https://launchpad.net/ubuntu/+cdmirrors?_ga=2.27638011.653245225.1542959555-619594991.1541750444

To avoid video driver issues, the server version is recommended. You could install the GUI desktop later after successfully installed the Ubuntu system. 

You could easily find detailed instructions and guideline to install Ubuntu, I don't want to spend more time on this topic. 


# 2. Nvidia driver installation


* If the nvidia card is the only video card in your system, it's easy to install driver as following:

 `sudo apt-get install nvidia-384 nvidia-modprobe`

* If you have one nvidia card and another video card like Intel, you can't use above way to install above driver. Otherwise, you may run into GUI desktop login loop issue which introduced by opengl. You need to install nvidia driver in another way from run file described as following, and don't forget to add --no-opengl-files parameter during executing run file.

https://gist.github.com/wangruohui/df039f0dc434d6486f5d4d098aa52d07#install-cuda

After sucessfully installed driver, you could verify through following command:

`nvidia-smi `

The output should looks like:






# 3. Ubuntu GUI desktop installation
The following command could help you to install gui desktop

`sudo apt-get update`

`sudo apt-get install ubuntu-desktop`




