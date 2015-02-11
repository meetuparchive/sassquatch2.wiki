The basic building blocks of Sassquatch2 are `stripe`, `bounds`, and `chunk`.

![stripe, bounds, chunk](https://s3.amazonaws.com/uploads.hipchat.com/73754/570929/Rx1rmFulLcpeMWM/Screen%20Shot%202015-02-11%20at%201.11.47%20PM.png)

### Stripe
A `stripe` element spans 100% of the parent element width. By default, stripes are white with a light top border (and a small amount of top padding to accommodate the top border).
For stripes, the `section` element is recommended, as it divides view content into logical groups.

### Bounds
The `bounds` class is used for wrapper elements that center children and manage measure width (using a `max-width` as a constraint for larger screens). Bounds also provides padding to accommodate small viewports.

### Chunk
A `chunk` element simply applies a margin bottom. This is useful for grouping text and/or media elements, as block level elements in Sassquatch2 do not have a margin bottom by default.