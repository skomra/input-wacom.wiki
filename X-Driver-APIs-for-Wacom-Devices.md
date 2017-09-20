### Finding Wacom Devices ###
To work with X level events from a Wacom tablet you'll need to first see which tablet devices are available. To do this we'll just use <code>XIQueryDevice()</code> with the <code>XIAllDevices</code> const value. 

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

<pre>
    device: 16 event type: 17
 raw valuator 0: 21519.000000
 raw valuator 1: 11600.000000
 raw valuator 2: 65536.000000
 raw valuator 3: 16.000000
 raw valuator 4: 12.000000
 raw valuator 5: -900.000000
</pre>