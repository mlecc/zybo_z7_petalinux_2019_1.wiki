The following guide will help you get started with your custom kernel driver development

In my eternal journey of life exploring FPGAs and mastering every aspect that I can I have been diving into developing a system to take advantage of multi-core processing. Looking through all of the Documentation that Xilinx provides, I have implemented just about every example design provided (albeit just about everything is from years ago).

I hope this guide will help close the gap in understanding the intricacies of embedded linux on Xilinx devices. There are plenty of ways to do all kinds of things with embedded linux, yes I am aware, however, I prefer to have a workflow that is efficient, and requires as little customization as possible to achieve the foundation of what I am trying to do.

As an experienced user of Xilinx FPGAs, to understand how this whole process works took me weeks, don't feel bad if you don't get it.

A little background, I was working on a system that would act as a Hardware-in-the-loop translation board. Basically there is a program running on the host machine that would send out data over a TCP socket updating at a rate of 100Hz, and send out the data through its respective hardware IP cores in a "Slave" configuration. The objective is to be able to connect this system to a Device Under Test (DUT) such as a microcontroller, and act as a slave sensor device, e.g barometric pressure sensor. The IP cores consist of xilinx provided IP cores, UART, SPI, I2C (since most digital MEMs sensors communicate over these protocols).

What makes this project particularly interesting, is that first it is operating in a slave mode, which almost every kernel driver for Xilinx IP included in the kernel, does not support slave mode. If anyone has a comment on this please let me know! With the vast amount of information on the internet, it is entirely possible that it exists.

Previous Attempts:
My goal in this project was to stay away from an operating system as much as humanly possible, why? Exactly the reason for this guide. It adds great complexity to the project, bare metal is nice because you can make your changes, compile, launch the debugger, quick simple, you can use all the example driver code from Xilinx.

When you introduce an operation system into the mix, immediately, you need to create the FSBL, bootloader, rootfs, etc... pop in the SD card, mount it, copy the files over, unmount it, take it out, put it in the FPGA... 
This gets very time consuming...Did I mention now you need to compile the linux kernel and uboot and generate the device tree? Have you ever tried doing this? Good luck. Its possible, but unless you are knowledgeable about Linux, the kernel, operating systems, bootloaders, configuring everything correctly, debugging uboot, the kernel, wait where do I find the correct filesystem? How do I format the SD card again? What are the partition commands? Oh wait everything online is outdated, its only for a specific development kit, or you need a BSP, that does not exist for my board, but how do you adapt it to your board? Do you get my drift? Productivity and efficiency. This is the method I used to take through graduate school, very tedious, and custom everything... Now that I am in the real world, its all about how quickly can I get it up and running, and what can I reuse.

Many times in the past I have tried to dive into petalinux, but I do not think the tools were 100% stable in my previous expereience and documentation is very vague and limited (which is understandable because of supporting so many platforms, I am not blaming Xilinx, again, it is simply just a knowledge deficit, and knowing how to connect the pieces). I do think that now everything is working pretty well.

1. Bare-metal implementation
 - I was able to get the lWip stack running in a bare metal project with TCP sockets communicating
 - I was able to get a project with all of the IP cores and respective driver code working in slave mode ( tested polling mode and completely interrupt driven )
 - I was not able to run both the lWip stack and the IP cores together in one program, my assumption is that there is just too much going on between the TCP socket comms and various IP cores operating in slave mode ( requires tighter timing constraints over Master, as a slave you are waiting and responding via the protocol and must remain within protocol timing limitations, as opposed to polling a sensor for data )
 - Naturally my next step was try and split up the processing between the two cores ( here comes the nightmare)

2. Bare metal implementation running on multiple cores
- Based on the app note this is supposed to be possible, but again as far as efficient workflow goes, SD card again...how am I going to debug this easily? Every time I make a change I need to do this whole SD card game again, time consuming, also how do I debug the whole AMP process easily?
- I tried many different methods, nothing worked, still not able to run SMP or AMP bare metal implementations together, what happened? Something with interrupts not able to make it through to CPU1, many issues, debugging was a pain, constantly having to reconfigure things, power off the board, reprogram fpga, debugging multiple cpus, making sure one doesn't initialize something twice, little documentation on the subject, pass. 

3. Real Time Operating System
 - This is going to work this time, its an RTOS! Oh but wait, FreeRTOS ported to Xilinx does not support multi-core processing....But! there are third party ports of FreeRTOS that you can use!! Yay!! Who knows how to import this into Xilinx? How long is this port going to be supported until the next Xilinx update? What do I do now that Vitis is here? Who is maintaining this? Is there even documentation on how to use it? Why does this website look like its from 1990...
 - I was able to successfully get my design ported into the FreeRTOS framework, actually it was really simple (with previous knowledge of ChibiOS, and programming with threads, etc..) Plus they had some very nice examples that worked out of the box! (a rare occurrence)
 - Still same issues with being on a single CPU, there's some examples about running in SMP or AMP mode, but AMP with FreeRTOS, um how do you do this? Is there documentation? I tried, couldn't get anything to work with multiple cpus...Again, if someone knows of an easy way of doing this, be my guest and please educate me!

