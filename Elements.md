Element commands are higher level commands. The following elements are supported by _g2_.

Element | Canvas | SVG | Result
-------- |:-------:|:----------:| --------
`lin({x1,y1,x2,y2})`   | - | `line` | Line element by start and end point.
`rec({x,y,b,h})` | `rect` | `rect` | Rectangle element by anchor point, width and height.
`cir({x,y,r})` | - | `circle` | Circle element by center point and radius.
`arc({x,y,r,w,dw})` | - | - |  Arc element by center point, radius, start angle [radians] and angular range [radians].
`ply({pts,closed,x,y,w})` | - | `polygon` | Polyline element by points array, closed mode [boolean] and iterator function.
`txt({str,x,y,w})` | `fillText` | `text` | Text element by string, anchor point, angle and style object.
`img({uri,x,y,b,h,`<br>`    xoff,yoff,dx,dy})` | `drawImage`| `image` | Image element by URI, anchor point, width, height, offset and range.

#### `ply` Element
[See the API Reference](https://github.com/goessner/g2/blob/master/docs/api/g2.core.md#g2+ply)

The `ply` command expects an object with a `pts` property.
This property can have different formats, for each of which there must be provided an individual
array iterator. _g2_ implements three standard iterators:

Property Format | comment
-------- | -------
`{pts:[x1,y1,x2,y2,...,xn,yn]}` | Flat array of `x` and `y` values [default].
`{pts:[[x1,y1],[x2,y2],...,[xn,yn]]}` | Array of arrays of `x` and `y` values.
`{pts:[{x:x1,y:y1},{x:x2,y:y2},...,{x:xn,y:yn}]}` | Array of objects with `x` and `y` members.

Another property of `ply` is `closed` which can have boolean values `true` and `false`.

```javascript
    const style={ls:"red",lw:3,fs:"ddd"};
    g2().ply({pts:[10,10,40,70,60,30,90,80],...style})
        .ply({pts:[[110,10],[140,70],[160,30],[190,80]],closed:true,...style})
        .exe(ctx);
```
![ply Element](img/ply.png)


### Text
[See the API Reference](https://github.com/goessner/g2/blob/master/docs/api/g2.core.md#g2+txt)

Text is supported by the `txt` command. One property of `txt`, `str` specifies the text string. The next two
`x` and `y` determine the anchor position of the text element. `w` describes the rotation angle and
the last `style` argument is an object containing individual text and font style information. That
style properties have priority over previously defined properties, but do not overwrite them.

```javascript
const style={ls:"red",lw:3,fs:"ddd"};
      g2().txt({str:"Hello world",x:30,y:50,w:-0.15,font:"32px cursive",fs:'rebeccapurple'})
          .txt({str:"default style",x:210,y:40})
          .exe(ctx);
```
![txt Element](img/txt.png)


### Images
[See the API Reference](https://github.com/goessner/g2/blob/master/docs/api/g2.core.md#g2+img)

Images can be inserted by the `img` command. One property, `uri`, is the URI of the image, which
can also be a  _data:url_. `img` has a lot of properties for the desired representation of the
image. `x,y` define the position of the upper left corner, `b,h` the breath and height,
`xoff, yoff` create an offset and `dx,dy` a region for the image.

Images are rendered asynchronously. The command queue stops when the image is to be drawn and continues after that.
If more than one command queue is issued on one context, it may happen that the order of drawings is inconsistent.
To prevent that `g2` can also be issued asynchronously.

```html
<canvas id="c1" height="250px" width="500px"></canvas>
<canvas id="c2" height="250px" width="500px"></canvas>
<script src="../../g2/src/g2.core.js"></script>
<script>
    const ctx1 = document.getElementById("c1").getContext("2d");
    const ctx2 = document.getElementById("c2").getContext("2d");
    const photo = "../img/photo.jpg";
    const img = g2().img({uri:photo,b:500,h:250});
    const cir = g2().cir({x:400,y:200,r:30,fs:"orange"});

    img.exe(ctx1); // The image takes longer to load
    cir.exe(ctx1); // than the circle to be drawn

    (async () => {
        await img.exe(ctx2); // Now the execution waits for this queue to be finished
        cir.exe(ctx2);       // And the circle will be drawn on top of the image
    })();
</script>
```
![pre](img/nopre.png)![nopre](img/pre.png)

These images represent `c1` and `c2` in this order.
Please note that within one command queue all commands are rendered in expected order.

If an image can not be loaded, it will be replaced by a broken-image symbol:

![broken](img/broken_image.png)
