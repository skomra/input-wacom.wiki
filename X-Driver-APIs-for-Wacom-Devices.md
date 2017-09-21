> Note: that this guide is based in part on Peter Hutterer's [xi2 recipes](https://www.google.com/search?client=ubuntu&hs=8Zi&channel=fs&q=xi2+recipes+site:http://who-t.blogspot.com&spell=1&sa=X&ved=0ahUKEwj1oajw_I7WAhWDxYMKHcumAEQQvwUIJSgA&biw=1535&bih=1071).

### Finding Wacom Devices ###

The example code for this section is <code>xinput-list-wacom-devices.c</code>. 

To work with X events from a Wacom tablet you'll need to first see which tablet devices are available. To do this we'll just use <code>XIQueryDevice()</code> with the <code>XIAllDevices</code> const value. 

<pre>
        devices = XIQueryDevice(display, XIAllDevices, &ndevices);

        for (i = 0; i < ndevices; i++) {
                device = devices[i];

                if (strncmp("Wacom", device.name, 5) != 0)
                        continue;

                printf("id: %d - %s \n", device.deviceid, device.name);
        }

</pre>

Then, for our purposes here, we'll just check to see if the <code>device.name</code> begins with Wacom.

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

Our next demo application we will focus on getting events from the Pen stylus device (id 16 above). As an example method of getting device events, this approach can easily be extended to the other device types.  

To work with the X Server we'll need to first get the display and then create an X window with XCreateSimpleWindow.

<pre>
	dpy = XOpenDisplay(NULL);
        Window win = XCreateSimpleWindow(dpy, DefaultRootWindow(dpy), 0, 0, 1200,
                800, 0, 0, WhitePixel(dpy, 0));
</pre>

> old: To get the X events for this Wacom Pen device we'll find a device that ends with the word "stylus" (similar to the string matching used above). Once we have located the stylus device we will set the deviceid on our XIEventMask with it.

Next, to get events well want to select a device to get the events from. To find a Wacom device we'll iterate over the X server's list of devices until we find a device that ends with the substring "stylus". 

Note there are other (better) ways to find the stylus and this method will only find the last stylus. You'll want to do more sophisticated device selection in your application.

To get the list of devices we'll call XIQuerryDeivce with the display, the constant XIAllDevices, and an int which will serve as a return value for the number of devices.

Our event mask requests XI_RawMotion events so we'll also set that part of the mask here as well:

<pre>
        stylus  = find_stylus(dpy, XIAllDevices);
        if (stylus)
                mask.deviceid = stylus;
...
        XISetMask(mask.mask, XI_RawMotion);

        XISelectEvents(dpy, DefaultRootWindow(dpy), &mask, 1);
</pre>

After that we send the mask to <code>XISelectEvents()</code> and register for events on the <code>DefaultRootWindow</code>.

Now that we've requested the events we just need to process them once they are sent to us. We'll read the events in a loop.

<pre>
    while(1) {
        XGenericEventCookie *cookie = &ev.xcookie;

        XNextEvent(dpy, &ev);
        if (cookie->type != GenericEvent ||
            cookie->extension != xi_opcode ||
            !XGetEventData(dpy, cookie))
            continue;

        if (cookie->evtype == XI_RawMotion)
                print_rawmotion(cookie->data);

        XFreeEventData(dpy, cookie);
    }

</pre>
> Note: These events make use of the [Xlib cookie](http://who-t.blogspot.com/2009/07/xlib-cookie-events.html).


Here is a single example event output by this program:

<pre>
 device: 16 event type: 17
 raw valuator 0: 21519.000000
 raw valuator 1: 11600.000000
 raw valuator 2: 65536.000000
 raw valuator 3: 16.000000
 raw valuator 4: 12.000000
 raw valuator 5: -900.000000
</pre>

### Device info ###

To know what these valuators represent we'll need to take a step back and look at how we get the device information for this device.

Once we've selected a device to monitor we'll check the labels for its valauators. To do this we'll check the label of each XIValuatorClass in a loop.  For most common devices you should see Absolute X, Absolute Y, Absolute Pressure, Absolute Tilt X, Absolute Tilt Y, and Absolute Wheel (The Wheel valuator is only used by certain styli. 

Finally we'll read the read the values of the valuators as the device is moved around on the tablet. To read a tablet event, we'll need to get the XEvent cookie. 

XGenericEventCookie *cookie = &ev.xcookie;

Once we have the cookie we'll parse and display the valuators that are in the cookie's XIRawEvent data:

<pre>
    for (i = 0; i < event->valuators.mask_len * 8; i++) {
        if (XIMaskIsSet(event->valuators.mask, i)) {
            printf(" raw valuator %d: %f\n", i, *valuator);
            valuator++;
        }
    }
</pre>

### Touch ###

For touch, we can use almost exatly the same method. In the code for the pen we'll just substitute "touch" for "stylus". The valuators available from the a touch device on an opaque tablet are 'Abs X' and 'Abs Y'. 

### Pad Events ###

For pad, if you wanted to directly read button presses you'd have to have the compositor ungrab the pad device, the feasability of this is low for applications distributed to users. It would be more realistic when the OS is controlled by the develoer. GNOME for example maps the ExpressKeys to keys and key combinations. 

The ExpressKey ring's valuators will be available with the "Abs Wheel" valuator. The Wheel has a resolution of 1 and a range of 0-71. Pad strips are available on a few devices in the same manner.