##Basics

### Creating your application

To integrate TitanCast into your own project, you need to create a `TitanCastApplication`. This take 3 essentials parameters and one optional;

* Your application's name - e.g. `Craftminer 2.0`
* Your application's description - e.g. `A very good game but a very bad title`
* The location of the Casting URL - e.g. `http://mydomain.com/mycontroller.html`
* *Your application's icon (optional).*

So in essence, you'd end up with something looking like:

```js
var CraftminerTC = new TitanCastApplication(
    "Craftminer 2.0",
    "A very good game but a very bad title",
    "http://mydomain.com/mycontroller.html"
    //the icon is not added because it is not necessary.
);
```

###[Find out about Application Icons](https://github.com/TitanCast/JavaScript-API/wiki/Application-Icons)

###Connecting to a Device

To connect to a device, you need to create a `TitanCastDevice`. You can either use an IP address or a *Connection Code* to connect. A Connection Code is the 4 parts of an IP address but in hex form, i.e. `192.168.0.1` becomes `c0 a8 00 01`. Using Connection Codes is the preferred way of connecting as end-users will be able to easily access and find their Connection Code simply by opening the app. Here's an example on how to create a device:

```js
var connectionCode = prompt("What is your connection code?");

var myDevice = CraftminerTC.createDevice(connectionCode);
```

This is a *good* method of creating a device, as the user can enter an IP address if they wish and it will still function.

**[Find out more about Devices here](https://github.com/TitanCast/JavaScript-API/wiki/Devices)**