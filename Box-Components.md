# Overview
Most components that can be drawn on the canvas can be described by their X and Y coordinates, the reference point for positioning, width and height dimensions, fill and stroke style, and toggles to render stoke and/or fill. These components are extensions of the BoxModel class and share several methods.

## Set Methods
BoxModel attributes may be set as either a `float` number of inches or as a `string` percentage of the canvas size. These values are calculated into pixels based on the defined DPI via the Getters. 

### .setHeight(height)
Set the height of the component.

Param | Type | Description
------------ | ------------- | -------------
height | `float` or `string` | The height the component will be.

### .setWidth(width)
Set the width of the component.

Param | Type | Description
------------ | ------------- | -------------
width | `float` or `string` | The width the component will be.

### .setX(x)
Set the x coordinate of the component.

Param | Type | Description
------------ | ------------- | -------------
x | `float` or `string` | The x coordinate the component will be.

### .setY(y)
Set the y coordinate of the component.

Param | Type | Description
------------ | ------------- | -------------
y | `float` or `string` | The y coordinate the component will be.

### .setXY(x,y)
Set the x and y coordinate of the component. This is just a shorthand of `.setX(x).set(y)`

Param | Type | Description
------------ | ------------- | -------------
x | `float` or `string` | The x coordinate the component will be.
y | `float` or `string` | The y coordinate the component will be.

### .setAlignment(alignment)
Set the horizontal alignment used for positioning reference point.

* Use the `left` alignment (default) to manipulate the x coordinate by the left most of the component.
* Use the `center` alignment to manipulate the x coordinate by the horizontal center of the component.
* Use the `right` alignment to manipulate the x coordinate by the right most of the component.

Param | Type | Description
------------ | ------------- | -------------
alignment | `string` | The horizontal alignment to be used.

### .setVAlignment(valignment)
Set the vertical alignment used for positioning reference point.

* Use the `top` alignment (default) to manipulate the y coordinate by the top most of the component.
* Use the `middle` alignment to manipulate the y coordinate by the horizontal middle of the component.
* Use the `bottom` alignment to manipulate the y coordinate by the bottom most of the component.

Param | Type | Description
------------ | ------------- | -------------
valignment | `string` | The vertical alignment to be used.

## Get Methods
The BoxModel class has methods of getting the calculated values of the coordinates and dimensions the component will have. For the most part these methods will only be used if you are extending the BoxModel or one of the components that inherit it.

Method | Description
------------ | -------------
.height() | Get the height of the component in pixels.
.width() | Get the width of the component in pixels.
.x() | Get the x positioning of the component in pixels with reference point considered.
.y() | Get the y positioning of the component in pixels with reference point considered.

