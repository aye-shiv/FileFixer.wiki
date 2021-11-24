# Design Pattern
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
# System Infrastructure
