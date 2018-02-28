# Laws

A static classes can contain code, but all work should be delegated to an [api](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) to enable the functionality to be changed at runtime.

[APIs](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) should never contain state.  If they do, they become a fluent and should be transitive.  

[Models](https://github.com/E01D/Digital-Biological-Architecture/wiki/Model) should never contain functionality.  If they do, they become a fluent and should be transitive.

# Guidelines

A design that stands the test of time should be fractal in nature; a design that uses repeating patterns that scale and are the basis for higher order patterns that do the same.