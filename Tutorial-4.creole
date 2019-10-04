== Tutorial 4 - Interaction ==

Interacting with the layers system is easy.  The CanvasLayers library does not provide anything out-of-the box for this, but it is very simple to set up.  In the following example, clicking a layer causes the layer's name to be shown:

{{{
var container;
var layer1;
var layer2;
var layer3;

function init() {
    var canvas = document.getElementById("canvas");
    container = new CanvasLayers.Container(canvas, false);

    container.onRender = function(layer, rect, context) {
        context.fillStyle = '#000';
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer1 = new CanvasLayers.Layer(10, 10, 100, 100);
    container.getChildren().add(layer1);

    layer1.onRender = function(layer, rect, context) {
        context.fillStyle = '#00f';
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer2 = new CanvasLayers.Layer(10, 10, 50, 50);
    layer1.getChildren().add(layer2);

    layer2.onRender = function(layer, rect, context) {
        context.fillStyle = '#0f0';
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer3 = new CanvasLayers.Layer(10, 10, 20, 20);
    layer2.getChildren().add(layer3);

    layer3.onRender = function(layer, rect, context) {
        context.fillStyle = '#f00';
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    canvas.addEventListener("mousedown", function(e) {
        var x = e.clientX - canvas.offsetLeft + window.pageXOffset;
        var y = e.clientY - canvas.offsetTop + window.pageYOffset;

        var layer = container.getLayerAt(x, y);

        switch (layer) {
            case container:
                alert("container");
                break;
            case layer1:
                alert("layer1");
                break;
            case layer2:
                alert("layer2");
                break;
            case layer3:
                alert("layer3");
                break;
        }
    }, false);

    container.redraw();
}
}}}

* [[http://simianzombie.com/media/2010/11/canvaslayers/tutorial_4_1.html|Example]]

Everything here should be familiar except for the new "addEventListener()" method.  This is the standard JavaScript way of detecting events on DOM objects.  In this case, we add a "mousedown" listener to the canvas element.  The listener gets the x and y co-ordinates from the event object "e" (compensating for the offset of the canvas from the page and any scroll offset of the page) and gets the layer at those co-ordinates using the "getLayerAt()" method of the container.  The name of the layer object is determined using a simple switch statement.

Adding more interaction is simply a method of adding more event listeners to the canvas.  Here's an example in which rolling over a layer causes it to change colour:

{{{
var container;
var layer1;
var layer2;
var layer3;

// Define colours so we can switch to rolled over and back again
var containerColour = '#000';
var layer1Colour = '#00f';
var layer2Colour = '#0f0';
var layer3Colour = '#f00';
var rolloverColour = '#fff';
var previousColour = null;
var previousLayer = null;

function init() {
    var canvas = document.getElementById("canvas");
    container = new CanvasLayers.Container(canvas, false);

    container.onRender = function(layer, rect, context) {
        context.fillStyle = containerColour;
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer1 = new CanvasLayers.Layer(10, 10, 100, 100);
    container.getChildren().add(layer1);

    layer1.onRender = function(layer, rect, context) {
        context.fillStyle = layer1Colour;
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer2 = new CanvasLayers.Layer(10, 10, 50, 50);
    layer1.getChildren().add(layer2);

    layer2.onRender = function(layer, rect, context) {
        context.fillStyle = layer2Colour;
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    layer3 = new CanvasLayers.Layer(10, 10, 20, 20);
    layer2.getChildren().add(layer3);

    layer3.onRender = function(layer, rect, context) {
        context.fillStyle = layer3Colour;
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }

    canvas.addEventListener("mousedown", function(e) {
        var x = e.clientX - canvas.offsetLeft + window.pageXOffset;
        var y = e.clientY - canvas.offsetTop + window.pageYOffset;

        var layer = container.getLayerAt(x, y);

        switch (layer) {
            case container:
                alert("container");
                break;
            case layer1:
                alert("layer1");
                break;
            case layer2:
                alert("layer2");
                break;
            case layer3:
                alert("layer3");
                break;
        }
    }, false);

    canvas.addEventListener("mousemove", function(e) {
        var x = e.clientX - canvas.offsetLeft + window.pageXOffset;
        var y = e.clientY - canvas.offsetTop + window.pageYOffset;

        var layer = container.getLayerAt(x, y);
        
        // Make sure that the layer previously rolled over is restored to its
        // original state
        switch (previousLayer) {
            case container:
                containerColour = previousColour;
                previousColour = null;
                container.markRectsDamaged();
                break;
            case layer1:
                layer1Colour = previousColour;
                previousColour = null;
                layer1.markRectsDamaged();
                break;
            case layer2:
                layer2Colour = previousColour;
                previousColour = null;
                layer2.markRectsDamaged();
                break;
            case layer3:
                layer3Colour = previousColour;
                previousColour = null;
                layer3.markRectsDamaged();
                break;
        }
        
        // Remember the rolled over layer so it can be restored later
        previousLayer = layer;

        // Highlight the rolled over layer
        switch (layer) {
            case container:
                previousColour = containerColour;
                containerColour = rolloverColour;
                container.markRectsDamaged();
                break;
            case layer1:
                previousColour = layer1Colour;
                layer1Colour = rolloverColour;
                layer1.markRectsDamaged();
                break;
            case layer2:
                previousColour = layer2Colour;
                layer2Colour = rolloverColour;
                layer2.markRectsDamaged();
                break;
            case layer3:
                previousColour = layer3Colour;
                layer3Colour = rolloverColour;
                layer3.markRectsDamaged();
                break;
        }
        
        container.redraw();
    }, false);

    container.redraw();
}
}}}

* [[http://simianzombie.com/media/2010/11/canvaslayers/tutorial_4_2.html|Example]]

The code is getting quite lengthy now, but not much has been added.  We've defined a few colour constants so we can dynamically set the colour being drawn to each layer.  We've also added a "mousemove" event that swaps the colours of the layers as the mouse moves over them.

See [[Tutorial_6.wiki|Tutorial 6]] for an explanation of the "markRectsDamaged()" method.

* [[Tutorial_5.wiki|Tutorial 5]]