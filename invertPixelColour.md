Takes four integers, for `r`, `g`, `b`, and `a` pixel values, and a boolean to determine if the alpha gets inverted.  
Returns an object with `r`, `g`, `b`, and `a` pixel values that are an inverse of the ones provided, unless the `invertAlpha` parameter is set to false, in which case only the `r`, `g` and `b` values are inverted.

    jsia.invertPixelColour(123, 100, 99, 255, false);
    //{ r:132,  g:155,  b:156, a:255 }