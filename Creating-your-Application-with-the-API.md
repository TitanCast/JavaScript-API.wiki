To integrate TitanCast into your own project, you need to create a `TitanCastApplication`. This take 3 essentials parameters and one optional;

* Your application's name - e.g. `Craftminer 2.0`
* Your application's description - e.g. `A very good game but a very bad title`
* The location of the Casting URL - e.g. `http://mydomain.com/mycontroller.html`
* *Your application's icon (optional).*

So in essence, you'd end up with something looking like:

```
<script>

var CraftminerTC = new TitanCastApplication(
    "Craftminer 2.0",
    "A very good game but a very bad title",
    "http://mydomain.com/mycontroller.html"
    //notice how the icon is not added because it is not necessary.
);

</script>
```