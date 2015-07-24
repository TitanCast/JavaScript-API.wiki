## The Device Class - a detailed usage

If you haven't already, [click here](https://github.com/TitanCast/JavaScript-API/wiki/Using-the-API) to read about creating a Device. This Wiki page will guide you through how to use the Device class properly.

###After creating a device...

After you have created your `TitanCastDevice`, you need to know how to listen out for certain events. Fortunately, you can attach and detach event listeners easily using the *on* and *off* functions in your Device. For example:

```js
// Attaching a listener
myDevice.on( "someEvent", function() {
    // someEvent was triggered
} );

// Detaching a listener
myDevice.off( "someEvent" );
```
---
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
```js
{
    x : 1.23,
    y : 1.23,
    z : 1.23
}
```

To find more on understanding the Accelerometer, [look here.](http://developer.android.com/guide/topics/sensors/sensors_motion.html)

####*viewLoaded*

This event is triggered when the application has loaded the controller sent to it. It's generally safe to start running your initial methods here rather than on the `connectAccept`.

---

###The Methods:

To call a function/method on a device, just do:
*`myDevice.method()`*

####*enableAccelerometer()*
This will enable the accelerometer on the device. After the accelerometer has been enabled, you should start receiving accelerometer data which you can listen for using the `accelerometerData` event listener.

####*disableAccelerometer()*
This will disable the accelerometer on the device - which is disabled by default to stop battery drain. After it has been disabled, you will stop receiving accelerometer data.

####*setAccelerometerSpeed( speed )*
This will increase the speed at which the accelerometer updates, thus providing accelerometer data faster. The values for the speed are:
* *`fastest`* - this will provide accelerometer data the fastest. You can expect around 100 - or even more - updates per second.

* *`game`* - this will provide accelerometer data suitable for games. This can match the speed of `fastest` in most cases.

* *`ui`* - this will provide accelerometer data at the slowest speed. It is used when detecting when to change orientation on an android device.

> Tip - if you wish, you can refer to the `AccelerometerSpeed` global variable instead of passing in a string. For example, `setAccelerometerSpeed( AccelerometerSpeed.FASTEST )` would be synonymous to `setAccelerometerSpeed( "fastest" )`

####*setOrientation( orientation )*

This will set the device's orientation - e.g. *`landscape`* or *`portrait`*. This is *very* useful if you want to make sure that your casted content is displayed properly. Valid orientation values are:
* `portrait`
* `landscape`
* `reverse_portrait`
* `reverse_landscape`

---

###Properties and Values

The Device class/object also has some properties and values. They can be accessed like this: `myDevice.abc`.

####*connectionState*

This is a value found in `ConnectionStates`, and represents which state of connection the device is in, such as not connected, which indicates that a request has not been sent, awaiting response, which indicates a request has been sent but has not yet been confirmed and connected, which indicates that the device is connected and in the casting view. These connection states are available through `ConnectionStates.NOT_CONNECTED`, `ConnectionStates.AWAITING_RESPONSE` and `ConnectionStates.CONNECTED`