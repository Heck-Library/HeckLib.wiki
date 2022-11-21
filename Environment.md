# Environment
Environment enhancements are fully a chroma feature and are implemented to HeckLib, however it is an experimental feature. Any bugs found should be reported to me on Discord: `Jevk#0004`.

Objects can be manipulated using environment enhancements using the Environment class.
```ts
new Environment()
```
This will create a new environment enhancement object. This can be used to manipulate objects or create geometry.
> ## Geometry
> To make an environment object into a geometry object, just simply add the property `geometry()`. That turns the environment object into a geometry shape.<br>Example:
> ```ts
> new Environment
>      .geometry()
>      .push();
> ```
> This just makes a simple geometry object.<br><br>To edit the values we can add a few properties to it
>> ### Supported properties 
>> - `.shape(any of these values)`