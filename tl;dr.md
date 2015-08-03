![tl;dr](https://gimmebar-assets.s3.amazonaws.com/4efcbb1bf3601.gif)


Layout component            |  Wat
--------------------------- | -------------------------------------------------------------------------
`stripe`                    | _full bleed_ (edges of viewport) stripes
`bounds`                    | invisible content margins element (usually placed inside a `stripe`)
`chunk`                     | used to "group" elements; applies bottom spacing to create visual grouping
`row`                       | for elements you want next to each other in a flexible row (never wraps)
`column`                    | like a row, with vertical orientation (useful for reversing source order; sticky footers)
`stack`                     | for stacked elements that you want to spread out at larger screen sizes