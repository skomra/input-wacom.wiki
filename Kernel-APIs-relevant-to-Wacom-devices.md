>Note: make sure you run all of these kernel code examples as sudo.

### Find Wacom kernel devices ###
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

In the first program, we read the value of events as they came to our program from <code>/dev/input</code>. In certain circumstances we'll want to check values from the tablet that existed before we started our application . To do this we'll need to use an ioctl. To be specific, we'll make use of the EVIOCGBIT macro inside an ioctl call. Then we'll check the event codes that we're interested in. Specifically we're looking for the value of input_absinfo.value for the axes we are interested in.

<pre>
for (i = 0; i < ABS_MAX; i++) {
	ioctl(fd, EVIOCGABS(i), &abs_feat)
	printf("existing axis %i value: %d\n", i, abs_feat.value);
}
</pre>

Again the event codes are in [input-event-codes.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/input-event-codes.h).

### Check the the tablet mode (LED) ###

Most recent Intuos Professional tablets have a mode switch. This mode switch can be used to create extra groups of functions for other parts of the tablet. (reword) To find the current state of the mode switch, we'll need to read from sysfs. Sysfs is ... explain.

Starting with the /sys/bus/hid/drivers/wacom directory, we'll look for Wacom devices. Actual devices start with the character '0' so we'll examine any entries in the wacom directory that start with the that character. If they do start with zero, we'll see if they have a subdirectory "wacom_led", and in turn read the value of the sysfs file "status_led0_select" file from that subdirectory. Note: Some display tablets have a second file "status_led1_select" which you may want to also read the value of.

example output:
<pre>
./find-leds 

/sys/bus/hid/drivers/wacom/0003:056A:0315.0003/wacom_led/status_led0_select - value of mode switch=0
/sys/bus/hid/drivers/wacom/0003:056A:0315.0004 - no devices with leds
</pre>