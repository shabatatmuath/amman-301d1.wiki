# Responsive Web Design (RWD)


•	Responsive web design is the practice of building a website suitable to work on every device and every screen size. Responsive web design is focused around providing an intuitive and gratifying experience for everyone.

 ## There are three main components of responsive web design:
`**•	Flexible Layouts**`
`**•	Media Queries**`
`**•	Flexible Media**`

•	Responsive web design is broken down into three main components, including flexible layouts, media queries, and flexible media.

•	Flexible layouts is the practice of building the layout of a website with a flexible grid, capable of dynamically resizing to any width. Flexible grids are built using relative length units, most commonly percentages or em units. These relative lengths are then used to declare common grid property values such as width, margin, or padding.

•	Media queries were built as an extension to media types commonly found when targeting and including styles. Media queries provide the ability to specify different styles for individual browser and device circumstances, the width of the viewport or device orientation for example.

•	Flexible Media. As viewports begin to change size media doesn’t always follow suit. Images, videos, and other media types need to be scalable, changing their size as the size of the viewport changes.


# Float
•	Float is a CSS positioning property. To understand its purpose and origin, we can look to print design. In a print layout, images may be set into the page such that text wraps around them as needed. This is commonly and appropriately called "text wrap".

•	Absolutely positioned page elements are removed from the flow of the webpage, like when the text box in the print layout was told to ignore the page wrap.

•	Aside from the simple example of wrapping text around images, floats can be used to create entire web layouts.

•	Pushdown is a symptom of an element inside a floated item being wider than the float itself

•	Double Margin Bug - Another thing to remember when dealing with IE 6 is that if you apply a margin in the same direction as the float, it will double the margin. Quick fix: set display: inline on the float, and don't worry it will remain a block-level element.




