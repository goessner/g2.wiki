_g2_ has no limits. Think of a 2D coordinate system with infinite range in _x_- and _y_-direction.
This is our _user coordinate system_ with coordinate values we have in mind.
Then we finally need to coincide this user coordinate system with some renderers coordinate 
system - the _device coordinate system_.
That device viewport is usually rectangular and limited of course. Its coordinate origin lies in the viewports 
upper left corner, is lefthanded with x-axis to the right and y-axis down and its
positive rotation is clockwise, as usual in computer graphics.

![origin](img/origin.png)

So we want to displace the origin of our user coordinate system - named _View_ - relative 
to the renders rigid one. We also want to scale the user units, which initially also coincide with the device units - think of pixels here. Moving the _View_ i.e. its origin means `pan` and scaling its units means `zoom` or `view`.

`zoom` and `view` only differ in the way they treat the shift of the viewpoint.
It scales with `zoom`, whereas `view` stays the same.

_View_ methods are run time methods. They affect the view state for the draw commands issued afterwards.

Method | Comment
-------- |-------
`pan({dx,dy})` | Move the _View_ about `dx` in x-direction and about `dy` in y-direction, in device units each.
`zoom({scl,x,y})` | Zoom the _View_ uniformly by scaling with relative factor `scl` and zoom center in `x`,`y` as device units each.
`view({scl,x,y})` | Implicitely set the _View_ transformation uniformly by setting absolute scaling factor `scl` and origin at `x`,`y` in device units each.
`cartesian({off})` | Switch cartesian coordinate system mode on or off. The origin is placed initially in the viewport's lower left corner, x-axis right and y-axis up and positive rotation counterclockwise.

`use`, `beg`, `txt` can be made unaffected from view transformation with the `unsizable` property.

```javascript
g2().exe(ctx1)
        .cartesian().exe(ctx2)
        .pan({dx:35,dy:45}).exe(ctx3)
        .zoom({scl:1.5,x:0,y:0}).exe(ctx4)
        .end().end().cartesian().exe(ctx5);
    
    g2()
        .grid()
        .use({grp:origin, unsizable: true})
        .exe(ctx1)
        .exe(ctx2)
        .exe(ctx3)
        .exe(ctx4)        
        .exe(ctx5);
```
![view-1](img/view-1.png)![view-2](img/view-2.png)![view-3](img/view-3.png)![view-4](img/view-4.png)![view-5](img/view-5.png)

```javascript
g2().exe(ctx1)
        .cartesian().exe(ctx2)
        .pan({dx:35,dy:45}).exe(ctx3)
        .zoom({scl:1.5,x:0,y:0}).exe(ctx4)
        .end().end().cartesian().exe(ctx5);
    
    g2()
        .grid()
        .use({grp:origin, unsizable: false})
        .exe(ctx1)
        .exe(ctx2)
        .exe(ctx3)
        .exe(ctx4)        
        .exe(ctx5);
```
![view-1](img/view-1.png)![view-2](img/view-1.png)![view-3](img/view-1.png)![view-4](img/view-1.png)![view-5](img/view-1.png)

Please note, that _g2_ does not support all _affine_ view transformations. It allows _similarity 
transformations_ as _translation_, uniform _scaling_ as well as _reflection_ with respect to x-axis.
It does not support _nonuniform scaling_, _rotation_ or _shearing_ of its _View_.