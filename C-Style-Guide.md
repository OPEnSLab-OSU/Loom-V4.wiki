# STYLE GUIDE FOR EMBEDDED PROGRAMMING

<br></br>
### FOREWORD
Loom is an open-source, modular Arduino library developed by the _Openly Published Environmental Sensing (OPEnS) Lab at Oregon State University (OSU)_. It is been designed to help researchers and developers working on low-cost, field-deployable environmental monitoring systems to rapidly prototype and deploy sensor and actuator networks using SAMD21-based microcontrollers, such as the Adafruit Feather M0 series.

Loom was established in 2019 as the main Arduino library for the OPEnS Lab and has since gone through four major iterations. The current library, Loom-V4, moved away from the complex modular approach used in Loom-V3 to a simpler modular structure based on inherited classes. The library's parent classes, Module, Logger, Actuator, and Manager, provide a necessary base for all other features to build on.

This document is intended to be referenced for all feature updates and new implementations of the Loom-V4 library. It will be reviewed and updated by the Loom software development team, and is to be maintained as a guiding document for future developers.

<br></br>

### ABSTRACT 

This document discusses the recommended practices and style for developers using C/C++ in the Loom-V4 repository. Guidelines are based on generally recommended software-engineering techniques, conventions, and industry resources from the _NASA C STYLE GUIDE (NASA 1994), and NASA C++ STYLE GUIDE (NASA 2005)_. The guide provides preferred solutions to common embedded C and C++ programming issues, illustrated through examples primarily drawn from the Loom library and written in C+... +.  

<br></br>
### TABLE OF CONTENTS

