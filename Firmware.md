Most logic signals on Urukul are routed from and to the EEM connectors via a Xilinx CPLD, which needs to be configured before first use. A pre-built bitstream (urukul.jed) available on the [M-Labs Nix repository](https://nixbld.m-labs.hk/jobset/artiq/urukul). Be sure to get a version appropriate for your hardware version. 

## Flashing
Flashing can be done using a Xilinx-compatable JTAG programmer.  The Digilent [JTAG-HS2](https://reference.digilentinc.com/reference/programmers/jtag-hs2/start), driven by Digilent Adept 2 (JTAG-HS2), is known to work for this purpose (tested using v1.3 hardware under Win10 by Oregon). 

Flashing tools:
* xc3sprog as instructed [here](https://github.com/quartiq/urukul) 
* [Digilent Adept Windows tool](https://store.digilentinc.com/digilent-adept-2-download-only/). 
  Launch Adept 2, select "Initialise Chain" and it should show the CPLD (for v1.3 this is XC2C128). There is then the option to browse for file, select the urukul.jed built for your hardware, and then hit program. 

## Building 

The gateware for Urukul is maintained [here](https://github.com/quartiq/urukul). Xilinx ISE and migen are required. 

`$ git clone https://github.com/quartiq/urukul`

For earlier hardware releases checkout the corresponding git tag. 

`$ git checkout v1.3.1`

To build the drivers, first link path to the Xilinx drivers and then run `build`.

`$ source /opt/Xilinx/14.7/ISE_DS/settings64.sh`

`$ make`

This creates the CPLD gateware in folder `build/urukul.jed`. 
