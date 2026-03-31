[powervr-devel] Learnings about the SGX530 architecture by building the kernel drivers for an OMAP3 kernel 2.6.32 from scratch
Dr. H. Nikolaus Schaller hns at goldelico.com
Tue Sep 11 15:34:21 VET 2012

    Previous message: [powervr-devel] Project resources
    Next message: [powervr-devel] Learnings about the SGX530 architecture by building the kernel drivers for an OMAP3 kernel 2.6.32 from scratch
    Messages sorted by: [[ date ]](https://web.archive.org/web/20140709084721/http://listas.gnu.org.ve/pipermail/powervr-devel/2012-September/date.html#36) [[ thread ]](https://web.archive.org/web/20140709084721/http://listas.gnu.org.ve/pipermail/powervr-devel/2012-September/thread.html#36) [[ subject ]](https://web.archive.org/web/20140709084721/http://listas.gnu.org.ve/pipermail/powervr-devel/2012-September/subject.html#36) [[ author ]](https://web.archive.org/web/20140709084721/http://listas.gnu.org.ve/pipermail/powervr-devel/2012-September/author.html#36)

Hi all,
I finally succeeded to install the TI SGX SDK on my GTA04 board on a 2.6.32 kernel.

Since the main challenges were lack of consistent documentation especially for such
an older kernel), let me write down some sort of "installation how-to" that did work
and include a description of some of the pitfalls. This all finally helps to understand
the components of a working SGX system.

1. find the right sources
this was quite challenging, since I use a quite old 2.6.32 kernel derived from the
Beagle Board hw-validation kernel. I used this as a starting point because I had
learned some details of the sources, have a working build system and everything
else works fine. So why switch the kernel just to do the first learning steps about SGX
drivers...

