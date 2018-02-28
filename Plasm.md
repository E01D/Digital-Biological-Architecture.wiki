A plasm is a model representing a scoped container that has state and is associated with a collection of apis.  The concept of a plasm comes from the idea of [cytoplasm](https://en.wikipedia.org/wiki/Cytoplasm) that has enzymes and substrates; or in terms of this framework apis and scoped "global" models.  

# Design Notes

## General Levels

These levels help prevent libraries from getting too large.  There are general rules for what types of functionality go together when building out general libraries.

* Framework - libraries that do not need global state
* Environmental - libraries that need global state
* Runtimic - libraries that need runtime / semantic analysis support. 
* Cellular - something above runtimes / TBD.  Possibly gets into rules based execution.  
* Base - basic set of tools that use the above libraries.  Note, this used to be all of them before understanding these general levels and how they break apart.


## Replacing Fluent Tap Roots

The plasm could possibly hold the instances that hub tap root currently holds.  Currently this idea is rejected as it would get rid of type safety.  But it is an alternative design if speed is not a concern and more flexibility is needed.
Nothing of the current design precludes this design from being overlaid on top of the current one.
