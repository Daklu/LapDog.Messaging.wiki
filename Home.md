## **Notes on updating existing code**

LapDog follows semantic versioning, meaning a new major version number indicates an incompatible change in the API.  To help developers manage their projects LapDog libraries include the major version number in the fully qualified name.  (e.g.  LapDog.Messaging.v3.*)  This allows developers to have multiple versions of the same package installed on their development system simultaneously and gives developers more control over when they choose to update their projects.  

The unavoidable drawback to this flexibility is updating an existing project to a new LapDog major version requires searching for and replacing all the VIs from the previous LapDog library with VIs from the new LapDog library.  I acknowledge this is a hassle and for large projects can be time consuming.  However, I believe the alternative is worse.  

If LapDog Messaging v3 directly replaced LapDog Messaging v2 on the palette and in projects, the following situations could arise:

#### *Scenario 1*

*Long running project A has been developed using version 2.  A developer installs version 3 on their system to start new project B.  The developer then goes back to fix some bugs on project A without reverting to version 2. This is an inherently dangerous situation with a high risk of putting the project in an unstable state, with some code written for version 2 and some written for version 3.*

#### *Scenario 2*

*A large application depends on some components that use version 2 and some components that use version 3.  Since these two versions are mutually incompatible the developer is forced to choose one or the other, excluding those components that do not use the selected version.*

While I agree upgrading to a new major version is more difficult than we would like, my goal as an API developer is to make the common tasks easy and the uncommon tasks possible.  Without including the major version number in the fully qualified namespace, it is too easy for developers to get stuck in impossible situations.
