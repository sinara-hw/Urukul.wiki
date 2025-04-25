The functionality of Urukul in an ARTIQ ecosystem is implemented in gateware (called "firmware" here) that runs on an FPGA on Urukul PCB and a stack of software+firmware+gateware that's part of the ARTIQ stack. 

The [original firmware](https://github.com/quartiq/urukul) was developed by [Quartiq](https://github.com/quartiq) and many Issues related to its early development are documented there. The [modern firmware](https://git.m-labs.hk/M-Labs/urukul-pld) fork is maintained by M-Labs. 

Implementation and functionality are documented in the [CPLD source code](https://git.m-labs.hk/M-Labs/urukul-pld).

# Versions

The compatibility mapping between Urukul hardware and latest release-tagged QUARTIQ bitstreams is as follows. The (*) symbol denotes an untested configuration. 

| Hardware Version| CPLD Version ([git tag](https://git.m-labs.hk/M-Labs/urukul-pld/tags))| CPLD __proto_rev__ |
|-----------|------|----------|
|v1.0            | v1.3.1        |  0x8               |
|v1.1            | v1.3.1        |  0x8                |
|v1.2            | v1.3.1        |   0x8               |
|v1.3            | v1.3.1        |   0x8               |
|v1.4            | v1.4.0        |   0x8               |
|v1.4            | master        |   0x9               |
|v1.5            | v1.4.0        |   0x8               |
|v1.5            | master(*)     |   0x9               |

The CPLD gateware contains a [register](https://github.com/quartiq/urukul/blob/70852006ebd2d2cd40abff3034745e8b1bf6d56f/urukul.py#L156) called `proto_rev` that is incremented for breaking changes in the CPLD register layout. At runtime ARTIQ checks if the CPLD `artiq_rev` is supported. Starting [3/13/2018](https://github.com/m-labs/artiq/blame/37a0d6580bb545c88ce10713152f699adb6ea556/artiq/coredevice/urukul.py#L77) ARTIQ requires  `proto_rev = 0x08`. Earlier versions of ARTIQ require earlier versions of the CPLD gateware with different values of `proto_rev`. 

Starting 4/2025 ARTIQ [supports](https://github.com/m-labs/artiq/pull/2657) a [new variant](https://github.com/quartiq/urukul/pull/12) of the firmware that adds additional functionality -- 4/25/2025 not yet pushed to master. The new variant requires `proto_rev = 0x9`. This permits individual more granular control of the following for each of the four DDSs on Urukul.  
* PROFILE
* IO_UPDATE
* OSK
* DRCTRL
* DRHOLD
* ATT_EN
This enables advanced features like the built-in digital ramp generator (DRG) and output shaped keying (OSK). The script [test_ad9910_waveform.py](artiq/test/coredevice/test_ad9910_waveform.py) is a demo (see [video](https://youtu.be/GHZwISMB3ws)). 

Note that ARTIQ emits the error `Urukul proto_rev mismatch` if the CPLD register can't be read as is the case if the EEM connectors are ordered incorrectly.

# DIP Switch
SW1 is a configuration-dependent dip switch.  


|DIP [1234]|Configuration|   
|------|-------------|
|```[0000]```| default for firmware in this repository|
|```[1100]```| SuServo|

# Flashing
Flashing can be done using a Xilinx-compatable JTAG programmer such as the Digilent [JTAG-HS2](https://reference.digilentinc.com/reference/programmers/jtag-hs2/start). The follow software tool chains are compatible with the JTAG-HS2. 

## Flashing with Digilent Adept Windows tool
* [Digilent Adept Windows tool](https://store.digilentinc.com/digilent-adept-2-download-only/). 
  Launch Adept 2, select "Initialise Chain" and it should show the CPLD (for v1.3 this is XC2C128). There is then the option to browse for file, select the urukul.jed built for your hardware, and then hit program. 

## Flashing with x3cprog

The following instructions are for Linux. Copy the map file [xc2c128.map](https://github.com/sinara-hw/Urukul/blob/master/xc2c128.map) to your machine. 

Install x3cprog on your Linux machine. [This](http://mirror.ip-projects.de/ubuntu/pool/universe/x/xc3sprog/) repository has a .deb compatible with Ubuntu 18.04.

Confirm that the JTAG-HS2 adapter is recognized by your system kernel.

    $ dmesg  
    usb 1-10.3.4: New USB device found, idVendor=0403, idProduct=6014, bcdDevice= 9.00  `

Confirm that the JTAG-HS2 adapter is recognized by x3cprog

    $ xc3sprog -c jtaghs2 -v  
                           
    Cable jtaghs2 type ftdi VID 0x0403 PID 0x6014 Desc "Digilent USB Device" dbus data e8 enable eb cbus data 00 data 60
    Using Libftdi, Using JTAG frequency   6.000 MHz from undivided clock
    No JTAG Chain found

Connect JTAG-HS2 to the Urukul JTAG port. Apply power to the Urukul EEM. 

    $ xc3sprog -c jtaghs2 -v 
    Cable jtaghs2 type ftdi VID 0x0403 PID 0x6014 Desc "Digilent USB Device" dbus data e8 enable eb cbus data 00 data 60
    Using Libftdi, Using JTAG frequency   6.000 MHz from undivided clock
    JTAG chainpos: 0 Device IDCODE = 0x16d8c093	Desc: XC2C128_TQ144
    JTAG loc.:   0  IDCODE: 0x16d8c093  Desc:                  XC2C128_TQ144 Rev: A  IR length:  8
    USB transactions: Write 6 read 3 retries 0

Flash 

    $ xc3sprog -c jtaghs2 -v -p 0 urukul.jed -m xc2c128.map
    Cable jtaghs2 type ftdi VID 0x0403 PID 0x6014 Desc "Digilent USB Device" dbus data e8 enable eb cbus data 00 data 60
    Using Libftdi, Using JTAG frequency   6.000 MHz from undivided clock
    JTAG chainpos: 0 Device IDCODE = 0x16d8c093	Desc: XC2C128_TQ144
    Programming row  81                                        
    Verify: Success                                        
    USB transactions: Write 421 read 417 retries 899


# Building Gateware

The gateware for Urukul is maintained [here](https://github.com/quartiq/urukul). Xilinx ISE and migen are required. 

`$ git clone https://github.com/quartiq/urukul`

For earlier hardware releases checkout the corresponding git tag. 

`$ git checkout v1.3.1`

To build the drivers, first link path to the Xilinx drivers and then run `build`.

`$ source /opt/Xilinx/14.7/ISE_DS/settings64.sh`

`$ make`

This creates the CPLD gateware in folder `build/urukul.jed`. 
