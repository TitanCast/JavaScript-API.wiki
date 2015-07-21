## The Device Class - a detailed usage

If you haven't already, [click here](https://github.com/TitanCast/JavaScript-API/wiki/Using-the-API) to read about creating a Device. This Wiki page will guide you through how to use the Device class properly.

###After creating a device...

After you have created your `TitanCastDevice`, you need to know how to listen out for certain events. Fortunately, you can attach and detach event listeners easily using the *on* and *off* functions in your Device. For example:

```
// Attaching a listener
myDevice.on( "someEvent", function() {
    // someEvent was triggered
} );

//Detaching a listener
myDevice.off( "someEvent" );
```

###The Events:
####*sentRequest*

This event is triggered when a request to connecting with the Device has been sent. This is useful for telling the user they should check their device and accept the request.

####*connectAccept*

This event is triggered when the device has accepted the request to connect.

####*connectReject*

This event is triggered when the request to connect was rejected.

####*connectionClosed*

This event is triggered when the connection to the device is closed. This can be triggered at anytime upon initial connection to the device, for example in the connection request screen or during the actual casting.

####*connectionError( error )*

This event is triggered when there is an error with connection to the device. It would be a WebSocket error, and the `error` parameter is passed to the attached listener.

####*customData( data )*

This event is triggered when custom data from the app is received. The `data` parameter is passed to the attached listener. For example, if the application received `custom_data `*`apple banana`*, the attached listener would be passed `["apple", "banana"]`

####*accelerometerData( data )*

This event is triggered when accelerometer data is received from the app. The attached listener would be passed data in a format such as:
```
{
    x : 1.23,
    y : 1.23,
    z : 1.23
}
```

To find more on understanding the Accelerometer, [look here.](http://developer.android.com/guide/topics/sensors/sensors_motion.html)

####*viewLoaded*

This event is triggered when the application has loaded the controller sent to it. It's generally safe to start running your initial methods here rather than on the `connectAccept`.

work in progress, check later.