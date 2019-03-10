# Introduction:

* [Introduction](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#introduction)
* [Technical goals](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#technical-goals)
* [Technical risks](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#technical-goals)
* [Branching](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#branching)
* [C++ Coding Standards Part 1: Style](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#Coding-Standards-Part-1-Style)
* [C++ Coding Standards Part 2: Performance and Safety](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#Coding-Standards-Part-2-Performance-and-Safety)
* [UML](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#uml)
* [Version List](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#version-list)
* [Target Hardware](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#target-hardware)
* [Performance Budgets](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#performance-budgets)
* [External libraries](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#external-libraries)
* [Build delivery method](https://github.com/cherry-glasses/Project-2-Game/wiki/Tech-Design-Document#build-delivery-method)

Tech Design Document for Clowns' F8, a game we are developing for project II, in CITM, and affiliate UNI of UPC, for developing the game we will use C++, SDL, and XML.

# Technical goals:

- Skill trees
- Chess Pathfinding 
- Synergies skills

# Technical risks:

- Multiple layers Map
- Enemy AI

# Branching:


We will have 4 main active branches: Master, Bug fix, and General Development, UI development.

The development ones are where we will work, we divided this in 2 because our game is a hard UI game, with that we mean that most of the gameplay is focused on the UI, if it’s necessary these 2 branches can have little subbranches to avoid conflicts if we are developing many features at the time. Before pulling to Development you must check the code compiles and does not crash.
Once we arrive at the release points and we don’t have any A-bug, we will push this branch to bug fix, there we will only fix bugs without implementing any new feature, once we are 200% secure that our build is absolute clean we will push it to master for a release, and again put it to development where we will work to the next release.





# Coding Standards Part 1: Style

Style guidelines are not overly strict. The important thing is that code is clear and readable with an appropriate amount of whitespace and reasonable length lines. A few best practices are also mentioned.

## Descriptive and Consistent Naming

 * We will use `snake_case` for variables

*Example:*
```cpp
int bullet_speed = 0;
```  
 
 * We will use `CamelCase` for functions and methods

 *Example:*
```cpp
int CreateEntity(entity_enum enum)
{
 //do stuff
}
;
```  

 * constants are all capital: `const int PI=3.14159265358979323;`

### Distinguish Private Object Data

We will ame private data with a `p_` prefix to distinguish it from public data.

### Distinguish Function Parameters

We will name function parameters with an `_` prefix.

### Example

```cpp
class MyClass
{
public:
  MyClass(int _data)
    : data(_data)
  {
  }
  
  int GetData() const
  {
    return data;
  }
  
private:
  int data;
};
```
## Use `nullptr`

## Comments

Comment blocks should use `//`, not `/* */`. Using `//` makes it much easier to comment out a block of code while debugging.

```cpp
// this function does something
int MyFunc()
{
}
```

To comment out this function block during debugging we might do:

```cpp
/*
// this function does something
int MyFunc()
{
}
*/
```

which would be impossible if the function comment header used `/* */`

## Include Guards

Header files must contain an distinctly named include guard to avoid problems with including the same header multiple times or conflicting with other headers from other projects

```cpp
#ifndef MYPROJECT_MYCLASS_HPP
#define MYPROEJCT_MYCLASS_HPP

namespace MyProject {
class MyClass {
};
}

#endif
```

## 2 spaces indent level. 

Tabs are not allowed, and a mixture of tabs and spaces is strictly forbidden. Modern autoindenting IDEs and editors require a consistent standard to be set.

```cpp
// Good Idea
int myFunction(bool _b)
{
  if (_b)
  {
    // do something
  }
}
```

## {} are required for blocks. 
Leaving them off can lead to semantic errors in the code.

```cpp
// Bad Idea
// this compiles and does what you want, but can lead to confusing
// errors if close attention is not paid.
for (int i = 0; i < 15; ++i)
  std::cout << i << std::endl;

// Bad Idea
// the cout is not part of the loop in this case even though it appears to be
int sum = 0;
for (int i = 0; i < 15; ++i)
  ++sum;
  std::cout << i << std::endl;
  
  
// Good Idea
// It's clear which statements are part of the loop (or if block, or whatever)
int sum = 0;
for (int i = 0; i < 15; ++i) {
  ++sum;
  std::cout << i << std::endl;
}
```

## Keep lines a reasonable length

```cpp
// Bad Idea
// hard to follow
if (x && y && MyFunctionThatReturnsBool() && caseNumber3 && (15 > 12 || 2 < 3)) { 
}

// Good Idea
// Logical grouping, easier to read
if (x && y && MyFunctionThatReturnsBool() 
    && caseNumber3 
    && (15 > 12 || 2 < 3)) { 
}
```


## Use "" For Including Local Files
... `<>` is [reserved for system includes](http://blog2.emptycrate.com/content/when-use-include-verses-include).

```cpp
// Bad Idea. Requires extra -I directives to the compiler
// and goes against standards
#include <string>
#include <includes/MyHeader.hpp>

// Worse Idea
// requires potentially even more specific -I directives and 
// makes code more difficult to package and distribute
#include <string>
#include <MyHeader.hpp>


// Good Idea
// requires no extra params and notifies the user that the file
// is a local file
#include <string>
#include "MyHeader.hpp"
```

## Initialize Member Variables
...with the member initializer list

```cpp
// Bad Idea
class MyClass
{
public:
  MyClass(int _value)
  {
    value = _value;
  }

private:
  int value;
};


// Good Idea
class MyClass
{
public:
  MyClass(int _value)
    : value(_value)
  {
  }

private:
  int value;
};
```

## Forward Declare when Possible

This:
```cpp
// some header file
class MyClass;

void DoSomething(const MyClass &);
```

instead of:

```cpp
// some header file
#include "MyClass.hpp"

void DoSomething(const MyClass &);
```

This is a proactive approach to simplify compilation time and rebuilding dependencies.



# Coding Standards Part 2: Performance and Safety

## Limit Variable Scope

Variables should be declared as late as possible, and ideally, only when it's possible to initialize the object. Reduced variable scope results in less memory being used, more efficient code in general, and helps the compiler optimize the code further.

```c++
// Good idea
for (int i = 0; i < 15; ++i)
{
  MyObject obj(i);
  // do something with obj
}

// Bad Idea
MyObject obj; // meaningless object initialization
for (int i = 0; i < 15; ++i)
{
  obj = MyObject(i); // unnecessary assignment operation
  // do something with obj
}
// obj is still taking up memory for no reason
```

## Use Exceptions Instead of Return Values to Indicate Error

Exceptions cannot be ignored. Return values, such as using `boost::optional`, can be ignored and if not checked can cause crashes or memory errors. An exception, on the other hand, can be caught and handled. Potentially all the way up the highest level of the application with a log and automatic restart of the application.


## Avoid global data

Global data leads to unintended sideeffects between functions and can make code difficult or impossible to parallelize. Even if the code is not intended today for parallelization, there is no reason to make it impossible for the future.

## Prefer pre-increment to post-increment 
... when it is semantically correct. Pre-increment is [faster](http://blog2.emptycrate.com/content/why-i-faster-i-c) then post-increment because it does not require a copy of the object to be made.

```cpp
// Bad Idea
for (int i = 0; i < 15; i++)
{
  std::cout << i << std::endl;
}


// Good Idea
for (int i = 0; i < 15; ++i)
{
  std::cout << i << std::endl;
}

```

## Const as much as possible
`const` tells the compiler that a variable or method is immutable. This helps the compiler optimize the code and helps the developer know if a function side effects. Also, using `const &` prevents the compiler from copying data unnecessarily. [Here](http://kotaku.com/454293019) are some comments on const from John Carmack.

```cpp
// Bad Idea
class MyClass
{
public:
  MyClass(std::string _value)
    : value(_value)
  {
  }

  std::string get_value() 
  {
    return value;
  }

private:
  std::string value;
}


// Good Idea
class MyClass
{
public:
  MyClass(const std::string &_value)
    : value(_value)
  {
  }

  std::string get_value() const
  {
    return value;
  }

private:
  std::string value;
}
```

# UML:

This UML is what are we using as the metastruct of our code, it's not the deffinitive because we will be upgrading it as work progress.

![](https://github.com/cherry-glasses/Project-2-Game/blob/master/Documents/Wiki_Resources/img/UML_1.jpg)

# Version List:

- 0.1 (15 March 2019)
        - Global map and first battle map
	- Isometric perspective camera
	- Enemy Entities base
	- Characters Entities base
	- XML templates
 	- UI Start Menu
	

- 0.2 (22 March 2019)
	- The first Character movement
	- The first Enemy movement
	- Pathfinding system
	- UI hud and movement
	- Inputs

- 0.3 (05 April 2019)
	- Enemies AI
	- New Character and attack
	- New Enemy and attack
	- UI Battle Menu
	
- 0.4 (12 April 2019)
	- New 2 Character
	- The first hability for the characters
	- Cut Scenes
	- UI Option Menu

- 0.5 (19 April 2019) 22 April Vertical Slide
	- Cut Scenes
	- Do Vertical Slide demostration
	- UI win/lose condition and time
	

- 0.6 (03 May 2019)
	- Cut Scenes
	- New map
	- New 2 Characters
	- New Enemy
	- Habilities tree

- 0.7 (10 May 2019)
	- Cut Scenes
	- New map
	- New 2 Characters
	- Minibosses

- 0.8 (17 May 2019) 19 May Alpha
	- New map
	- Final Boss
	- Special Habilities

- 0.9 (24 May 2019) 
	- Balance stadistics
	- Bugfix

- 1.0 (31 May 2019) 2 June Gold Versión
	- Bugfix
# System requirements (Target hardware):

This is the hardware requirements that a user needs to have to play our game.

HardWare: | Minimum Hardware:

CPU |  1.7 GHz or better

GPU | Must support OpenGL 2.1 or higher. Intel 3000 HD or better	

SO | windows Vista/7/8/10

Free RAM | 600 mb

HardWare: | Our target hardware specs:

CPU | Intel Core i7-2720QM @ 2.2GHz ( 8 CPUs)

GPU | nVidia 4200M	

SO | windows 10 


# Performance Budget:

The game will at 60 fps (frames per second).



# External libraries:

We will be using SDL libraries, also brofiller, XML and the C++ library STL.
We will use Visual Studio Community 2017 v15.5.6, paint.net v4.0.19 and Tiled.

# Build delivery method:

We will be using AppVeyor to generate release on every commit in the release branch. That is becauses the release branch is where we will have perfectly working builds that can be released.


[<- Prev](https://github.com/cherry-glasses/Project-2-Game/wiki/Art-Bible) ||  [Next ->](https://github.com/cherry-glasses/Project-2-Game/wiki/Quality-Assurence-Plan)
***
