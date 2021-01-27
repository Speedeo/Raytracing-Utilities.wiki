# Render Functions

In this file you will find all you need to know about the render function and render passes

### render(RangerDirection:vector)
This is where you will implementing you main raytracers code.
It is the first pass called in you entire raytracer.

**For Example:**

```
function vector render(RangerDirection:vector){
    
    return FinalColor # FinalColor will be the color drawn to the screen this vector goes from 0 - 1 instead of 0 - 255. For more information
    # goto (Wiki page Not Found)

}
```

### addPass(FunctionName:string, PassScreenCordinates)
This function adds a render pass to the render passes.
This adds the function after the last added pass.