The key problem was to find the right SDK version for the DM3730 CPU (SGX530)
that compiles on 2.6.32. Pointers to the latest SDK (v4) can be found everywhere, but
is not compatible to 2.6.32 any more. Here it is for reference:

	[http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/gfxsdk/latest/index_FDS.html](https://web.archive.org/web/20140709084721/http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/gfxsdk/latest/index_FDS.html)

The first attempt was to start with the pvr driver of the OpenPandora which shares
many design decisions with the Beagle Board and therefore the GTA04. But
that failed to compile. And the list of errors appeared to be too long to be fixed.

The next attempt was to take the SDK package I did find here:

	[http://gitorious.org/rowboat/ti_android_sgx_sdk/trees/master](https://web.archive.org/web/20140709084721/http://gitorious.org/rowboat/ti_android_sgx_sdk/trees/master)

After some unpacking and fiddling with the Makefile I was finally able to compile
a driver that was probed and loaded by the kernel. It even did present some
/dev/pvrsrvkm but nothing worked. E.g. trying to cat /proc/pvr/mem did kernel
panic and even segfault the cat command line tool.

Finally, I started to understand that it was an Android version of the SDK, so it does
not work well in a mainline kernel.

After some more weeks of digging through Google results I finally found
a pointer to the latest SDK v3:

	[http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/dvsdk/DVSDK_3_00/latest/index_FDS.html](https://web.archive.org/web/20140709084721/http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/dvsdk/DVSDK_3_00/latest/index_FDS.html)

	locate OMAP35x_Graphics_SDK_setuplinux_3_01_00_06.bin through 'Graphics SDK v3.01.00.06 Link' 

You must register with TI and answer some export license questions.

Then, you must unpack the .bin on some x86 Linux system and answer
some more license questions. After I had done this I could copy the open
source parts to my kernel tree.


2. building and fixing things

The download worked and I could integrate it into my kernel tree. After adding
some Kconfig and Makefile it was possible to compile it well.

But the driver didn't load initially. It turned out that some -D options of the
Makefile for Android are not compatible... After again fixing this, I could load
the driver and cat /proc/pvr/* was fine:

gta04:/usr/local/bin# cat /proc/pvr/version 
Version 1.4.14.2616 (debug) omap_sgx
System Version String: SGX revision = 1.2.5
gta04:/usr/local/bin# 

Just the dmesg did still report some PVR warnings. One turned out to be
some known bug in the sources (a dispatch table is not initialized in order
but a built-in check wants to verify). There was a patch here:

	[https://gitorious.org/bug/linux-bug20/commit/69a231d6b5f26aadf1f62ee1c8463e4bc761678f](https://web.archive.org/web/20140709084721/https://gitorious.org/bug/linux-bug20/commit/69a231d6b5f26aadf1f62ee1c8463e4bc761678f)

Now, the driver did load without errors. Then, I tried to start /usr/local/bin/pvrsrvinit.
The command worked. But did leave another error message in dmesg:

SGXInit: Mismatch in driver and microkernel build options; extra options present in driver: (0x1)
SGXInit: Mismatch in driver and microkernel build options; extra options present in microkernel: (0x210008)

Opening /usr/local/bin/pvrsrvinit in a text editor fortunately revealed the compile options
that were used (I have no idea how and why they are included in this executable).

After fixing some of them (remember I had started with some Makefile for an Android SDK),
the second message disappeared.

And the first one was related to the DEBUG mode. After recompiling again in RELEASE
mode, it worked fine and I was able to initalize the GPU without dmesg errors
or warnings. So it shows that the DEBUG and RELEASE mode of the kernel modules
and the user space parts must also match.

After this, I could still not run the SGX tests because there was still a user-space error message:

PVRSRVEnumerateDeviceClass() returns 0 display device(s)

This means that the driver does not find any framebuffer. Adding printk statements to
the omaplfb driver revealed that it had num_registered_fb == 0. This happened because
the omaplfb driver compiled into the kernel was initialized before the DSS2 framebuffers
are. I tried to compile the PVR drivers as kernel modules and load them through modprobe
but something failed with the Makefile.

So I made them initialize by late_initcall() and then I could run some tests.

As a reference, please find the working (2.6.32) GTA04 kernel tree (the user space
libs and executables are not included for licence reasons but can be derived from the
SDK 3 mentioned above):

	[http://git.goldelico.com/?p=gta04-kernel.git;a=tree;f=drivers/gpu/pvr](https://web.archive.org/web/20140709084721/http://git.goldelico.com/?p=gta04-kernel.git;a=tree;f=drivers/gpu/pvr)


3. Learnings about SDK variants and dependencies

There are many TI/OMAP variants out there and every bit and piece
of an installation must match or the system fails...

a) Firstly there are major releases:
SDK v3 (came out with OMAP3/SGX530)
SDK v4 (apparently for OMAP4/SGX540 but also supports OMAP3/SGX530)

b) Then, there are different versions for mainline Linux and Android kernels.

c) Then, there are minor releases, e.g. 1.2.1 or 1.2.5
This version is encoded in the drivers and libraries and is checked while starting

d) There is a dbg and a rel version of everything and the kernel modules
must be compiled matching the libs/bins i.e.:

gfx_dbg_es3.x/
gfx_rel_es3.x/

e) there are different silicon versions
gfx_rel_es2.x/
gfx_rel_es3.x/
gfx_rel_es5.x/

f) It is also necessary to specify omap3430 (OMAP3530) or omap3630 (DM3730)
for some sources.

This also makes differences between OMAP3530 and DM3730 based systems
(e.g. Beagle Board C vs. Beagle Board XM).

Some details are mentioned and shown in tables here:

	[http://processors.wiki.ti.com/index.php/Graphics_SDK_Quick_installation_and_user_guide](https://web.archive.org/web/20140709084721/http://processors.wiki.ti.com/index.php/Graphics_SDK_Quick_installation_and_user_guide)


4. Learnings about the OMAP/SGX system

Now, what did I learn for our goal of writing a new driver and system for the
PVR/SGX?

There are 3 major components:
a) kernel drivers
b) microkernel
c) libraries

4a. kernel drivers

TI has provided a special bridge driver that apparently is used to initialize
the SGX GPU and takes care about communication between user space
processes and GPU processes. And, it handles memory allocation.

This seems to be specific to the TI-SGX integration so that other non-OMAP
systems may be very different.

The kernel driver is called pvrsrv and provides files:

/dev/pvrsrvkm   -- a device file for communication with the GPU (maybe through ioctls)
/proc/pvr/ -- a directory with additional information like version, memory useage, queue status

These drivers are already open source, so that we don't have to write our own.
Unless we think they are crap and need to be replaced.

4b. microkernel

I call it "microkernel" because the error messages of SGXinit name it in this way.

It appears that the user-space executable /usr/ocal/bin/pvrsgxinit is an ARM
binary that uses /dev/pvrsrvkm to send the microkernel binary into the GPU.

So I think it "contains" the microkernel binary in some packed format. I.e. it is
not a universal downloader for any binary file.

This is one component we have to rewrite from scratch, i.e. our GNU-SGX-microkernel
wrapped into some tool (or by writing a generic "microkernel downloader").

4c. libraries

From inspection of the file names of the shared libraries that are installed on
the device, there appears to be a sever, a compiler and an OpenGL-ES library
(plus some more):

libsrv_um.so
libglslcompiler.so
libGLESv2.so

These are libraries we also have to write to finally get a working OpenGL-ES
system.

Generally I think the architecture can be described as follows:

* there is a binary on the host CPU (OMAP) that installs and initializes the microkernel
   on the SGX GPU (similar to a "firmware" download for a WiFi chip)
* user applications call OpenGL  functions of a OpenGL library
* There is a compiler to translate shader code into GPU code
* and all communication appears to go through /dev/pvrsrvkm

There is a picture that appears to confirm my observations:

	[http://omappedia.org/wiki/Graphics#SGX_software_components](https://web.archive.org/web/20140709084721/http://omappedia.org/wiki/Graphics#SGX_software_components)

5. Next steps

What could be next steps?

* understanding what the kernel driver is doing
* which interfaces it really has and which commands from user space it can process
* how it communicates with the SGX-GPU (there are some interface registers documented for the DM3730)
* understand what the microkernel is and what it is doing, which commands it provides etc.
* start to document some findings on the project wiki ([http://powervr.gnu.org.ve/](https://web.archive.org/web/20140709084721/http://powervr.gnu.org.ve/))

How could this be done?

* inspecting (already) open kernel driver code
* strace
* adding code to the kernel drivers to inspect bytes send between CPU and GPU

I hope this helps to kickstart this project so that some volunteers on this list
can continue from here.

-- hns

https://web.archive.org/web/20140709084721/http://listas.gnu.org.ve/pipermail/powervr-devel/2012-September/000036.html