4. Hello Petalinux
 - This is were things changed, at first Petalinux is super intimidating, what does it even do? Let me tell you what it does, it does everything. Learn how to use it.
 - After many hours spent going through the documentation, petalinux downloads, and compiles the kernel, uboot, generates the device tree (Holy Cows this actually works now!), not only that, but it has directories specifically for user customization for the device tree and kernel! So you don't have to muck with anything within the kernel, except for typical menuconfig things.
- I was able to successfully get petalinux up and running and able to communicate over ethernet. Next step, test out a simple program, how do I compile it and get it on the board? Cross-compile, easy as pie, source Vivado settings, use the cross compiler, scp the binary over, bam.
- Not only that, but you can boot over JTAG!! Yesyesyes! No more SD card shenanigans.
- I was able with slight modification to get petalinux up and running, constrain it to a single core (petalinux user guide maxcpus=1 in bootargs) and simultaneously, open the Xilinx SDK, launch the debugger, and run a bare-metal design with interrupts, on the other CPU Yayyyyy. Mission Accomplished.

5. Petalinux custom kernel driver
- Have you ever googled something and found absolutely nothing in regards to what you are trying to do? Google "petalinux custom kernel driver tutorial" Yes, you will have plenty of "how to load a kernel module in petalinux, or here's the most simple hello world kernel driver that does nothing but a print statement"

- Did you know petalinux generates a template with a makefile for you automagically? Woooo, but wait....How do I communicate with the hardware? How do I read memory addresses on the Zynq in the linux kernel? what are these init and exit functions? What does linux kernel syntax look like? How do I adopt it to the Zynq? I am so confused...

- Welcome to this guide! I will try my best attempt to explain how to build a HW design, build petalinux, and create a kernel driver to interact with said hardware.






The most helpful resources probably come from:

[xapp1078-amp-linux-bare-metal](https://www.xilinx.com/support/documentation/application_notes/xapp1078-amp-linux-bare-metal.pdf)

[xapp1079-amp-bare-metal-cortex-a9](https://www.xilinx.com/support/documentation/application_notes/xapp1079-amp-bare-metal-cortex-a9.pdf)


*Please be advised* This guide will be using practices that I have developed over years of working with the Xilinx toolset and my own experience with Linux. Many of the file path locations that I use are my own personal decisions, e.g if you prefer to install petalinux or vivado in different directories, be my guest, I will be sharing my workflow and providing tips to hopefully make everyone love FPGAs!!! If only....ok now for the fun stuff!

If you have a better way of performing a task, please feel free to reach out to me and let me know! 

I am not perfect so please give constructive criticism!
***

### Prerequisites
- Knowledge of Linux ( This tutorial was developed on a host machine using Ubuntu 18.04
- Knowledge of how to use Vivado, build a basic block design project
- Vivado and Petalinux versions used for this guide is 2019.1 ( vivado and petalinux versions must match! )
- This has not been tested with other versions of Vivado and petalinux, but as long as the versions match, everything should be the same....until Vitis! We will save that for another tutorial

### Vivado 2019.1
- Download Vivado 2019.1 ( make sure to include the SDK )
``` https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2019-1.html ```  
- Install Vivado
``` $ sudo chmod +x  ```  

### Petalinux 2019.1
- Download Petalinux 2019.1
```https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/2019-1.html```  
``` sudo chmod +x petalinux-v2019.1-final-installer.run ```  
``` sudo mv petalinux-v2019.1-final-installer.run ```

### 


```bash
auto eth0
iface eth0 inet static
  address 192.168.137.2
  netmask 255.255.255.0
  gateway 192.168.137.1
  dns-nameservers 8.8.8.8
```

Be sure to set your hosts IP address to `192.168.137.1`.

### Connection
Put the SD card back in your embedded platform, connect it to your host computer and determine the device by looking in the `/dev` folder.
Make a serial connection to it using socat: 

```bash
sudo socat - /dev/ttyUSB1,rawer,b115200,crnl
```

`rawer` makes terminal pass input and output almost unprocessed and turns off echo, `b115200` sets the baudrate to 115200 and `crnl` sets up correct line termination.

Now you should have a serial connection to your target device, where `bash` commands can be issued.

### Changing Shell 
As default the Linux installation uses `sh` shell. 
Many prefer the `bash` shell as it provides useful features such as tab completion and command history.
Changing to the `bash` shell is done and specifying it as login shell is done:

```bash
chsh -s /bin/bash
```

### Creating a new User

It is not advisable to run all commands as root, so we will create a new user and add it to the `sudo` group:

```bash
useradd -m -d /home/<user> <user>
passwd <user>
adduser <user> sudo
login <user>
```

### SSH

 `openssh-client` is installed on the device and the device can now be reached from your host computer by connecting the Ethernet cable (remember to have same IP address range) and running:

```bash
ssh <user>@192.168.137.2
```

Now you should have access to your platform.
Have fun :)


***
Maintainers: 

Thomas Søndergaard Christensen <thsc@mmmi.sdu.dk> 