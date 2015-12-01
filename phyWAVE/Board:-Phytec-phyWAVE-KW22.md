## Manufacturer
Designed and produced by PHYTEC Messtechnik GmbH, D-55129 Mainz.
## Components

| MCU [MKW22D512](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KW2x) 	| CM4, 32-bit, 64kB RAM |
|-------|-----------------------------------|
| Light| ([TCS3772 Color Light-to-Digital Converter](http://ams.com/jpn/content/download/291143/1065677/file/TCS3772_Datasheet_EN_v1.pdf)) |
| Pressure |  ([MPL3115A2](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MPL3115A2)) |
| Tri-axis accelerometer | ([MMA8652FC](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MMA8652FC)) |
| Tri-axis magnetometer | ([MAG3110FCR1](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MAG3110)) |
| IR-Termopile Sensor |([TMP006](http://www.ti.com/product/tmp006)) |
| Humidity Sensor |([HDC1000](http://www.ti.com/product/hdc1000)) |
| RGB-LED | |
| Capacitive Button | |
| 1x User-Button | |
| Integrated IEEE802.15.4(2006)-compliant radio at 2.4 GHz, 250kBit/s | Support for dual PAN ID mode |

## Layout / Hardware
phyWAVE-A-Eval-Board with equipped phyWAVE-KW22 processor/radio-module.

![Phytec PBA-D-01 PhyWave](https://github.com/jremmert-phytec-iot/Pictures_Phytec_IOT/blob/master/EvalBoard_2.png)
### Details
The PCB-pieces with the mounted sensors can be separated from the eval-board to capture sensor-values from specific spatial points.

## Implementation Status

| Device	| ID		| Supported	| Comments	|
|:------------- |:------------- |:------------- |:------------- |
| MCU		| [MKW22D512](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KW2x) 		| yes | [mainline](https://github.com/RIOT-OS/RIOT/pull/2265) |
| Low-level driver | GPIO	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328)|
|		| PWM		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328)|
|		| UART		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328)|
|		| I2C		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328)|
|		| SPI		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328) |
|		| USB		| no		||
|		| RTT		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328) |
|		| RNG		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328) |
| 		| Timer		| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2328) |
| Radio Chip	| integrated	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2756) |
| Humidity Sensor	| HDC1000	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2070) |
| Pressure Sensor	| MPL3115A2	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2123) |
| Accelerometer	| MMA8652FC	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2119) |
| Magnetometer	| MAG3110FCR1	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2121) |
| Light Sensor	| TCS3772	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/3135) |
| IR-Termopile Sensor	| TMP006	| yes		| [mainline](https://github.com/RIOT-OS/RIOT/pull/2148) |
| Capacitive Button	| PCB	| no		| planned |
| USB device support	| integrated	| yes		| [WIP](https://github.com/RIOT-OS/RIOT/pull/3890)|

## Toolchains

See [ARM Family](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM)

Working:
* [arm-none-eabi-gcc](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM#gcc-arm-embedded-toolchain)

## Debugging
In order to program (flash) and debug the node you need [OpenOCD](http://openocd.sourceforge.net/) and an ARM version of gdb (`arm-none-eabi-gdb`), which provided by most toolchains. Most Linux distributions provide also a package for OpenOCD. The required configuration files are provided by RIOT. Since version 0.9 of OpenOCD the target microcontroller MKW22D512 is supported. The following section describes how to install OpenOCD and set up a gdb-debugging session.

### Setup the Environment
The debugging setting consists of openocd and GDB. Additionally one can use CGDB frontend for GDB or Nemiver (`sudo yum install nemiver`) for a more fancy looking.<br> 
* Various libraries:<br>
Command for installing them in Ubuntu 14.04:<br>
`sudo apt-get install gcc libudev-dev libusb-1.0-0-dev libfox-1.6-dev autotools-dev autoconf  automake libtool gdb-arm-none-eabi gcc-arm-none-eabi cgdb libhidapi-hidraw0 libusb-dev libhidapi-dev libhidapi-hidraw0-dbg`<br>
Command for installing them in Fedora 21 /CentOS 7:<br>
`sudo yum install libudev-devel libusb-devel fox autoconf automake libtool cgdb hidapi-devel libftdi-devel systemd-devel arm-none-eabi-gdb arm-none-eabi-gcc arm-none-eabi-newlib`<br>
ATTENTION: Caused by a BUG in Fedora 21 arm-none-eabi-gcc the provided Toolchain from the Repository isn't able to build RIOT-OS (and a lot more of THUMB-Code Projects) properly! Better use Linaro Toolchain or Toolchain from https://launchpad.net/gcc-arm-embedded. You have to export the Path into your $PATH or e.g. edit your ~/.bashrc file.<br>
For building openOCD you might need (Fedora 21 / CentOS 7):<br>
`sudo yum install mpfr-devel flex gmp-devel libmpc-devel texinfo bison ncurses-libs ncurses-devel expat expat-devel make gcc gcc-c++ `<br>

Install openocd (0.9.0-dev-00209-gc3ec194) with the following steps:
<pre>
clone git://git.code.sf.net/p/openocd/code
git checkout c3ec194
./bootstrap
./configure --enable-cmsis-dap
make
sudo make install
</pre>

Add hidraw permissions:
* Open /etc/udev/rules.d/99-hidraw-permissions.rules and append:
<pre>
`KERNEL=="hidraw*", SUBSYSTEM=="hidraw", MODE="0664", GROUP="plugdev"
ls -l /dev/hidraw*`
</pre>
* Reattach the USB-target in order to accept the changes for the CMSIS-DAP USB debugger.

### Debug Steps

 * Build RIOT for the phyWAVE (pba-d-01) board <br>
Navigate to the appropriate application inside the RIOT folder structure you want to build. Build, debug or flash with:
<pre>
BOARD=pba-d-01-kw2x make
BOARD=pba-d-01-kw2x make flash
BOARD=pba-d-01-kw2x make debug
BOARD=pba-d-01-kw2x make reset
BOARD=pba-d-01-kw2x make term (to start the terminal connection to the board)
</pre>
Attention: In Fedora it is possible that you have to install pyserial:
<pre>
sudo yum install pyserial
</pre>
It is possible if you are using Fedora that your OpenOCD cannot connect to your Board, if so, try:
<pre>
sudo groupadd plugdev
sudo usermod -aG plugdev YOURUSERNAME
sudo usermod -aG dialout YOURUSERNAME
sudo reboot
</pre>
If you want to use the fancy Nemiver for debugging you have to edit the following files in the shown way:
<pre>
.../boards/pba-d-01-kw2x/dist/gdb.conf :<br>
target extended-remote:3333<br>
.../boards/pba-d-01-kw2x/dist/debug.sh :<br>
if [ "$retval" == "$unlocked_fcfield" ]; then
echo -e "Flash configuration tested...${green} [OK]${NC}"
#arm-none-eabi-gdb -tui --command=${1} ${2}
#cgdb -d arm-none-eabi-gdb --command=${1} ${2}
arm-none-eabi-gdb --batch  --command=${1} ${2}
nemiver --remote=localhost:3333 --gdb-binary="$(which arm-none-eabi-gdb)" ${2}
</pre>

### Important hints

#### Missleading openocd terminal print
When perform "BOARD=pba-d-01 make flash" and the target is getting flashed, openocd prints the following message: 
 <pre>
flash configuration field erased, please reset the device
</pre>
Do not reset the device, the terminal print is missleading!!! <br>
If you disconnect the target or shutting down openocd during flash the target will be locked!!

#### Check for fitting .elf file

To prevent the risk of device locking, there is a automatic test that validates if the .elf-file was built with a fitting board-configuration. This automatic test is executed when perform  "make debug" or "make flash". <br>
The successful test is indicated before flash or debug with the following print:
 <pre>
Flash configuration tested... [OK]
</pre>
If the test fails, the flash or debug process will abort.

### Reflash the target in case of an empty or wrong image

If the target-flash is empty or there is a wrong config loaded to the flash, openocd won't work in the described way above. One can fix this following:<br>
* push and hold reset and start openocd in the RIOT-application build-directory.
 <pre>
openocd -f ../../boards/pba-d-01-kw2x/dist/openocd.cfg
telnet localhost 4444
reset halt
</pre>
* release reset
 <pre>
flash write_image erase examples/hello-world/bin/pba-d-01/hello-world.elf
</pre>