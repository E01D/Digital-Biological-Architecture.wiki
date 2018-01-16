# Introduction

Most applicatinos do not need a heavy boot up sequence.  But evolving applications that rely upon a lot of moving internals do require a bit of setup before their systems are ready to be utilized.  

The general boot sequence for the E01D Architecture is as follows:
* Contextual
* Configurational
  * Settings
* Identification
* Loading Types
(more to come)

# Boot Process Steps

## Contextual Setup

The first goal of the application to create a place in memory to start storing and organizing information as the various assemblies are booted.  This generally requires the contextual sub system to come online first.  During this stage the global ambient context is set if one is going to be setup.   If one is provided, the properties on it are scanned for objects that can be later used to store information for various sub-systems.  If a context type is needed and is not present as a property, the assembly can create an instance and store the instance in the contextual cache, which is organized by type.  All of the root objects that are found on the global ambient context are stored here as well.  This thus provides a unified mechanism for storing and accessing contexts.  

At this point in time, all information should be stored based upon type and not based upon any additional identification system.  Identification is pointless at this stage in the game as the assemblies have no way of finding types based upon identifiers this early in application boot process.

## Confrontational Setup

Before any of the identifier settings

This stage does need to have the contextual stage complete as it needs to populate a confrontational context.  

## Identification Setup


