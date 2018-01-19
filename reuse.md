There is a powerful command `use` that allows the reuse of other g2's command queues.

Command | Comment
-------- |-------
`use({grp})` | Reference `grp`'s commands while applying transformation and style property values which are additionaly provided to it.

#### `use`
`use` references the command queue of another _g2_ object. So any modifications of the commands of 
that referenced external object are fully transparent and thus visible in all `use`ing instances. 
At rendering time the commands of the referenced _g2_ are executed each time ... not copied. Do not call 
`exe` in referenced objects - the command queue will get executed from external.

The transformation and style state of the refering object is passed over to the referenced _g2_ object.
Those style properties might get overwritten by the referenced object's own style values.

### Example
```javascript
const smiley = g2().cir({x:0,y:0,r:5})            // set smiley origin in its center !
                   .arc({x:0,y:0,r:3,w:0.8,dw:2})
                   .beg({fs:"snow"})    // snow colored eyes.
                   .cir({x:-2,y:-1,r:1})
                   .cir({x:2,y:-1,r:1})
                   .end();
g2().use({grp:smiley,x:50,y:50,scl:4,lw:0.75,fs:"yellow"})
    .use({grp:smiley,x:150,y:50,scl:5,lw:0.4,fs:"orange",ls:"green"})
    .exe(ctx);
```
![smiley example](img/smiley.png)


Building custom symbol libraries on top of _g2_ is as easy as reusing those library elements 
via `use` command. There is also a `g2.symbol` namespace. Symbols added to it can be handed over 
to `use` command by their name as in `use("smiley")`. 

So if you want to reuse geometry more than once, consider using `use`!   

### Example 2
```javascript
function rollingWheel() {
    const r=40,dphi=11/20*Math.PI,style={fs:"transparent",lw:8},
          wheel = g2().cir({x:0,y:0,r:r,...style})
                      .lin({x1:-0.8*r,y1:0,x2:0.8*r,y2:0,...style})
                      .cir({x:0,y:0,r:4,fs:"snow",lw:2}),
          rolling = g2();
    
    for (let alpha=0.3,phi=0; alpha<=1; alpha+=0.1,phi+=dphi) {
        rolling.use({grp:wheel,x:r*phi,y:54,w:phi,ls:'rgba(0,0,0,'+alpha*alpha*alpha+')'});
    }
    return rolling;
    }
    
    g2().grid()
        .use({grp:rollingWheel()})
        .exe(ctx);
```
![rolling wheel](img/rollingwheel.png)

The service function - here `rollingWheel` - simply has to return a previously filled _g2_ object 
and `use` will put its contents in its own command queue.

But we can do even better than that. We slightly modify the previous example and hand over the 
main _g2_ object to the service function.
 
### Example 2 Enhanced
```html
<canvas id="c" width="550" height="100"></canvas>
<script src='g2.js'></script>
<script>
    const ctx=document.getElementById("c").getContext("2d");
    function rollingWheel(g) {
        let r=40,dphi=11/20*Math.PI,style={fs:"transparent",lw:8},
            wheel = g2().cir({x:0,y:0,r:r,...style})
                        .lin({x1:-0.8*r,y1:0,x2:0.8*r,y2:0,...style})
                        .cir({x:0,y:0,r:4,fs:"snow",lw:2});
        for (let alpha=0.3,phi=0; alpha<=1;alpha+=0.1,phi+=dphi)
           g.use({grp:wheel,x:r*phi,y:54,w:phi,ls:'rgba(0,0,0,'+alpha*alpha*alpha+')'});
        return g;
     }
     
     const g = g2();
     
     g.grid()
      .use({grp:rollingWheel(g)})
      .exe(ctx);
</script>
```
Since the main _g2_ object is returned, the `use` command recognizes that it has nothing 
to do - especially no copying, which is very efficient.

So the `use` command allows easy integration of external functions into _g2_'s method chain. 