1. **[Introduction](#10-introduction)**
   - [1.1 Purpose](#11-purpose)
   - [1.2 Audience](#12-audience)
   - [1.3 Approach](#13-approach)

2. **[Readability and Maintainability](#20-readability-and-maintainability)**
   - [2.1 Encapsulation and Information Hiding](#21-encapsulation-and-information-hiding)
   - [2.2 White Space](#22-white-space)
   - [2.3 Comments](#23-comments)
   - [2.4 Meaningful Names](#24-meaningful-names)

3. **[Program Organization](#30-program-organization)**
   - [3.1 Program Files](#31-program-files)
   - [3.2 README File](#32-readme-file)
   - [3.3 Standard Libraries](#33-standard-libraries)
   - [3.4 Header Files](#34-header-files)
   - [3.5 Modules](#35-modules)
   - [3.6 Makefiles](#36-makefiles)
   - [3.7 Standard Filename Suffixes](#37-standard-filename-suffixes)

4. **[File Organization](#40-file-organization)**
   - [4.1 File Prolog](#41-file-prolog)
   - [4.2 Include Directive](#42-include-directive)
   - [4.3 Defines and Typedefs](#43-defines-and-typedefs)
   - [4.4 Sequence of Functions](#44-sequence-of-functions)

5. **[Function Organization](#50-function-organization)**
   - [5.1 Function Prologs](#51-function-prologs)
   - [5.2 Function Arguments](#52-function-arguments)
   - [5.3 External Variable Declarations](#53-external-variable-declarations)
   - [5.4 Internal Variable Declarations](#54-internal-variable-declarations)
   - [5.5 Statement Paragraphing](#55-statement-paragraphing)
   - [5.6 Return Statement](#56-return-statement)

6. **[Data Types, Operators, and Expressions](#60-data-types-operators-and-expressions)**
   - [6.1 Variables](#61-variables)
   - [6.2 Constants](#62-constants)
   - [6.3 Variable Definitions and Declarations](#63-variable-definitions-and-declarations)
   - [6.4 Type Conversions and Casts](#64-type-conversions-and-casts)
   - [6.5 Pointer Types](#65-pointer-types)
   - [6.6 Pointer Conversions](#66-pointer-conversions)
   - [6.7 Operator Formatting](#67-operator-formatting)
   - [6.8 Assignment Operators and Expressions](#68-assignment-operators-and-expressions)
   - [6.9 Conditional Expressions](#69-conditional-expressions)
   - [6.10 Precedence and Order of Evaluation](#610-precedence-and-order-of-evaluation)

7. **[Statements and Control Flow](#70-statements-and-control-flow)**
   - [7.1 Sequence Statements](#71-sequence-statements)
   - [7.2 Selection Control Statements](#72-selection-control-statements)
   - [7.3 Iteration Control Statements](#73-iteration-control-statements)
   - [7.4 Severe Error and Exception Handling](#74-severe-error-and-exception-handling)

8. **[Portability and Performance](#80-portability-and-performance)**
   - [8.1 Guidelines for Portability](#81-guidelines-for-portability)
   - [8.2 Guidelines for Performance](#82-guidelines-for-performance)

9. **[C Code Examples](#90-code-examples)**
   - [3.1 Example Code](#31-example-code)
   - [2.3 Doxygen](#23-doxygen-comments)


## 1.0 INTRODUCTION

### 1.1 Purpose

The purpose of this document is to provide a clear recommended style for writing embedded C++ programs, where _good style_ is defined as,
  - Organized 
  - Easy to Read
  - Easy to Understand
  - Safe
  - Efficient
  - Maintainable
  - Portable

 
### 1.2 Audience 

This document is intended for developers working on the Loom embedded software for Arduino-based systems, although many of the guidelines also apply to general C++ development. It is assumed that the reader already has a working knowledge of C/C++; and therefore, it is not a “how to program in C++” tutorial. Instead, the goal is to present best practices that improve the clarity, reliability, and effectiveness of your C++ programs. 


### 1.3 Approach 

This document provides guidelines for organizing the content of C++ programs, files, and functions. It is intended to outline recommended best practices for structuring and placing variables, statements, and comments within an embedded C++ program. These guidelines aim to promote code that is easy to read, understand, and maintain throughout a software’s lifecycle. 

  - Software engineering principles are discussed and illustrated.
  - <mark> Key concepts are highlighted. </mark>
  - Code examples are provided to illustrate best practices


<br></br>
## 2.0 Readability and Maintainability
This section outlines the core principles that maximize the readability and maintainability of C++ programs:
  - Organize programs with encapsulation and information hiding techniques.
  - Enhance Readability through the use of white space.
  - Enhance understanding by adding comments.
  - Create meaningful names.
  - Follow ANSI C standards, when applicable.


### 2.1 Encapsulation and Information Hiding 

#### 2.1.1 Encapsulation

Encapsulation and information hiding techniques are intended to enhance the readability and maintainability of C++ code. <mark><strong>Encapsulation</strong> means grouping of elements.</mark> You can encapsulate on many different levels.
  - Organize programs into files (e.g. header files) to build cohesive yet physically separated programs via encapsulation of a single idea. 
  - Organize files into data sections and function sections
  - Organize functions into logically related groups within individual files.
  - Organize data into logical groups (data structures)


#### 2.1.2 Information Hiding

<mark><strong>Information Hiding</strong> refers to intentionally controlling the visibility (scope) of program elements.</mark>The scope of functions and variables are often controlled using C++ constructs. e.g: 
  - Encapsulating related information in header files then only including those header files when needed. 
    - For example, `#include <Loom_Manager.h>` would be included only in files whose functions require a manager.


### 2.2 White Space

White space encompasses blank lines, spaces, and indentation. Proper use of white space helps readers parse logical units of code, follow control flow, and distinguish between related and unrelated operations. Consistent spacing reduces cognitive load and improves maintainability over the lifetime of a project.

Effective use of white space means applying it deliberately rather than excessively. Overuse can fragment the code and obscure structure just as much as underuse can compress it into something unreadable. Strive for balance: group related lines together, separate major sections with a single blank line, and follow consistent indentation rules to make the program’s logic immediately apparent.


#### 2.2.1 Blank Lines

Careful use of blank lines between code "paragraphs" greatly improves readability by making the logical structure immediately apparent. Just as if writing an essay, blank lines signal the transition of ideas. The same principles applies within comments and code blocks: blank lines should be used intentionally to separate conceptual units, highlight important steps, and clarify the progression of logic. 

**`e.g.`**
```c
#include <Loom_manager.h>

#define BAUD_RATE      15000
#define SCK_SPEED_MHZ  1200000

int main(void)
{

  Manager manager("manager1");

  while(manager){
    printf("Name: %s\n", manager.name); 
  }

  return 0;
}
```


#### 2.2.2 Spacing
Good spacing enhances the readability between lexical components such as variables and operators. The following example will be used to demonstrate a difficult to read and error prone line of code.

**`Good Spacing:`**
```c
 *average = total* / *count; /* Compute an average */
```
**`Bad Spacing`**
```c
 *average=total*/*count; /* Compute an average */

 // Comment will start at the beginning of count (/*) and end at the end of average (*/) leading to compile errors.
 // This demonstrates an uncommon but very real issue caused by poor spacing. 
```
**`Comma Spacing`**
```c
 concat(a, b)
```


#### 2.2.3 Indentation

Use indentation to show the logical flow of your code. It is important to use consistent indentation throughout the program to achieve optimal readability. <mark><strong>The recommended indentation for blocks is +4 and for expressions is +5.</strong></mark>

**`e.g`**
```c

for (someLongExpression +
     anotherLongExpression)
{
    printf(" Adding ");
}
```


### 2.3 Comments 
Providing clear comments enhances readability by explaining aspects of the code that are not immediately obvious from the implementation alone. Developer decisions, assumptions, and non-obvious reasoning should be documented so that others can understand _why_ the code was written a particular way. Comments should be used judiciously: rely on clear code whenever possible, and add comments only when the intent, constraint, or rationale cannot be conveyed through the code itself.    

This section will discuss the different comment methods recommended for the Loom library.
- Boxed Comments &ndash; Use for prologs or section seperation.
- Block Comments &ndash; Use at the beginning of major sections as narrative description for that portion.
- Short Comments &ndash; Write on the same line as the code or data definition.
- Inline Comments &ndash; Write on the same level indentation as the code they describe.
- Doxygen Comments &ndash; Used to translate internal comments to the doxygen. Requires special doxygen symbols.

**`e.g. Boxed Comments`**
```c
   /***************************************
   * FILE NAME                            *
   *                                      *
   * PURPOSE                              *
   *                                      *
   ***************************************/

   **OR**

   /***************************************
    FILE NAME                            
                                        
    PURPOSE                              
                                         
   ***************************************/
```

**`e.g. Block Comments`**
```c
  /*
  *
  *
  */

  **OR**

  /*

  
  */
```

**`e.g. Short Comments`**
```c
  int count;      /*       number of current cycles */
  uint_8 maxSPI;  /* Max SCK speed for SPI protocol */

  **OR**

  int count;      // number of current cycles
  uint_8 maxSPI;  // Max SCK speed for SPI protocol 
```

**`e.g. Inline Comments`**
```c
for (int i = 0; i < length; i++)
{
  /* Prints the value at the current index 
   * of the array for every position                         
   */
  printf("arrayValue:%d\n", array[i]);
}

**OR**

for (int i = 0; i < length; i++)
{
  /* Prints the value at the current index 
    of the array for every position */
  printf("arrayValue:%d\n", array[i]);
}

**OR**
 
for (int i = 0; i < length; i++)
{
  // Prints the value at the current index 
  // of the array for every position                         
  printf("arrayValue:%d\n", array[i]);
}
```

**`e.g. Doxygen Comments`**
```c

** Example of Loom_manager.h with Doxygen comments**
** This does not cover all uses of Doxygen symbols,** 
** additional methods can be found here. https://www.doxygen.nl/manual/docblocks.html**
** If Doxygen is highly desired I recommend a seperate repo for dedicated Doxygen comments.**

#ifndef LOOM_MANAGER_H
#define LOOM_MANAGER_H

#include <ArduinoJson.h>
#include <vector>

class Module;

/**
 * @file Loom_Manager.h
 * @brief Declares the Manager class, the central coordinator for Loom modules.
 *
 * @details
 * The Manager owns the global JSON document, tracks registered modules,
 * and orchestrates initialization, measurement, packaging, and power
 * management for all Loom modules in a sketch.
 */

/**
 * @class Manager
 * @brief Central controller for Loom modules and data flow.
 *
 * @details
 * A Manager instance:
 * - Registers modules (e.g., sensors, radios, loggers).
 * - Owns a JSON document used to package data.
 * - Coordinates measurement and packaging phases.
 * - Manages power-up and power-down for all modules.
 *
 * Typical usage:
 * @code
 * Manager manager("DeviceName", 1);
 *
 * void setup() {
 *   manager.beginSerial(true);
 *   manager.registerModule(&sensor);
 *   manager.initialize();
 * }
 *
 * void loop() {
 *   manager.measure();
 *   manager.package();
 *   manager.display_data();
 * }
 * @endcode
 */
class Manager
{
public:
  /// Maximum size of the JSON buffer managed by this instance.
  static constexpr size_t MAX_JSON_SIZE = 1024;

  /**
   * @brief Construct a new Manager instance.
   *
   * @param devName      C-string device name for this manager.
   * @param instanceNum  Instance number used to distinguish devices.
   */
  Manager(const char* devName, uint32_t instanceNum);

  /**
   * @brief Register a module with the manager.
   *
   * @details
   * The module is stored along with its name. If modules of the same
   * type are added, the manager appends an address suffix to ensure
   * uniqueness (e.g., "BME280_1", "BME280_2").
   *
   * @param module Pointer to a Module instance that has been constructed
   *               but not yet initialized.
   */
  void registerModule(Module* module);

  /**
   * @brief Get the underlying JSON document.
   *
   * @return Reference to the internal DynamicJsonDocument used for
   *         packaging data.
   *
   * @note
   * Callers should avoid shrinking the document capacity.
   */
  DynamicJsonDocument& getDocument();

  /**
   * @brief Initialize the serial port for logging and debugging.
   *
   * @param waitForSerial If true, block until the serial port is ready
   *                      or a timeout elapses.
   */
  void beginSerial(bool waitForSerial = false);

  /**
   * @brief Initialize all registered modules.
   *
   * @details
   * Reads the device serial number, then calls initialize() on each
   * registered module. Sets the internal @c hasInitialized flag so that
   * subsequent calls to measure() and package() are allowed.
   */
  void initialize();

  /**
   * @brief Trigger a measurement cycle for all modules.
   *
   * @details
   * Calls measure() on each initialized module. If the manager has not
   * been initialized, an error is logged and no measurements occur.
   */
  void measure();

  /**
   * @brief Package the latest measurements into the JSON document.
   *
   * @details
   * Clears the JSON document, writes device identification and packet
   * number, then calls package() on each initialized module to add
   * their data into the "contents" array.
   */
  void package();

  /**
   * @brief Get (or create) the JSON object for a specific module.
   *
   * @param moduleName Name used to identify the module in the JSON.
   * @return JsonObject for the module's "data" field inside the
   *         contents array.
   */
  JsonObject get_data_object(const char* moduleName);

  /**
   * @brief Power up all registered modules.
   *
   * @details
   * Calls power_up() on each initialized module. If certain modules
   * (e.g., LTE) require special watchdog handling, this function
   * disables the watchdog as needed.
   */
  void power_up();

  /**
   * @brief Power down all registered modules.
   *
   * @details
   * Calls power_down() on each initialized module.
   */
  void power_down();

  /**
   * @brief Display all module data and the JSON document over serial.
   *
   * @details
   * Invokes each module's display_data() method, then pretty-prints
   * the internal JSON document to the logger or Serial.
   */
  void display_data();

  /**
   * @brief Serialize the JSON document into a character buffer.
   *
   * @param out Buffer to write the serialized JSON into.
   *
   * @pre @c out must have capacity of at least MAX_JSON_SIZE.
   */
  void getJSONString(char out[MAX_JSON_SIZE]);

  /**
   * @brief Pause execution for a specified duration.
   *
   * @param ms Milliseconds to wait.
   *
   * @note
   * This temporarily disables the internal timer while waiting.
   */
  void pause(uint32_t ms) const;

  /**
   * @brief Get the device name associated with this manager.
   *
   * @return NUL-terminated C-string device name.
   */
  const char* get_device_name() const { return deviceName; }

  /**
   * @brief Get the instance number associated with this manager.
   *
   * @return Instance number as a 32-bit unsigned integer.
   */
  uint32_t get_instance_num() const { return instanceNumber; }

private:
  /**
   * @brief Read and cache the microcontroller's unique serial number.
   *
   * @details
   * Reads a set of device-specific ID registers and converts them into
   * a hex string stored in @c serial_num.
   */
  void read_serial_num();

  char deviceName[100];       ///< Human-readable device name.
  char serial_num[33];        ///< Hex-encoded device serial number.
  uint32_t instanceNumber;    ///< Instance number for this device.
  uint32_t packetNumber = 0;  ///< Incremented for each packaged data frame.
  bool hasInitialized = false;

  DynamicJsonDocument doc;
  JsonArray contentsArray;
  std::vector<std::pair<const char*, Module*>> modules;
};

#endif // LOOM_MANAGER_H
```


### 2.4 Meaningful Names

Names should be self explanatory. Meaning your variable names and your function names should clearly reflect what they will be returning or what data they will hold. 

Ex - Bad
```cpp
    data[0] = mpu.getAngleX();
    data[1] = mpu.getAngleY();
    data[2] = mpu.getAngleZ();
```

Ex - Good
```cpp
    angle[0] = mpu.getAngleX();
    angle[1] = mpu.getAngleY();
    angle[2] = mpu.getAngleZ();
```

<em> It is also important that you attach units to packaged measurements </em>

Ex - Bad

```cpp
    json["pitch"] = angle[0];
    json["roll"] = angle[1];
    json["yaw"] = angle[2]; 

```

Ex - Good

```cpp
    //pitch, roll, and yaw may be self explanatory for those familiar with the terms, but nice to add extra clarity for those who may work on the code and are not familiar
    json["roll_deg_x"] = angle[0];
    json["pitch_deg_y"] = angle[1];
    json["yaw_deg_z"] = angle[2];

```

#### 2.4.1 Naming

- Global Definitions use __CAPITALIZATION__
 
`e.g. #define WATCHDOG_TIMEOUT 1000`
- Class Definitions use __Single_Caps__
 
`e.g. class Manager`
- Function Definitions use __camelCase__ or __under_score__

 `e.g. void beginSerial(bool waitForSerial = true)`
- Variable Definitions use  __camelCase__ or __under_score__
 
`e.g. byte alternativeAddress 0x11`

`e.g. byte default_address`

> _Note:_ The choice to use camelCase or under_score depends on readability and preference. Granted it remains consistent throughout the program. 


<br></br>
## 3.0 PROGRAM ORGANIZATION

<br></br>
### 3.1 Program Files
In the Loom framework, you will not use a traditional main.cpp file to run your code. Instead, Arduino-style .ino files are used to assemble and execute your program. Within these .ino files, you will create the Manager object, Hypnos object, and any sensor objects required for your deployment.
You can reference the basic [example code here](#31-example-code), which outlines the general structure that nearly all Loom .ino files follow.

<br></br>
### 3.2 README File
The README file is typically used for in-depth walkthroughs of your program structure. It may also contain documentation on design decisions, architectural choices, unresolved issues, or any other context needed to understand how the program works.

<br></br>
### 3.3 Standard Libraries
Many commonly used libraries in Loom are included automatically through higher-level wrapper headers such as Loom_Manager.h, Module.h, and core headers like logger.h.
While there are no mandatory standard libraries for creating new sensors, some should be avoided—most notably the <string> library. Its dynamic allocation behavior can significantly increase memory usage on embedded systems, making it best to avoid unless absolutely necessary.

<br></br>
### 3.4 Header Files

The first header included in every .ino must be Loom_Manager.h. This file is a dependency for most other Loom components, including sensor headers. For this reason, all sensor headers should be included after the Manager header.

Within each sensor’s header file, you will typically include an additional hardware-specific library that provides low-level functions for register access, calculations, and device communication. This structure allows rapid prototyping and cleaner separation of hardware logic from Loom’s internal architecture.

Loom uses a consistent naming convention for headers:
Loom_<Name>.h
Examples include Loom_Manager.h, Loom_MPU6050.h, and others.

<br></br>
### 3.5 Modules
Modules—distinct from “module objects” in Loom—contain the classes, functions, constructors, variables, constants, and logic that implement framework features.

Most .cpp files written in Loom will be module files. For sensor modules, these typically include implementations of:

initialize()

measure()

package()

Optional additions may include:

power-up or power-down routines

helper functions for calculations or state management

Modules form the core behavioral logic of Loom.

<br></br>
### 3.6 Makefiles
Unlike traditional C++ development, Loom does not require explicit Makefiles. The Arduino IDE handles compilation and dependency management automatically based on the selected board profile.

<br></br>
### 3.7 Standard Filename Suffixes
The three file types used most commonly in Loom development are:

.cpp — implementation files

.h — header files

.ino — Arduino sketch files used to assemble the program


<br></br>
## 4.0 FILE ORGANIZATION

Each source file should follow the same simple structure. This helps everyone read and understand the code quickly. Files should start with a short description, list needed headers, define constants and types, declare external data, and then list functions in a clear order.

<br></br>
### 4.1 File Prolog
Each source file should follow the same simple structure. This helps everyone read and understand the code quickly. Files should start with a short description, list needed headers, define constants and types, declare external data, and then list functions in a clear order.

Example:
```cpp
/*
 * Good prolog goes here...
 */
```

<br></br>
### 4.2 Include Directive

Place all `#include` lines immediately after the prolog. If a file directly uses something, it must include that header itself. Do not rely on another header to pull it in “indirectly.” Only include what the file actually needs. This ensures headers can be safely edited or removed without breaking unrelated files.

Include order:
1. Arduino / standard library headers
1. Third-party libraries
1. Project headers

<br></br>
### 4.3 Defines and Typedefs

After includes, list all constants, macros, and type aliases needed by this file.
Guidelines:
- Prefer named constants (constexpr, enums, or simple #define when necessary).
- Use clear, descriptive names for types and constants.
- Keep all type and constant definitions at the top of the file so they are easy to find.
- Avoid macros unless a constant or expression cannot be expressed another way.
- Do not redefine types or constants that already exist in shared headers—put shared items in a common header instead.

<br></br>
### 4.4 Sequence of Functions

Order functions in a clear and predictable way:
- Public functions (called from other files)
- Internal helper functions (file-scope only)
- Interrupt handlers, if used


<br></br>
## 5.0 FUNCTION ORGANIZATION

General Function Rules
* Function names should be camelCase.
* Always include a Function Prolog comment with the required components listed below.
* Only provide comments inside of the functions for difficult to comprehend code that can't be simplified.
* Functions should generally be less than 100 lines (unless there is no clean way to separate discrete tasks of the function).
* Functions should address one atomic purpose. Additional purposes in the function should be split into other functions.
* For function naming, functions that are void or return non-boolean values should be imperative verb phrases describing the function's actions, or a noun phrase. Functions returning booleans may be named in a predicate-clause phrase.
  * imperative verb phrase examples
    * obtainNextToken
    * incrementLineCounter
  * noun phrase examples
    * topOfStack
    * sensorReading
  * predicate-clause phrase examples
    * stackIsEmpty
    * fileIsSaved

<br></br>
### 5.1 Function Prologs

Every function used should have a function prolog to introduce it. Class methods should have a Prolog in their header files. A function prolog is a structured comment that provides meta information about the function. The meta data entailed in the prolog should include the function name, purpose, arguments, return value, and any extraneous notes the function author wishes to make users of the function aware of. Each piece of metadata should use the doxygen tag to label what it is (@brief, @param, @return, @note).

The prolog should start with a brief descriptive comment of the functions purpose, followed by a more in depth description.

The arguments should be listed, each taking up their own line, documenting the argument's I/O, name, type, and brief description. It should also be clear whether it's an input argument (used by the function) or an output argument (adjusted in the function, and used outside of the function). Input arguments should fall under an "Input Arguments" section, and output arguments should fall under an "Output Arguments" section. The sections should always be explicitly included, even if the function only uses input arguments, output arguments, or no arguments at all. Additionally, all arguments should first list an [in] or [out] tag for their input and output type before their name. All types and descriptions should start on in the same space after the argument name. The space they match on should be at least 2 spaces away from the last space used by the longest argument.

**Example**
```c++
/**
 * @brief Parses an unsigned integer from a string.
 *
 * This function attempts to convert the given input string into an integer.
 * If the conversion succeeds, the parsed value is returned and
 * isParsed is set to true. If the string does not represent a valid integer,
 * or if the parsed integer cannot fit into the size of a uint32_t,
 * isParsed is set to false and the output value is set to 0.
 *
 * - Input Arguments -
 * @param [in] inputArray   const char* The array of characters to parse.
 *
 * - Output Arguments - 
 * @param [out] isParsed    bool Reference to a boolean to measure success of parsing efforts. 
 *                          This variable acts as an additional output that will be set to true on successful
 *                          parsing and false on failure.
 *
 * @return uint32_t  the value extracted from the parsing operation completed.
 *
 * @note This function does not throw exceptions. It uses output parameters
 *       to report parsing success or failure.
*/
uint32_t parseForInteger(const char* inputArray, bool& isParsed) {
```

<br></br>
### 5.2 Function Arguments
Function arguments must always be declared where the function is defined, in the parenthesis directly after the function name. Explanations are not needed at these declarations, as explanations will have already been provided in the function prolog.

**Example**
```c++
uint32_t parseForInteger(const char* inputArray, bool& isParsed) {
  ...
}
```

<br></br>
### 5.3 External Variable Declarations
External variables (globals defined outside the current function) should generally be declared once at file scope or in a header file, not repeatedly inside individual functions. Most functions should not need to re-declare external variables with extern.

However, a function may include an extern declaration when the author intends to explicitly highlight the function’s dependency on a global variable. This can make those dependencies clearer to readers without requiring them to inspect the entire file.

When used, extern declarations must appear at the top of the function body, before internal variable declarations.

**Example**
```c++
uint32_t parseForInteger(const char* inputArray, bool& isParsed) {
  extern char* currChar = input;
  ...
}
```

In general, global state externs should be minimized. Use extern declarations inside functions sparingly, only when calling attention to a global dependency improves clarity.

<br></br>
### 5.4 Internal Variable Declarations
Internal (local) variables of the function should be declared after the external variables. They should be declared nearby where they are first used (ideally within the same Statement Pragraph). Internal variables should follow the following rules:
* All internal variables should be aligned on the same space
* Declare each internal variable on a separate line
* Only leave explanatory comments on variables that are difficult to follow throughout the code
* Comments on variables must be left on the same line as the variable's declaration
* If a group of functions uses the same variable or repeat parameter, call that variable/parameter by the same name in each function.
* Avoid overshadowing variables at higher scopes by naming more locally scoped variables the same name. Different variables in different scopes should have different names.

<br></br>
### 5.5 Statement Paragraphing
Group related declarations and statements together into logical bunches, called statement paragraphs, separated by blank lines. Additionally, inline comments can be added to explain difficult to understand code (generally, code should be written in a self describing way, such that comments become redundant). Comments explaining variables in a statement paragraph should all be aligned on the same space, at least 2 spaces to the right of the longest variable name. Comments describing complex statement paragraphs should be placed above the statement paragraph, aligned with the first character on the left of the paragraph.

**Example**
```c++
uint32_t parseForInteger(const char* inputArray, bool& isParsed) 
{
    if (inputArray == nullptr) {
        isParsed = false;
        return 0;
    }

    uint32_t result = 0;
    bool hasDigits = false;

    for (const char* p = inputArray; *p != '\0'; ++p) {

        // If the character is not a digit, parsing fails
        if (*p < '0' || *p > '9') {
            isParsed = false;
            return 0;
        }

        hasDigits = true;

        // Accumulate digit while checking for overflow
        uint32_t digit = static_cast<uint32_t>(*p - '0');
        if (result > (UINT32_MAX - digit) / 10) {
            isParsed = false;                              // overflow would occur
            return 0;
        }

        result = result * 10 + digit;
    }

    isParsed = hasDigits;       // must have parsed at least one digit
    return isParsed ? result : 0;
}
```

<br></br>
### 5.6 Return Statement
The following rules for return statements must be upheld
* expressions should only be used in the return statement such that it does not interfere with readability and ease of understanding.
* Always declare the return type of a function.


<br></br>
## 6.0 DATA TYPES, OPERATORS, AND EXPRESSIONS

Use simple, clear types and expressions. Prefer readability and predictability over clever code.

<br></br>
### 6.1 Variables

- Use clear, descriptive names.  
- Keep variable scope as small as possible.  
- Initialize variables when you define them.  
- Avoid global variables unless necessary.

<br></br>
### 6.2 Constants

- Use named constants instead of magic numbers.  
- Keep all constants easy to read and grouped near the top of the file.  
- Prefer simple constant forms (numeric literals, enums, or macro constants when required).
- Avoid making unnecessary copies of any variable or object, use a const reference to access values without modifications. When mutation is required, explicitly create a copy instead.

<br></br>
### 6.3 Variable Definitions and Declarations

- Define variables close to where they are used.  
- If a variable is shared between files, declare it with `extern` in a header and define it once in a `.cpp` file.  
- Do not define the same variable in multiple places.

<br></br>
### 6.4 Type Conversions and Casts

- Prefer implicit conversions when they are safe and obvious.  
- When casting is required, use the simplest and clearest form.  
- Document casts that might lose data or change meaning.  
- Avoid unnecessary casts.

<br></br>
### 6.5 Pointer Types

- Use pointers only when needed (e.g., buffers, hardware interfaces).  
- When working with pointers, check for null before use when appropriate.  
- Keep pointer arithmetic minimal and easy to understand.  
- Clearly document ownership when pointers refer to shared or long-lived data.

<br></br>
### 6.6 Pointer Conversions
Programs should avoid pointer conversions whenever possible. If you do need to use a pointer conversion consider the following.
- Use __nullptr__ (not NULL or 0, although 0 is acceptable). Always check if a pointer is nullptr before dereferencing it. If a pointer is nullptr when dereferencing it, the program will likely crash. 
  ```c
  Foo* p1 = nullptr;      // preferred
  Foo* p2 = 0;            // allowed but avoid

  if (i != nullptr) {  
    *i = 10;              // Checking for nullptr
  }
  ```
- Allocation functions should be __avoided__ in embedded systems. If you must allocate something dynamically always use `malloc` and `sizeof`. Be sure you cast the void* to the correct pointer type. 
  ```c
  void* mem = std::malloc(count * sizeof(Packet));
  if (mem == nullptr) {
      // handle allocation failure
  }
  Packet* pkt = static_cast<Packet*>(mem);
  ```
- Pointers can be recast to objects of __smaller size__ and recast back to the __original type__. You must avoid recasting pointers to larger objects. This is typically done for byte views of an object before IO operations.
  ```c
  // Good: view a 32-bit value as bytes for I/O
  std::uint32_t value = 0x12345678;
  std::uint8_t* bytes =
      reinterpret_cast<std::uint8_t*>(&value);
  send_bytes(bytes, sizeof(value));

  // Good: convert back to the original type
  std::uint32_t* original =
      reinterpret_cast<std::uint32_t*>(bytes);

  // Bad: reinterpret bytes as a larger / different type
  std::uint8_t* p = buffer;
  double* d = reinterpret_cast<double*>(p);   // undefined behavior
  ```
- Respect __volatile__ and __const__ objects. Never cast away volatile/const especially for hardware registers to optimize IO, the compiler can reorder and remove them (very bad).
- Do not recast one pointer type to an unrelated type. 
  ```c
  float  f = 1.0f;
  std::uint32_t* p = reinterpret_cast<std::uint32_t*>(&f);  // undefined

  std::uint32_t bits;
  std::memcpy(&bits, &f, sizeof(f));                        // defined
  ```  

<br></br>
### 6.7 Operator Formatting
- Do not put space around __primary operators__ ->,., and [].
  ```c 
  m->n, m.n, m[i] 
  ```
- Do not put space before __parentheses__ following function names. Within those functions do not put space between the expressions and parentheses.
  ```c
  myfunc(e, x) {return 0;}
  ```
- Do not put spaces between __unary operators__.
  ```c
  i++ i-- !a ~b -c *p &d
  ```
- Casts are the __exception__. _do put a space between a cast and its operand_.
  ```c
  volatile uint32_t* reg = (volatile uint32_t*) GPIOA_BASE;
  ```
- Always put space between __assignment operators__.
  ```c
  a1 = a2;
  ```
- Always put space around __conditional operators__.
   ```c
  a1 = (b < a) ? b : a;
  ```
- __Commas__ should have one space (or newline).
  ```c
  strcmp(a, b)
  ```
- __Semicolons__ should have one space (or newline) after them.
  ```c
  for (i = 0; i < n; i++) {return 0;}
  ```
- __Other operators__ should generally have one space on either side of the operator.
  ```c
  x + y   a < b && b < c
  ```
- __Occasionally__ operators may appear with no space between them, but this should be impact readability -- If that is of concern then a space should be used.
 ```c
  if ((a < b) && (a1==b1)) {return 0;}
  ```
- Use __commas__ sparingly. An appropriate use case would look like...
  ```c
  for (i = 0, j = 1; i < 5; i++, j++) ...
  ```
- __Always__ parenthesize shifts and mask operations.
  ```c
  reg |= (1u << pin);
  mode = (reg >> 4) & 0x03;
  reg = (reg & ~(MASK << shift)) | ((value & MASK) << shift);
  ```
<br></br>
### 6.8 Assignment Operators and Expressions
Both C and C++ are expression languages meaning an assignment statement such as, "a = b" not only produces an assignment but also a value that can be used in a larger context. _It is recommended that you use this vary sparingly in embedded programming._ They often reduce readability, hide side-effects, and make debugging more difficult.

```c
e.g. Embedded assignment
Good:
while ((c = getchar()) != EOF) {
    statement_1;
    statement_2;
    statement_n;
}

Bad:
// If statements are used to check conditions not assign variables.
if ((total = get_total()) == 10)
    printf("goal achieved\n");

e.g. Non embedded assignment
Good: 
int total = get_total();
if (total == 10) {
    printf("goal achieved\n");
}

e.g. Embedded assignment in conditional
Acceptable:
// Not recommended unless absolutely necessary.
if (int total = get_total(); total == 10) {
    printf("goal achieved\n");
}
```

<br></br>
### 6.9 Conditional Expressions
In C and C++, conditional expressions allow you to evaluate two or more expressions and assign results.
```c
e.g. if else statement 

if (a < b)
    c = a; 
else:
    c = b;
```
Could be expressed the following way using conditional expression:
```c
c = (a < b) ? a : b;
```
Some conditional expressions appear less natural and could be better expressed using a statement. If an algorithm can be written in a clear and understandable manner using a conditional expression then it can be recommended to improve the readability and maintainability. Do not use conditional expressions if you can express the algorithm in a more clear and maintainable way without. 

_Use comments to aid the readability and understanding of conditional expressions_
```c
e.g. Good:
c = (a < b) ? a : b;  // c = Min(a,b)

e.g Bad:
c = (a == b) ? d + f(a) : f(b) - d;
```

<br></br>
### 6.10 Precedence and Order of Evaluation
Modern C++ (C++17 and later) defines evaluation order more clearly than older C/C++ standards, but **you should still avoid relying on implicit order unless the rules guarantee it**.

C++17 guarantees that certain expressions are evaluated **left-to-right**, including:

- The left-hand side of an assignment is evaluated before the right-hand side.
- Operands of `&&`, `||`, and `?:` are evaluated in a defined order.
- The object expression is evaluated before the function call operator `()`.

However, **function argument evaluation order is still unspecified**.

For the full list of rules, refer to  
**cppreference.com → “Order of Evaluation”**  
**cppreference.com → “Operator Precedence”**

```c
a[i] = i++;          // C++17 guarantees: a[i] is evaluated before i++
                     //   Well-defined in C++17 and newer.

int a() { return std::puts("a"); }
int b() { return std::puts("b"); }
int c() { return std::puts("c"); }
 
void z(int, int, int) {}
 
int main()
{
    z(a(), b(), c());       // all 6 permutations of output are allowed
    return a() + b() + c(); // all 6 permutations of output are allowed
}

Possible output:
b
c
a
c
a 
b
```


<br></br>
## 7.0 STATEMENT AND CONTROL FLOW
This section will cover the conditional statements and control flow statements provided by C++. A __statement__ is best used when a computation or decision is too complex for a single expression and must be spread out. Statements provide pieces of logic that the a developer can easily step through and visualize what the program is doing, making it easier to debug and maintain.

Control flow statements allow developers to explicitly direct the order in which code executes, whether conditionally, repeatedly, or by branching paths. When used correctly, a programs logic becomes clearer and traceable, allowing a developer to step through execution and understand the programs state during execution. 
    
<br></br>
### 7.1 Sequence Statements
The order of statements is crucial to avoiding undefined behavior. Typically C++ will execute lines from top to bottom but what will occur when there are multiple statements on a single line? It is recommended to write statements on separate lines except when they are within a For loop. 

```c
e.g. Good

i = 0;
buffer[i] = data[i]; 
i++;

i = 0;
i = i + 1;

e.g. Bad

i = 0;
buffer[i++] = data[i++]; /* Undefined behavior due to unsequenced modification of I */ 

foo(i++, i++)            /* C++ has an unspecified order of evaluation within function arguments. */

``` 

<br></br>
### 7.2 Selection Control Statements


<br></br>
### 7.3 Iteration Control Statements
TBC

<br></br>
### 7.4 Severe Error and Exception Handling
TBC


<br></br>
## 8.0 PORTABILITY AND PERFORMANCE
This section outlines important considerations regarding portability and performance. Before introducing new functionality, developers should determine if they require a new method or a solution already exists. To do this you must be familiar with your code base. 

Additionally it is important to ensure programs you write are efficient in practice. Avoid unnecessary conditions and redundant loops that extend the time in which the program is busy. This requires considering how a program step will interact with the program as a whole.

<br></br>
### 8.1 Guidelines for Portability

- Use ANSI/ISO C++ whenever available.
- Give thought to how portability is affected when improving performance.
- Consider optimizing at the start rather than later down the line. It is much harder to go back and change designs after they are implemented. 
- Pass in large arguments such as instances of classes, or structs, to functions as const references when arguments do not need to be modified. Pass as reference when they do need to modified. 
- Place common typedefs in central header files for easier portability and higher precision. 

<br></br>
### 8.2 Guidelines for Performance
- For efficiency minimize the number of constructor/destructor calls: this can be done by avoiding local class/struct declarations and instead passing large objects only as references. Use __const reference__ for object that do not need to be modified or reference those that require modification. 
- Use exceptions in only exceptional circumstances. Do not use exceptions as a way of only returning messages instead they should be used to do something.
- If performance is not an issue or minuscule, then the code should be written so that it is easy to understand.
- Minimize redundant I/O operations.
- Use unary operations when possible.
- Use struct assignments rather than copying fields individually.


<br></br>
## 9.0 CODE EXAMPLES

<br></br>
### 3.1 Example Code
[3.1 Program Files](#31-program-files)
```cpp
//Loom manager must be included first in every .ino file. 
#include <Loom_Manager.h>
#include <Loom_Hypnos.h>
//I2C will be the protocol for many sensors, but this path may change if using analog, SPI, Digital, or other type of protocol
#include <Sensors/I2C/SensorFolder/Loom_Sensor.h>

Manager manager("Device", 1);

// Create a new Hypnos object setting the version to determine the SD Chip select pin
//Loom_Hypnos(Manager& man, HYPNOS_VERSION version, TIME_ZONE zone, bool use_custom_time = false, bool useSD = true)
Loom_Hypnos hypnos(manager, HYPNOS_VERSION::V3_3, TIME_ZONE::PST);

SensorClass sensor(manager);

//setup will run each of these exactly once after board is flashed then powered. 
void setup(){

  // Start the serial interface
  manager.beginSerial();

  // Enable the hypnos rails
  hypnos.enable();

  // Initialize the manager
  manager.initialize();

  // Register the ISR and attach to the interrupt
  hypnos.registerInterrupt(isrTrigger);
}

void loop(){
   // put your main code here, to run repeatedly:
 
   // Measure the data from the sensors
   manager.measure();
 
   // Package the data into JSON
   manager.package();
 
   // Print the JSON document to the Serial monitor
   manager.display_data();
 
   // Wait for 5 seconds
   manager.pause(5000);

}
```

<br></br>
### 2.3 Doxygen Comments
[2.3 Comments](#23-comments)
```c
@𝐚𝐮𝐭𝐡𝐨𝐫
Starts a paragraph where one or more author names may be entered.

@𝐜𝐥𝐚𝐬𝐬 <name> [<header-file>] [<header-name>]
Indicates that a comment block contains documentation for a class.
Optionally a header file and a header name can be specified.

@𝐝𝐚𝐭𝐞 <date description>
Starts a paragraph where one or more dates may be entered.

@𝐝𝐞𝐟𝐠𝐫𝐨𝐮𝐩 <name> <group title>
Indicates that a comment block contains documentation for a group of classes,
files, or namespaces.

@𝐞𝐧𝐝𝐥𝐢𝐧𝐤
Ends a link that is started with the @link command.

@𝐞𝐧𝐮𝐦 <name>
Indicates that a comment block contains documentation for an enumeration.

@𝐞𝐱𝐚𝐦𝐩𝐥𝐞 <file-name>
Indicates that a comment block contains documentation for a source code example.

@𝐞𝐱𝐜𝐞𝐩𝐭𝐢𝐨𝐧 <exception-object> <exception description>
Starts an exception description for an exception object.

@𝐟𝐢𝐥𝐞 [<name>]
Indicates that a comment block contains documentation for a source or header file.

@𝐟𝐧 <function declaration>
Indicates that a comment block contains documentation for a function.

@𝐢𝐧𝐜𝐥𝐮𝐝𝐞 <file-name>
Includes a source file as a block of code.

@𝐢𝐧𝐭𝐞𝐫𝐟𝐚𝐜𝐞 <name>
Indicates documentation for an interface.

@𝐥𝐢𝐧𝐤 <link-object>
Creates a link to an object. Must end with @endlink.

@𝐧𝐚𝐦𝐞 <header>
Turns a comment block into a header definition of a member group.

@𝐧𝐚𝐦𝐞𝐬𝐩𝐚𝐜𝐞 <name>
Documents a namespace.

@𝐩𝐚𝐜𝐤𝐚𝐠𝐞 <name>
Documents a Java package.

@𝐩𝐚𝐫𝐚𝐦 <parameter-name> <parameter description>
Starts a function parameter description.

@𝐫𝐞𝐭𝐮𝐫𝐧 <description>
Describes a return value.

@𝐫𝐞𝐭𝐯𝐚𝐥 <return value> <description>
Describes a specific return value.

@𝐬𝐭𝐫𝐮𝐜𝐭 <name> [<header-file>] [<header-name>]
Documents a struct.

@𝐭𝐞𝐬𝐭 <paragraph>
Starts a test case description.

@𝐮𝐧𝐢𝐨𝐧 <name> [<header-file>] [<header-name>]
Documents a union.

@𝐯𝐚𝐫 <variable declaration>
Documents a variable or enum value.

@𝐯𝐞𝐫𝐬𝐢𝐨𝐧 <version number>
Starts a paragraph with version strings.

@𝐰𝐚𝐫𝐧𝐢𝐧𝐠 <warning message>
Starts a paragraph with warning messages.
```

<br>
### LINKS TO IMPORTANT PAGES

https://ntrs.nasa.gov/api/citations/19950022400/downloads/19950022400.pdf

https://ntrs.nasa.gov/api/citations/20080039927/downloads/20080039927.pdf

https://cppreference.com/
