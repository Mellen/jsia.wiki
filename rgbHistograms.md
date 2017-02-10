Takes an `[ImageData](https://developer.mozilla.org/en/docs/Web/API/ImageData)` object.  
Returns an object that has three arrays that represent histograms for the red, green and blue channels.

For example:

HTML

    <img src="example.png" id="exampleImage">
    <canvas id="exampleCanvas" height="300" width="900"></canvas>
    <script src="jsia.js" type="text/javascript"></script>

JS

    var img = document.getElementById('exampleImage');
    var canv = document.getElementById('exampleCanvas');
    var ctx = canv.getContext('2d');
    var imgData = jsia.getImageDataFromImg(img);
    var histograms = jsia.rgbHistograms(imgData);
    var items = [
                 {hg:histograms.red, colour:'#ff0000'}, 
                 {hg:histograms.green, colour:'#00ff00'}, 
                 {hg:histograms.blue, colour:'#0000ff'}
                ];
    
    for(var i = 0; i < 3; i++)
    {
        var histogram = items[i].hg;
        var colour = items[i].colour;
        var xOffset = i*imgData.width;
        ctx.strokeStyle = colour;
        for(var x = 0; x < 255; x++)
        {
            context.beginPath();
            context.moveTo(x+xOffset, 0);
            context.lineTo(x+xOffset, histogram[x]);
            context.stroke();
        }
    }