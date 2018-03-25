* Kor
    * Fractal Pattern
      * Single - Cells
        * Kachine (Kal) (Machine / Actual Hardware / Hardware Abstraction)
        * Kor Container - the cell, the cytosol and cytoplasm
          * Korlib (Kll) - Kore Language Library (Core Library + Kommon Language Library)
          * Kortime (KLR) - Kore Lanaguge Runtime
          * Kornel - the nucleus, the nucleosol and nucleoplasm
            * Purpose
               * Vacuoles Hosting Support
               * Kors Hosting Support
            * Overlays - Not touched by Kompilier / Provides the neccessary logic to host a Kor above it
              * Korlib Advanced
              * Kortime Advanced
        * Kompiler - Compiles Korlib, Kortime and Kornel to work with Kachine - No overlay support
        * Kor Overlays
          * Kommon 
            * Metabolism Support
              * Translation Layer
              * Messaging 
              * Object Exporting and Importing
              * Object Folding and Quandary protein 
              * Energy / Monetary Production
            * Advanced Intra and Extra Cellular Object Production
            * Vacuole and Kor Metabolism Production and Support
          * Internal Container Declarations / Instances
             * Non-Cors - have their own lib (set of apis) and/or sub/partial runtime - e.g. Vacuoles / Organalles 
             * Kors - Full fractal pattern repeats that are hosted - e.g. mitochondria
          * External Attachments Produced Internally
             * Exposed API access Points  - e.g. inter membrane proteins
             * Tools - objects manipulated by this level, but hosted by the same underlying layer - e.g. extra cellular proteins in cellular matrix
      * Grouping - Organisms
        * 1 or More Kors working together is an organism 
        * The KCommon and hosted Internals Instances can differentiate to produce specialized kor patterns
        * Specialized Kor patterns can form tissues and organs which become higher level Kors themselves
        * Kor Organsism
          * Korlib - Collective electrical and chemicals used to communicate with cells
          * Kortime - The individual systems that run the electrical and chemical signals (parts of the brain)
          * Kornel - Brain and Neverous System
          * Kompiler - Compiles Korlib, Kortime and Kornel to work with Kachine - No overlay support
          * Kor Overlays
            * Kommon 
              * Molecules and Electrical Siganls that Travel between brain and (organs/tissues/cells)
            * Internal Container Declarations / Instances
               * Organs
               * Bacteria
            * External Attachments Produced Internally
               * Handheld Tools
               * Excretions
      * Groupings of Groupings - Ecosystems
    * Kor Types
      * Boot Image (BI)
      * Operating System (OS)
      * Application (App)
      * Plasma / Cell / Virtual Machine (VM) / Blockchain VM / Emulated Boot Image (EBI)
  * Kor Abstract Makeup
    * Kachine - Hardware Abstraction Layer
    * Korlib (Kll) - Kore Language Library (Core Library + Kommon Language Library)
      * Identification - do not need types    
      * Common Language Infrastructure
        * Metadata
          * Typal - Crude
          * Typal - Full
    * Kortime (KLR) - Kore Lanaguge Runtime
    * Kornel
    * Kompiler
    * Kommon - Implemetnation Specific 
  * Kor Implementation Specific Makeup
    * Kor - Boot Image
      * Kachine - Hardware Abstraction Layer
    * Kor - Operating System
      * Kachine - Boot Image provided Hardware Abstraction Layer
    * Kor - App - Blockchain Full Node
      * Kachine - Operating System provided Hardware Abstraction Layer
      * Korlib  - Basic Dotnet Common Language Build Out + Additional Core Tooling
        * Typal - CLR like Declarations
        * Objetal - Declares object specification
        * Basic Functional Layer
           * Tooling
        * Common Lib
      * Kortime - Basic Dotnet Runtime Wrapper - Instance is implied to be contained by statics 
        * Objetal - can create objects with types in place
      * Kornel - Provides the ability to host component instances that can have their own runtimes or Kors
         * [Plasmas and Plasms](https://github.com/E01D/Digital-Biological-Architecture/wiki/Kernel)
           * [Api]() (Five Dimensional)
           * Digital Cell Functionaltiy / Advanced Dotnet Wrapper
             * The Digital Central Dogma
               * Object Creation
               * Object Caching
               * Advanced Inversion of Control
      * Kompiler - Provides the neccessary tooling to produce libraries and executables (pre and post ccompiler modifications)
      * Kommon - Common Area / General Logic
        * Higher Level Framework Functionality
        * Business Domain Logic
    * Kor - Plasma / Cell / Virtual Machine (VM) / Blockchain VM / Emulated Boot Image (EBI)
      * Kachine - App provided Hardware Abstraction Layer - Dummy / Direct Access / Abstraction Layer / Emulator
      * Korlib - necessary lib to compile the runtime and kornel
      * Kortime - virtual runtime used to run programs differnetly than Dotnet or just another version of Dotnet
      * Kornel - component logic
      * Komopiler -  Provides the neccessary tooling to produce component libraries / possibly from source files other than C#.