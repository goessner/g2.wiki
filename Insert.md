_g2_ is capable of embedding javascript functions into the command queue via the `ins()` method.
`ins` takes functions as arguments and runs them while it's defined.
Implementing _javascript_ in _g2_ through `ins()` is just as convenient as simple.

Method | Comment
-------- |-------
`ins(fn)` | Embed javscript functions into _g2_ queue.

`ins()` has no limits in it's usage. You can modify your code relevant for the next rendering process via the `exe()` command.

### View transformation

Via `ins()`modifying the current view state becomes much more elegant.
Take a look at the example in [View](./view) for a direct comparison.

```javascript
worldview = {x:0,y:0,scl:1},
treeview = {x:0,y:0,scl:1};

world = g2().view(worldview)
            .rec({x:0,y:0,b:200,h:200,fs:"skyblue"})
            .ply({pts:[0,100,40,...],fs:"burlywood"})
            .rec({x:0,y:0,b:200,y:150,fs:"limegreen"})

tree = g2().view(treeview)
            .rec({x:-5,y:0,b:10,h:40,fs:"brown"})
            .beg({fs:"forestgreen"})
            .cir({x:15,y:-20,r:10})
            ...
            .cir({x:0,y:-20,r:20,ls:"transparent"})
            .end()

g2().use({grp:world,x:0,y:0})
    .use({grp:tree,x:100,y:150})
    .exe(ctx1)
    .ins(treeview.scl = 1.5, treeview.x = 50, treeview.y = 25)
    .exe(ctx2)
    .ins(worldview.scl = 1.5, worldview.y = -50)
    .exe(ctx3)
```

![view-1](img/view-1.png) ![view-2](img/view-2.png) ![view-3](img/view-3.png)

### Embedding code as a hole

With `ins()` there is virtually no limit to embed javascript into _g2_ queue's
Note that in the following snippet there is no definition of a canvas before g2() get's issued.

```html
<script>
    const pi = Math.PI, 
        wheel = g2().cir({x:0,y:0,r:15})
                        .cir({x:0,y:0,r:3,fs:"@ls"}),
        car   = g2().p()
                        .m({x:-75,y:20})
                        .a({dw:-5*pi/6,x:35,y:50})
                        .a({dw:-pi/2,x:75,y:20})
                        .z()
                    .drw()
                    .use({grp:wheel,x:-40,y:20,fs:"snow",lw:3})
                    .use({grp:wheel,x: 40,y:20,fs:"#9c9",lw:3}),
        cs = [];
    function createCanvas() {
        cs.push({}), cur = cs.length-1
        cs[cur].c = document.createElement("canvas");
        cs[cur].ctx = cs[cur].c.getContext("2d");
        cs[cur].c.style.border = "solid";
        document.body.appendChild(cs[cur].c);
    }

    g2().view({cartesian: true})
        .ins(createCanvas())    // g2 can create it's own canvas to render to!
        .use({grp:car,x:100,y:25,ls:"#900",fs:"#f4a460",lw:4})
        .exe(cs[0].ctx)         // draw to that canvas
        .ins(document.body.appendChild(document.createElement("br")))
        .ins(createCanvas())    // create a new canvas after embedded linebreak
        .ins(cs[1].c.width = 400)
        .use({grp:car,x:300,y:25,scl:0.75,ls:"green",fs:"orange",lw:4})
        .exe(cs[1].ctx)
</script>
```

![insert-1](img/insert-1.png)

![insert-2](img/insert-2.png)