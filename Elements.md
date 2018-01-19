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

The `ply` command expects an object with a `pts` property. 
This property can have different formats, for each of which there must be provided an individual
array iterator. _g2_ implements three standard iterators which need not be specified by last `itr` argument.

Property Format | comment
-------- | -------
`{pts:[x1,y1,x2,y2,...,xn,yn]}` | Flat array of `x` and `y` values [default].
`{pts:[[x1,y1],[x2,y2],...,[xn,yn]]}` | Array of arrays of `x` and `y` values.
`{pts:[{x:x1,y:y1},{x:x2,y:y2},...,{x:xn,y:yn}]}` | Array of objects with `x` and `y` members.

Another property of `ply` is `closed` which can have boolean values `true` and `false`, which are interpreted as 
closed flags.

```javascript
    const style={ls:"red",lw:3,fs:"ddd"};
    g2().ply({pts:[10,10,40,70,60,30,90,80],...style})
        .ply({pts:[[110,10],[140,70],[160,30],[190,80]],closed:true,...style})
        .exe(ctx);
```
![ply Element](img/ply.png)


### Text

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

Images can be inserted by the `img` command. The `uri` property is the URI of the image, which
can also be a  _data:url_.

When referencing images the execution of the command queue will be delayed until all images 
have been completely loaded. This also applies to images inside of `use`'ed _g2_ objects. 
If an image can not be loaded, it will be replaced by a broken-image symbol.
