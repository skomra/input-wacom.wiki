## Overview / Background ##

#### Devices ####

Wacom tablets generally create 3 types of kernel devices: Pen devices, Touch Devices and Pad Devices.

#### Events ####

You get values from a device in the form of events. In the linux kernel source you can find that an input event has the struct format:

<pre>
struct input_event {
	struct timeval time;
	__u16 type;
	__u16 code;
	__s32 value;
};
</pre>

So in Linux, tablet events are interpreted by the kernel and those events are emitted as <code>input_event</code>s. 

Beyond their timestamp, events have three components: types, codes and values. The constants which label the values in an input_event are found in the kernel source tree at <code>include/uapi/linux/input-event-codes.h</code>  (<code>include/uapi/linux/input.h </code> in older kernels).

#### Types ####
Types are broad categories. Here an annotated list of types from input-event-codes.h:

<pre>
#define EV_SYN			0x00 (Sync Events denote event boundaries)
#define EV_KEY			0x01 (Key Events)
#define EV_REL			0x02 (Relative events)
#define EV_ABS			0x03 (Absolute events)
#define EV_MSC			0x04 (Miscellaneous events)
#define EV_SW			0x05 (Switch events)
#define EV_LED			0x11 
#define EV_SND			0x12
#define EV_REP			0x14
#define EV_FF			0x15
#define EV_PWR			0x16
#define EV_FF_STATUS		0x17
#define EV_MAX	0x1f
</pre>

For Wacom tablet devices, <code>EV_KEY</code> events give you information about which type of tool is being used on the tablet (Pen, Eraser, Airbrush etc.). Information about the position of the device is given using <code>EV_ABS</code> events. Some of these include x/y coordanates, and pressure.

#### Codes ####

Codes let you know how to interpret the values you get from the kernel. If you have a Wacom tablet, a quick way to see which event codes it supports is to use the utility evtest, which is available in most Linux distributions. Here is an example list of codes for one tablet:

<pre>
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 272 (BTN_LEFT)
    Event code 273 (BTN_RIGHT)
    Event code 274 (BTN_MIDDLE)
    Event code 275 (BTN_SIDE)
    Event code 276 (BTN_EXTRA)
    Event code 320 (BTN_TOOL_PEN)
    Event code 321 (BTN_TOOL_RUBBER)
    Event code 322 (BTN_TOOL_BRUSH)
    Event code 323 (BTN_TOOL_PENCIL)
    Event code 324 (BTN_TOOL_AIRBRUSH)
    Event code 326 (BTN_TOOL_MOUSE)
    Event code 327 (BTN_TOOL_LENS)
    Event code 330 (BTN_TOUCH)
    Event code 331 (BTN_STYLUS)
    Event code 332 (BTN_STYLUS2)
  Event type 2 (EV_REL)
    Event code 8 (REL_WHEEL)
  Event type 3 (EV_ABS)
    Event code 0 (ABS_X)

    Event code 1 (ABS_Y)

    Event code 2 (ABS_Z)

    Event code 5 (ABS_RZ)

    Event code 6 (ABS_THROTTLE)

    Event code 8 (ABS_WHEEL)

    Event code 24 (ABS_PRESSURE)

    Event code 25 (ABS_DISTANCE)

    Event code 26 (ABS_TILT_X)

    Event code 27 (ABS_TILT_Y)

    Event code 40 (ABS_MISC)

  Event type 4 (EV_MSC)
    Event code 0 (MSC_SERIAL)
</pre>

#### Values ####

Values have a Minimum and a Maximum which can be read from the kernel. Here's the example values for device at code (<code>ABS_X</code>). 

<pre>
  Event type 3 (EV_ABS)
    Event code 0 (ABS_X)
      Value      0
      Min        0
      Max    44704
      Fuzz       4
      Resolution     200
</pre>

#### Getting Events ####

To read the events from a device, we'll open a file descriptor for the device with the path "/dev/input/eventXX" (the path of the tablet in the input directory). 

# Example Code #

### Find Wacom kernel devices ###

>Note: make sure you run all of these kernel code examples as sudo.

The first thing we'll want to do when writing an application that utilizes Wacom devices at the kernel level is to see which devices are available. You'll find the example code to do this in <code>devices.c</code>. <code>devices.c</code> uses EVIOCGNAME to examine the name of each device in <code>/dev/input</code>:
<pre>
                ioctl(fd, EVIOCGNAME(sizeof(name)), name);
</pre>
Then (for our example code purposes) we'll then check if that name starts with "Wacom". We'll use the the path that you find (eg. <code>/dev/input/event5</code>) as a command line argument for the rest of the applications in these kernel code examples. 

Example output:
<pre>
$ sudo ./devices 

/dev/input/event6:    Wacom Intuos Pro M Finger
/dev/input/event6:    Wacom Intuos Pro M Pad
/dev/input/event5:    Wacom Intuos Pro M Pen
</pre>

Notice that one device (here Intuos Pro) usually has three kernel devices associated with it: one each for the Pen, Pad, and Finger. To get events from the physical device you'll have to read events from each kernel device separately.

### Find Supported Events ###
To utilize events from our device, we'll need to know which event codes our device supports.

The example code for this section is <code>supported-event-types.c</code>. 

<pre>
$ gcc -o supported-event-types supported-event-types.c
$ sudo ./supported-event-types /dev/input/event5

