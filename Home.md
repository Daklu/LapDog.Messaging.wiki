# Welcome to LapDog.Messaging

LapDog Messaging is an object-based messaging library for Labview developers who prefer object-oriented programming.  It combines the familiarity of traditional string/variant messaging systems with the extensibility of object-oriented development.

## Overview

LapDog Messaging was designed to be flexible and easy to use, even for developers not familiar with OOP.  Message queues behave just like native queues (with minor exceptions described below), with all the same VIs, inputs, and outputs.  Messages follow the Name/Data paradigm, just like string/variant messages that have been common for years.

### Messages

All messages must be objects derived from the base Message class.  The base Message class provides functionality to give the message a name.  Child classes provide the data (payload) functionality.

The LapDog.Messaging.v3 package provides developers with libraries containing several pre-built message types:
* LapDog.Messaging:
  * Message
  * ErrorMsg
* LapDog.Messaging.NativeTypes:
  * BooleanMsg
  * DoubleMsg
  * I32Msg
  * LVObjectMsg
  * PathMsg
  * StringMsg
  * VariantMsg
* LapDog.Messaging.NativeArrays:
  * 2dStringArrayMsg
  * BooleanArrayMsg
  * DoubleArrayMsg
  * I32ArrayMsg
  * LVObjectArrayMsg
  * PathArrayMsg
  * StringArrayMsg

Creating messages to carry custom data is as simple as creating a new class, inheriting from LapDog's Message class, defining the data it carries, and giving it an accessor method.

##### Best Practices

* Naming matters.  Message classes should be named to describe the type of data in the payload rather than the specific purpose of the intended message.  For example, creating a message class named LoggerMsg (with string data) intending to be sent to a logging component limits its usefulness to send strings to non-logging components.  Naming the class StringMsg allows it to be used in far more situations without risking confusion.
* When the message is created, use the message's name property to describe the context of the data being carried.  (e.g. A StringMsg object named "Debug" carries debug information in string form.)
* By convention, end message class names with "Msg".  This helps developers understand code while navigating source trees.

### Message Queues

#### MessageQueue
LapDog Messaging's MessageQueue behaves very similarly to native queues, with a few important exceptions to the DequeueMessage and PreviewMessage methods:
* If the Dequeue/Preview times out, a Message object named "QueueTimeout" is returned.
* If the Dequeue/Preview has an error on the input terminal, an ErrorMsg object named "QueueErrorIn" is returned with the error cluster as payload.
* If the Dequeue/Preview generates an internal error, an ErrorMsg object named "QueueError" is returned with the error cluster as payload.
* The Dequeue/Preview methods **never** send an error on the error out terminal.  This in indicated on the methods' icons by the small red triangle near the error out terminal.

These changes allow developers to handle exceptional situations as normal messages rather than wrapping the message handling code in extra case structures, providing a cleaner block diagram.

#### PrefixQueue

The prefix queue inherits from the MessageQueue class and provides one additional piece of functionality--when a prefix is set using the Set MessagePrefix method, the names of all messages sent *on that branch of the queue* will be prepended with the prefix.  This is useful primarily in actor-oriented systems when an actor may receive identically named messages from multiple sources.  By calling Set MessagePrefix on the actor's message receiving queue prior giving it to the external component, and by using a different prefix for each external component, the actor can positively identify the source of the message.

### **Notes on Versioning**

LapDog follows semantic versioning, meaning a new major version number indicates an incompatible change in the API.  To help developers manage their projects LapDog libraries include the major version number in the fully qualified name.  (e.g.  LapDog.Messaging.v3.*)  This allows developers to have multiple versions of the same package installed on their development system simultaneously and gives developers more control over when they choose to update their projects.  

The unavoidable drawback to this flexibility is updating an existing project to a new LapDog major version requires searching for and replacing all the VIs from the previous LapDog library with VIs from the new LapDog library.  I acknowledge this is a hassle and for large projects can be time consuming.  However, I believe the alternative is worse.  

If LapDog Messaging v3 directly replaced LapDog Messaging v2 on the palette and in projects, the following situations could arise:

#### *Scenario 1*

*Long running project A has been developed using version 2.  A developer installs version 3 on their system to start new project B.  The developer then goes back to fix some bugs on project A without reverting to version 2. This is an inherently dangerous situation with a high risk of putting the project in an unstable state, with some code written for version 2 and some written for version 3.*

#### *Scenario 2*

*A large application depends on some components that use version 2 and some components that use version 3.  Since these two versions are mutually incompatible the developer is forced to choose one or the other, excluding those components that do not use the selected version.*

While I agree upgrading to a new major version is more difficult than we would like, my goal as an API developer is to make the common tasks easy and the uncommon tasks possible.  Without including the major version number in the fully qualified namespace, it is too easy for developers to get stuck in impossible situations.
