The gateware for Urukul is maintained [here](https://github.com/quartiq/urukul). Xilinx Vivado and migen are required. A JTAG programmer is required; the [Digilent JTAG-HS2 Programmer](https://store.digilentinc.com/jtag-hs2-programming-cable/) is reported to work.

`$ git clone https://github.com/quartiq/urukul`

For earlier hardware releases checkout the corresponding git tag. 

`$ git checkout v1.3.1`

To build the drivers, first link path to the Xilinx drivers and then run `build`.

`$ source /opt/Xilinx/14.7/ISE_DS/settings64.sh`

`$ make`

This creates cpld gateware in folder `build/urukul.jed`. 

To flash the Urukul, power the board via EEM to Kasli and connect JTAG-HS2 programmer to board. Instructions for doing this in linux using `xc3sprog` are [here](https://github.com/quartiq/urukul)  but a much easier method is to [install](https://store.digilentinc.com/digilent-adept-2-download-only/) the Digilent Adept 2 driver on windows 

Launch Adept 2, select "Initialise Chain" and it should show the CPLD (for v1.3 this is XC2C128). There is then the option to browse for file, select the urukul.jed built for your hardware, and then hit program - takes 10s and its done.