</pre>

This program will just display the integer event codes. To find the meaning of these hex constants, see the event code hex constants in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h) in the linux kernel source code. 

The example code loops over each type of event. Inside each type we use an inner loop to check to see if our device supports each particular code:

<pre>
                        for (code = 0; code < KEY_MAX; code++) {
                                if (test_bit(code, bit[type])) {
                                        printf("                Event code %d\n", code);
                                        if (type == EV_ABS)
                                                print_absdata(fd, code);
                                }
			}
</pre>

For example the Wacom Intuos Pro supports (among others) events of type 3 and codes 0,1,2:
<pre>
  ...
  Events of type 3
		Event code 0
			Value   6266
			Min        0
			Max    44704
			Fuzz       4
			Resolution     200
		Event code 1
			Value  16062
			Min        0
			Max    27940
			Fuzz       4
			Resolution     200
		Event code 2
			Value      0
			Min     -900
			Max      899
			Resolution     280
     ...
</pre>
These codes are ABS_X, ABS_Y, and ABS_Z respectively. Use the example code to see the rest of the event types your device supports.

### Reading Kernel Events ###

Now we know which event types and codes our device supports. Next we'll read these events as they stream from the kernel.

To read events from the kernel we can read their file descriptor which is available at <code>/dev/input/eventX</code>, where X is replaced by an integer you found with the "devices" program from the first example program ("Find Wacom kernel devices" above). Again, use this path as a command line argument to the "pressure" executable.

Compile and run pressure.c like this:
<pre>
$gcc -o pressure pressure.c
$sudo ./pressure /dev/input/eventX
</pre>

Here we'll read events in a loop and (for the event types that we select) we'll print each axis event to the console.

<pre>
fd = open(argv[1], O_RDONLY)
while (1) {
	sz = read(fd, events, sizeof(struct input_event) * 128);

	for (i = 0; i < (int) (sz / sizeof(struct input_event)); i++) {

                        printf("%ld.%06ld type %d code %d value %d\n",
                                events[i].time.tv_sec,
                                events[i].time.tv_usec,
                                events[i].type,
                                events[i].code,
                                events[i].value);
                }
}
</pre>

Compile and run pressure.c like this:
<pre>
gcc -o pressure pressure.c
sudo ./event-log /dev/input/eventX
</pre>

The pressure.c program displays the values of X, Y, and Pressure in separate columns. You can find the values of other event codes (tilt etc.) by adding checks for them in the event loop. Their event codes are found in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h).

<pre>
Example output:
...
			y value 14803
						pressure value 1958
x value 13585
			y value 14806
						pressure value 1846
x value 13588
...
</pre>

## Special Cases ##
The previous code examples demonstrate the core of how you would need to read tablet events. The next two examples are more for corner cases or people building a compositor.

### Check Pre-existing Values with ioctls ###

In the first program, we read the value of events as they came to our program from <code>/dev/input</code>. In certain circumstances we'll want to check values from the tablet that existed before we started our application. To do this we'll need to use an ioctl. To be specific, we'll make use of the EVIOCGBIT macro inside an ioctl call. Then we'll check the relevant event codes. Specifically we're looking for the value of input_absinfo.value for the axes we are interested in.

<pre>
for (i = 0; i < ABS_MAX; i++) {
	ioctl(fd, EVIOCGABS(i), &abs_feat)
	printf("existing axis %i value: %d\n", i, abs_feat.value);
}
</pre>

Again the event codes are in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h). The example code is in ioctl.c.  Test out this ioctl code by having the pen in contact with the tablet before you run the application.

<pre>
$ gcc -o ioctl ioctl.c
(place pen in contact with tablet)
$ sudo ./ioctl /dev/input/event5

command output:
Current axes values:
X Axis - 10736 (min:0 max:44704 flat:0 fuzz:4)
Y Axis - 12057 (min:0 max:27940 flat:0 fuzz:4)
....
</pre>

### Check the the tablet mode (LED) ###

Recent Intuos Professional tablets have a mode switch. The mode switch state is show to the user on the hardware with LEDs. To distinguish the mode switch from other LEDs that might be on the tablet, it is best to call these LEDs the mode switch.

To find the current state of the mode switch, we'll need to read from sysfs. Sysfs is a kernel file system where you get information about (among other things) hardware devices.

To do this we'll "simply" search the wacom directory in sysfs. Starting with the <code>/sys/bus/hid/drivers/wacom</code> directory, we'll look for Wacom devices. Actual devices start with the character '0' so we'll examine any entries in the wacom directory that start with the that character. If they do start with zero, we'll see if they have a subdirectory "<code>wacom_led</code>", and in turn read the value of the sysfs file "<code>status_led0_select</code>" file from that subdirectory. Note: Some display tablets have a second file "<code>status_led1_select</code>" which you would also want to read the value of.

> Note: you don't need to be root (sudo) to read from the <code>/sys/bus/hid/drivers/wacom</code> directory

example output:
<pre>
$ gcc -o find-leds find-leds.c
$ ./find-leds 

/sys/bus/hid/drivers/wacom/0003:056A:0315.0003/wacom_led/status_led0_select - value of mode switch=0
/sys/bus/hid/drivers/wacom/0003:056A:0315.0004 - no devices with leds
</pre>