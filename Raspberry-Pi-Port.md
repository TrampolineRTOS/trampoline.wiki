Port in progress

<h1> Raspberry Pi 2 Bare Metal Programming </h1>

The purpose of this application is to understand the behavior of the [Raspberry Pi 2] [rpi2] for a bare metal application.
You can find useful information in the [forum] [rpi2forum] dedicated to [bare metal] [rpi2forumbaremetal] applications for Raspberry Pi boards.
The application tests the starting mode of the Raspberry Pi 2 and then switch to SYS mode.
This application will blink both leds () using an IRQ and call an exception (svc) one time inside which it will increment a variable.

*   [Overview](#overview)
*   [Approach](#how)
*   [Description of material](#material)
    *   [Cortex-A7 processor](#material_cortex-a7)
    *   [Broadcom BCM2836](#material_bcm2836)
    *   [Raspberry Pi 2](#material_rpi2)
*   [Bootloader](#bootloader)
    *   [](#)
*   [Application](#app)
    *   [](#)
*   [References](#ref)

<h2 id="overview"> Overview </h2>

<h2 id="how"> Approach </h2>

Our objective is to launch a simple bare metal application able to :

*   Run standalone,
*   Trigger interrupts,
*   Trigger exceptions such as Supervisor Call (SVC) used for calling OS services,
*   Run in User space and Supervisor space (for OS services).

We will see in the [description of the Raspberry Pi 2] (#rpi2) that this board is not so easy to use ofr bare metal programming. We will need a bootloader in order not to save a lot of time plugging and unplugging the sdcard of the board.

The bootloader will offer services for :

*   Download a software through UART,
*   Launch a software,
*   Observe memory.

<h2 id="material"> Description of material </h2>

<h3 id="material_cortex-a7"> Cortex-A7 processor </h3>

The Cortex-A7 processor implements the ARMv7-A architecture. It can have up to 4 processors in a single device.

<h4 id=""> Modes </h4>

<h4 id=""> Security Extension </h4>

<h4 id=""> Boot sequence </h4>

The Cortex-A7 starts in Supervisor mode in the Secure state [Technical Reference Manual, §3.4.1] [TecRefMan]. 


<h3 id="material_bcm2836"> Broadcom BCM2836 </h3>


<h3 id="material_rpi2"> Raspberry Pi 2 </h3>

The Raspberry Pi 2 uses a [Broadcom chip BCM2836] [bcm2836] which is a quad-core Cortex-A7 cluster. You must have a look to both BCM2836 processor and BCM2835 processor documentations for peripherals. Indeed you'll find a lot of information into the documentation of the BCM2835 for peripherals that are the same for BCM2836. The only difference is the base address for peripherals.

I/O Peripherals

*   BCM2835
    *   VC CPU Bus Address = 0x7E000000
    *   ARM Physical Addresse = 0x20000000

*   BCM2836
    *   VC CPU Bus Address = 0x7E000000
    *   ARM Physical Address = 0x3F000000


The physical peripherals' base address for BCM2835 is 0x, and virtual corresponding address is 0x7e200000.

The physical peripherals' base address for BCM2836 is 0x3F000000, and virtual corresponding address is 0x7e000000.

<h4 id="">  </h4>

<h4 id=""> Boot sequence </h4>


<h4 id=""> Peripherals </h4>

<h2 id="bootloader"> Bootloader </h2>

<h2 id="app"> Application setting up </h2>

<h3 id="app_startup"> Startup code </h3>



<h2 id="ref"> References </h2>

<h3 id="raspberry"> Raspberry </h3>

[Raspberry Pi 2] [rpi2]

[rpi2]: https://www.raspberrypi.org/products/raspberry-pi-2-model-b/

[Documentation for Raspberry Pi 2] [rpi2Doc]

[rpi2Doc]: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2836/README.md

[Documentation for Raspberry Pi] [rpiDoc]

[rpiDoc]: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/README.md

[Raspberry Pi forum] [rpi2forum]

[rpi2forum]: https://www.raspberrypi.org/forums/

[Raspberry Pi forum section Programming, Bare metal] [rpi2forumbaremetal]

[rpi2forumbaremetal]: https://www.raspberrypi.org/forums/viewforum.php?f=72&sid=2e207f9653147b87e307f2bc67ec8243

<h3 id="arm"> ARM </h3>

[Cortex™-A7 MPCore™ Technical Reference Manual
Revision: r0p5] [TecRefMan]

[TecRefMan]: http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0464f/index.html

[ARM Architecture Reference Manual ARMv7-A and ARMv7-R edition
Issue C] [ArcRefMan]

[ArcRefMan]: http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0406c/index.html

<h3 id="broadcom"> Broadcom </h3>

[Documentation for BCM2836] [bcm2836]

[bcm2836]: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2836/QA7_rev3.4.pdf

[Documentation for BCM2835] [bcm2835]

[bcm2835]: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf

<h3 id="web"> Other web references </h3>
