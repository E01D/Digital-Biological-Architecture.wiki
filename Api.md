# Definition

An api is a stateless object except for containing references to  other apis, that is an application programmer interface (API) that contains a series of methods and properties containing referring to child APIs.

# Design

## Keep Apis Focused Using Tree Structures

Apis classes should not be too large in size and should be refactored to keep them small and focused.  When a class starts having groupings of methods that do different things, those grouping should be broken out into child apis. Below is an example showing how things were before and after a refactoring.



