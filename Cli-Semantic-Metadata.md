# Introduction

This high level pattern is useful to use when needing to perform semantic modeling of CLI types.  

# Design Notes

## Use of Identifiers over Type Handles

The semantic modeling utilizes the [identification architectural base pattern](https://github.com/E01D/Architecture/wiki/Pattern:-Framework:-Identification) and stores all of the models with their identifiers.  Runtime types can be mapped to these types through the support of a secondary lookup that maps runtime type handles to the long identifiers.  This enables the semantic model to be independent of runtime types.

