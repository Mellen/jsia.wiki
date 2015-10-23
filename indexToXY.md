Takes the index of the pixel you are interested in and the width of the image.  
Returns a point like object with `x` and `y` properties.

    jsia.indexToXY(1630, 1024);
    //{x: 407, y: 0}

The index is expected to correspond to an element in the `ImageData.data` `UInt8ClampedArray`, so the function expects the index to be 4 times the size than if each pixel was represented by a single integer.