Creates an [ImageData](https://developer.mozilla.org/en/docs/Web/API/ImageData) object from an [HTMLImageElement](https://developer.mozilla.org/en/docs/Web/API/HTMLImageElement)

For example, if your HTML has a an `img` tag like this:

    <img src="example.jpg" id="exampleImage">

Then you can get the image data like so:

    var img = document.getElementById('exampleImage');
    var imgData = jsia.getImageDataFromImg(img);