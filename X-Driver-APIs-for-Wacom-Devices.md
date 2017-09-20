### Finding Wacom Devices ###
(xinput list wacom devices.c)

To work with X level events from a Wacom tablet you'll need to first see which tablet devices are available. To do this we'll just use <code>XIQueryDevice()</code> with the <code>XIAllDevices</code> const value. 

<pre>
        devices = XIQueryDevice(display, XIAllDevices, &ndevices);

        for (i = 0; i < ndevices; i++) {
                device = devices[i];

                if (strncmp("Wacom", device.name, 5) != 0)
                        continue;

                printf("id: %d - %s \n", device.deviceid, device.name);
        }

</pre>

Then, for our purposes, we'll just check to see if the <code>device.name</code> begins with Wacom.

<pre>
$ gcc -o xinput-list-wacom-devices xinput-list-wacom-devices.c -lX11 -lXi
$ ./xinput-list-wacom-devices 
id: 16 - Wacom Intuos Pro M Pen stylus 
id: 17 - Wacom Intuos Pro M Pen eraser 
id: 18 - Wacom Intuos Pro M Pen cursor 
id: 19 - Wacom Intuos Pro M Pad pad 
id: 20 - Wacom Intuos Pro M Finger touch
</pre>

As you can see <code>XIQueryDevice</code> lets us know what Wacom devices we have available. In this case the Intuos Pro has a stylus, eraser, cursor, pad and touch.

### Getting X Events ###

Our next demo application we will focus on getting events from the Pen stylus device (id 16 above). This approach can easily be extended to the other device types.  

To get the X events for a Wacom device we'll 

<pre>
 device: 16 event type: 17
 raw valuator 0: 21519.000000
 raw valuator 1: 11600.000000
 raw valuator 2: 65536.000000
 raw valuator 3: 16.000000
 raw valuator 4: 12.000000
 raw valuator 5: -900.000000
</pre>