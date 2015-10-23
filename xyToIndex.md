Takes an x coördinate, a y coördinate and the width of the image.
Returns the index in the [ImageData](https://developer.mozilla.org/en/docs/Web/API/ImageData) data that the x and y coördinates correspond to.

    jsia.xyToIndex(402, 663, 1024);
    //2717256

**NB** This is not a sanity checked index. Check the output before you try and get the data to make sure it is within the bounds of the array.