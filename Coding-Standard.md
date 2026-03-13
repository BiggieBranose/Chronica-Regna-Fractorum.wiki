# Coding Standard for CRF
[Conding standard or convention](https://en.wikipedia.org/wiki/Coding_conventions) for project Chronica Regna Factorum (**CRF**).

Conventions based on [Mantid CPP Standards](https://developer.mantidproject.org/Standards/CPPStandards.html)

If you realize there is something that isn't on this list that you think is needed, add it.

## Files

- **Header files**: All header files use the file extension `.h`
- **Code files**: Code files use the file extension `.cpp`

All `.cpp` files must have a corresponding `.h` file.

File names should be short and descriptive. Use all lower-case for file names. Internal words are separated with an underscore. E.g. `player_class.h`

## Header files

### Layout of header files

The order of content in header files should be the following:
- `#pragma once` to prevent duplicate imports
- `#include` directives, in the following order
  - Local header files
  - 3rd party library headers
  - System `#include` directives
- Any required namespace(s)
- Forward declarations of other classes
- Global constants, enums and typedefs
- Class definition in the following order:
  - Public methods 
    - Constants, enums and types
    - Constructors and destructors
    - Functions and operators
  - Protected functions
  - Private methods
    - Constants, enums and types
    - Functions
    - Variables
  - Bodies of inline functions and member functions

A header file should usually only contain a single class. The exception is for internal utility classes, and small, highly relevant classes.

## Function headers

It's preferred to put header comments above all function definitions to describe the function. The header file only needs documentation for items that don't appear in the `.cpp` file (i.e. class, member variables, etc.). Short comments may optionally be included.

Example header file function declaration:
```cpp
/// Gets 2D coordinates of actor
float[2] getCoordinates(Actor actor);
```
Example CPP file function definition:
```cpp
/** Sets 2D position of actor
 *
 * @param actor Pointer to actor to move
 * @param pos Position in 2D space
 *
 */
void setActorPosition(Actor* actor, float pos[2]){
    // Code here
}
```

## Names

All names should be simple, yet descriptive. Avoid long, complicated names. If needed, use abbreviations.

| Example names | Description |
| :-- | :-- |
| `function` | Short enough, but not descriptive |
| `realTimeMovementCalculationForGame` | Descriptive enough, but too long |
| `movementCalc` | Descriptive, yet short enough. This is good |


- **Constants**: All upper case. Internal words are separated by underscore. E.g. `DEFAULT_SPEED`
- **Classes, namespaces, structs, enums, typedefs**: Pascal case. Start with upper case, then use lower case. Internal words also start with upper case. E.g. `PlayerStats`
- **Functions**: Camel case. Start with lower case. Internal words after the first start with upper case. E.g. `playerMovement`
- **Variables**: Primarily camel case. Use unique and descriptive names. Avoid using type prefixes, unless absolutely necessary.
- **Scope prefixes**:
  - **Global scope**: Prefix with `g_`
  - **Static scope**: Prefix with `s_`
  - **Non-static scope**: No prefix
- **Local variables as loop counters**: These may use very short, non-descriptive names. E.g. `i, j, k` in for-loops.

## Preprocessors

The use of pre-processors should be minimal and only when necessary. Instead, use alternatives:
- Use `const` and `typedef` instead of `#define` for constants and type aliases
- Use functions rather than macros

Other conventions:
- For `#include` statements, use quotes (`""`) for local header-files and third-party header-files, and angle brackets (`<>`) for system libraries
- Header files should only include other header files in the project that are necessary

## Classes and Namespaces

- There should only be one namespace or class declared in each header. See ****Layout of header files**** for exception
- There should only be one namespace or class defined per body file (See exception above). All definitions for that class/namespace should be in a single file (unless this creates an unmanageably large file)
- Data members should normally be private. Access to data from other classes should be through protected or public methods.
- Constructors should initialize all its member variables that do not have a default constructor
- All base classes must have virtual destructors