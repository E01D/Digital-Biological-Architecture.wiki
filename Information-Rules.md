# Laws

A static classes can contain code, but all work should be delegated to an [api](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) to enable the functionality to be changed at runtime.

Keep [apis](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) and [models](https://github.com/E01D/Digital-Biological-Architecture/wiki/Model) focused by using branching tree structures.  It makes them easier to read, understand, design, edit, and perform dynamic replacement.  This law goes along with the guideline that a design should be fractal in nature.  

[Apis](https://github.com/E01D/Digital-Biological-Architecture/wiki/Api) should never contain state, with the exception of other child apis.  If they do, they become a fluent and should be transitive.  The exception works because the childness is actually an artifact of making the apis more focused and easier to understand.

[Models](https://github.com/E01D/Digital-Biological-Architecture/wiki/Model) should never contain functionality.  If they do, they become a fluent and should be transitive.


# Guidelines

A design that stands the test of time should be fractal in nature; a design that uses repeating patterns that scale and are the basis for higher order patterns that do the same.