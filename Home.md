# Purpose of the Undo Redo Framework
Purpose of this framework is to support a customizable undo / redo framework for interactive applications with a default reference implementation.

A detailed documentation is found in my OODPScript.pdf  
Ask for Workshops and Scripts at http://www.gerdhirsch.de/Seminare.html

Abstractions used by applications are:
* Command to implement application specific Commands
* UndoRedoManager to manage undo, redo and state changes of the application
* CompositeCommand to manage multiple Commands as one
* UndoRedoStack to manage only undo and redo with out state changes

The Framework provides for each Abstraction a default implementation *Impl.

![Framework Design](https://github.com/GerdHirsch/Cpp-UndoRedoFramework/blob/master/UndoRedoFramework/UndoRedoFrameworkInterfacesAndImplementations.png)

## Command Pattern (GoF)
This Framework is based on the Design Patterns of the GoF  
called Command Pattern  and Composite Pattern.
UndoRedoManager is Invoker  
it establishes the possibility to track modifications
UndoRedoManager extends UndoRedoStack  
UndoRedoStack is the common infrastructure for UndoRedoManager and CompositeCommand

## Composite Pattern (GoF)
There is also a CompositeCommand for user defined sequences of commands, called makros 
and programmable multiple Commands

## Tests
Tests are provided in folder Test
for UndoRedoStack, UndoRedoManager and CompositeCommand  
and are usage examples based on a simple Calculator and Plus and Minus Commands  
Common Test Base is class UndoRedoTest.
Because the implementation of UndoRedoManager uses exlusiv delegation or inheritance, the tests are implemented as C++ templates, so they are able to handle this.
The tests are based on the C++ Unit Test Easy CUTE Framework: http://cute-test.com/
[Test Design](https://github.com/GerdHirsch/Cpp-UndoRedoFramework/wiki/Test-Design) is based on the Template Method Pattern.

# Purpose of the Repository
Purpose of this Repository is to provide an educational starting point for design and implementation considerations as well as for test driven development. Therefore, there is a folder (UndoRedoCustomized) with a predefined custom implementation with empty methods and a test project (UndoRedoCustomizedTest) for that implementation. In our C++ Workshop, we will discus and implement the framework based on the tests as requirement specification in the folder Test.

