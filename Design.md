# Design Pattern
For the making of this application the development team had to conform to 2 design patterns, namely Command & Strategy. Both design patterns complement each other very well in that Command requires a class which invokes a command and Strategy makes classes flexible to deal with each and any command. The benefits are more than just that however, we were also able to leave room for scalability as command extensions can be added without altering code and due to the polymorphism in interfaces our strategies are easily switchable making our code clean and not complex.
### Command Design Pattern:  
The command design pattern is an object behavioral pattern that allows the requester of a particular action to be decoupled from the object that performs the action. 
![](https://i.imgur.com/BPa6xNw.png)  
The sequence diagram above describes the sequence of events amount classes and its function. The client (FileFixer) asks the receiver (FileManager) to renameFiles(). In response the receiver gives the Invoker (EntryHandler: Interface) a command: isEntry() that checks if the file is an 
entry. If the response is true, the receiver renames the file and sends an acknowledgement to the client. 
### Strategy Design Pattern: 
The sequence diagram above describes the sequence of events amount classes and its function. The client (FileFixer) asks the receiver (FileManager) to renameFiles(). In response the receiver gives the Invoker (EntryHandler: Interface) a command: isEntry() that checks if the file is an entry. If the response is true, the receiver renames the file and sends an acknowledgement to the client.     
![](https://i.imgur.com/HdzNteC.png)
The class diagram above describes how to FileFixer application follows the Strategy Design pattern. There is an interface (EntryHandler) which holds a function isEntry(). Every class that implements EntryHandler overrides the isEntry() function with their own implementation.
# SOLID Design Principles
* **Single Responsibility Principle**: 
The Single Responsibility Principle states that your class isn’t allowed to have more than one responsibility. This is the case with our “Entry” class, in which the only responsibility that it has is to create new entries for students. This is done by capturing students’unique identifiers, along with their full names and IDs’.
* **Open/Closed Principle**:
The Open/Closed Principle follows one terminology “Software entities (classes, modules, functions, etc.) should be open for extension, but closed for 
modification.” – Robert C. Martin As mentioned above our system follows the Strategy Design pattern which naturally conformances to this principle where the interface is closed for modification while allowing for new implementation to extend the functionality. 
* **Liskov Substitution Principle**:
The Liskov Substitution Principle states that an overridden method of a subclass/interface needs to accept the same input parameter values as the method of the superclass. This is the case with our “EntryHandler” interface as both the “EntryID”and “EntryFullName” classes implement this interface. Since classes that implement an interface must provide its own implementation for each methods within that interface, the both concrete classes would have to use the exact methods, and input parameters of those methods
# System Infrastructure
### UML Class Diagram
![](https://i.imgur.com/tCt0D8y.png)