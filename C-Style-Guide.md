# STYLE GUIDE FOR EMBEDDED PROGRAMMING

### FOREWORD
Loom is an open-source, modular Arduino library developed by the _Openly Published Environmental Sensing (OPEnS) Lab at Oregon State University_. It is designed to help researchers and developers working on low-cost, field-deployable environmental monitoring systems to rapidly prototype and deploy sensor and actuator networks using SAMD21-based microcontrollers (such as the Adafruit Feather M0 series).

Loom was established in 2019 as the main Arduino library for the OPEnS lab and has since gone through 4 serious iterations. The current library, Loom-V4 moved away from an overly modular approach implemented in Loom-V3 to a closely woven structure of inherited classes in V4. The library's parent classes (Module, Logger, Actuator, and Manager) provide a necessary base for all other features to build on.

This document is intended to be referenced for all feature updates and new implementations of the Loom-V4 library. It will be reviewed and contributed to by the current Loom software development team, and maintained and followed by future developers.

### ABSTRACT 

This document discussed the recommended practices and style for developers using the C/C++ language in the Loom-V4 repository. Guidelines are based on generally recommended software-engineering techniques, conventions, and industry resources from sources such as, the C STYLE GUIDE (NASA), and C++ STYLE GUIDE (GOOGLE). The guide provides preferred solutions to common C and C++ programming issues, illustrated through examples drawn from the Loom library and written in C.  

### LINKS TO INSPIRING GUIDES

**This guide is currently in development and _will_ be rewritten to more accurately accommodate the Loom-V4 library** 

https://ntrs.nasa.gov/api/citations/19950022400/downloads/19950022400.pdf

https://google.github.io/styleguide/cppguide.html 