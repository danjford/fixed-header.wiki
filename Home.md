## Demo

http://danjford.github.io/fixed-header/

## Install

- `npm install fixed-header --save`
- `bower install fixed-header --save`

## Current usage instructions

The current intended usage of this plugin is for a header that is at the top of the page.

The current way that this plugin works is by taking an already absolutely positioned header and toggling a fixed class when necessary.

To give the appearance of the header being part of the page's layout, the container of the main content would need to have a padding top which is equal or more than the height of the header. For example, if the header has total height of `80px` then the padding top of the main container would need to be greater or equal to `80px`.

JavaScript
```
var fixedHeader = new FixedHeader({ element: '.fixed-header' });
```

CSS
```
.fixed-header {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%
}
.fixed-header.fixed {
  position: fixed
}
```

## Config Options

### Available options

#### element - `String`
The class or ID of the unique element you want to attach the event to.

#### fixedClass - `String`
The class you want to add to the element when it is in an active state, the __default__ for this is __fixed__.

#### maxWidth - `Integer`
The maximum width you want the current instance of FixedHeader to work on.

#### onMaxWidth - `Function`
What you want to happen when the window's width is greater than the maximum width.

__Example__

```
fixedHeader.onMaxWidth(function( event ) {
  console.log("Above max width!");
});
```

#### minWidth - `Integer`
The minimum width you want the current instance of FixedHeader to work on.

#### onMinWidth - `Function`
What you want to happen when the window's width is less than the minimum width.

__Example__

```
fixedHeader.onMinWidth(function( event ) {
  console.log("Below min width!");
});
```

### Planned options

#### type - `String`
The type of header that you want, no values for this yet but it may contain:
- Sticky
- SlideReveal
- FixedTop

#### offsetTop - `Integer`
How many pixels from the top you would like the header offset by.

#### useStyles - `Boolean`
Some default styling will be attached to the specified element unless this is disabled.

#### stickToElement - `String`
The ID or classname of the element that you would like the element to stick to, the default is __null__

#### dynamicPadding - `Boolean`
With a default value of __false__ this attribute decides whether or not the library should insert some padding where it originally was to make sure the page doesn't 'jump' when it is made active. This would depend on how you have styled your header i.e. if it is always in a fixed position, this is not necessary.

#### maxElement - `String`
A class or ID of an element which will act as a boundary i.e. the 'sticky' element should not pass the specified maxElement.

#### onTouchElement - `String`
A class or ID of an element which will fire an event every time it is touched by the fixed header. Could be used to e.g. change the colour of the header when it meets some boundary.