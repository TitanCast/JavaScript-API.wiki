Application Icons are not necessary, but can be a nice thing to include with your application. They appear on the device when requesting permission for connection, and it helps bring a bit more content to the screen than *just* your application names.

There are 3 ways of adding applications to your icon:

##Method 1

If you want to reference an image at a URL or a location you can do this:

```js
var MyApp = new TitanCastApplication(
    ...
    "@/res/icon.png"
);
```

**Notice** that `@` is prepended to the icon string to indicate that it is *not* a base64 string. This may change in future so that @ is not required.

---

##Method 2

If you want to pass in an `Image`, you can also do that:

```js
 var icon = new Image();
 icon.src = "some URL";
 var MyApp = new TitanCastApplication(
    ...
    icon
)
;
```

---

##Method 3

You can also pass in a base64 image:

```js
var MyApp = new TitanCastApplication(
    ...
    "iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8..."
);
```

---

##Setting an Icon dynamically

If you want to set an application's icon after the application's creation, you can simply do:

```js
MyApp.setIcon( your_icon_here );
```

You **should not** simply do `MyApp.icon = your_icon_here`. Use the set method instead.

##Listening for load events

To figure out when your applicaton icon has finally loaded and been set, just do:

```js
MyApp.onIconLoad = function(){
    //the icon has been loaded.
};
```

If setting a base64 string (method 3) as an icon, this function will *not* be called.