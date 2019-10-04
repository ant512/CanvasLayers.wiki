== Tutorial 7 - Inheritance ==

=== CanvasLayers Internal Structure ===

The CanvasLayers library uses prototyping to define its objects.  For example, this is part of the Rectangle class' definition:

{{{
var CanvasLayers = {
    Rectangle: function(x, y, width, height) {
        this.x = x;
        this.y = y;
        this.width = width;
        this.height = height;
    }
}

CanvasLayers.Rectangle.prototype.getX2 = function() {
    return this.x + this.width - 1;
}
}}}

The object constructor (the "Rectangle" function) is kept separate from the methods (the "getX2" function).

=== Inheriting from CanvasLayers Objects ===

Suppose we decide that we want to create a Square object that inherits from Rectangle.  It would look like this:

{{{
Square.prototype = new CanvasLayers.Rectangle;

Square.prototype.constructor = Square;

function Square(x, y, size) {
    CanvasLayers.Rectangle.prototype.constructor.call(this, x, y, size, size);
}

Square.prototype.getSize = function() {
    return this.width;
}

Square.prototype.setSize = function(size) {
    this.width = size;
    this.height = size;
}

Square.prototype.setWidth = function(width) {
    this.setSize(width);
}

Square.prototype.setHeight = function(height) {
    this.setSize(height);
}
}}}

* [[http://simianzombie.com/media/2010/11/canvaslayers/tutorial_7_1.html|Example]]

The first line sets up the inheritance link between Rectangle and Square.  We say that Square should use the Rectangle as its basic definition.

The second line redefines the constructor for Square.  Instead of calling the Rectangle's constructor, we need to call the Square constructor.

The first two prototype methods add new functionality to the Square - we add a way of getting and setting the size of the square.  The last two methods override the setWidth() and setHeight() of the Rectangle to ensure that the height and width members of a Square are always the same.

Inheriting from the Rectangle object isn't very useful.  Rectangles are part of the inner workings of the CanvasLayers library and developers rarely need to use them.  This is just a very simple example of how inheritance works when using JavaScript prototyping.

=== Layer Inheritance ===

Inheriting from the Layer object is much more useful.  Suppose we want to create a layer that will always be blue when drawn:

{{{
BlueLayer = function(x, y, width, height) {
    CanvasLayers.Layer.prototype.constructor.call(this, x, y, width, height);
    
    this.onRender = function(layer, rect, context) {
        context.fillStyle = '#00f';
        context.fillRect(0, 0, layer.getWidth(), layer.getHeight());
    }
}

BlueLayer.prototype = new CanvasLayers.Layer;

BlueLayer.prototype.constructor = BlueLayer;
}}}

* [[http://simianzombie.com/media/2010/11/canvaslayers/tutorial_7_2.html|Example]]

Note that the prototype and constructor assignments are done after the object creation.  Depending on how the BlueLayer object is used, these sometimes need to come before the object's constructor and sometimes they need to come afterwards.