A plasm is a model representing a scoped container that has state and is associated with a collection of apis.  The concept of a plasm comes from the idea of [cytoplasm](https://en.wikipedia.org/wiki/Cytoplasm) that has enzymes and substrates; or in terms of this framework apis and scoped "global" models.  

# Design Notes

## General Levels

Framework - libraries that do not need global state
Environmental - libraries that need global state
Runtimic - libraries that need runtime / semantic analysis support. 
Cellular - something above runtimes / TBD.  Possibly gets into rules based execution.  

## Replacing Fluent Tap Roots

The plasm could possibly hold the information that fluent tap root currently holds.  Currently this idea is rejected as a dictionary would be needed, as static class takes care of the dictionary lookup part.

