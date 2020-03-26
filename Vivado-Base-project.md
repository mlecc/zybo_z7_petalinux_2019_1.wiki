#### Preface
Embedded Linux runs solely on the Zynq Processing System (PS), which is a hard-core processor in the silicon. 
Therefore, you really don't even need any Programmable Logic to get linux up and running on the Zynq.
That's it, tutorial over, said every other embedded linux tutorial ever made for Zynq. Why?! Why is every fricken tutorial on the internet about the simplest possible thing you could do, and not even use the FPGA? This isn't an Arduino tutorial, this is about FPGAs. Don't worry, we aren't writing any HDL today, remember, this is about getting the functional foundation of our project up and running, multi-core embedded linux, with an efficient way of debugging and updating functionality, that works. I am OCD about every little thing that keeps me from operating at 110%, like wireless keyboards and mice... that 0.000001 second lag just bothers me... Every played a nintendo switch arggggghhhhhhhh!! Anyways, to continue...


This tutorial will create a simple base design
### Vivado base design
Open vivado

``` $ vivado ```

Open vivado in the background

``` $ vivado & ```

Open Vivado in the background in a separate process from the terminal window (you can close the terminal window and Vivado will still run

``` $ (vivado &) ```

If you prefer to not have the excessive vivado log files all over the place, add the -nolog and -nojournal flags

``` $ vivado -nolog -nojournal ```



