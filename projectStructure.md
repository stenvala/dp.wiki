# Project structure

## `@dpMesh`

Class for mesh related BASIC functionalities.

## `@dpMeshManipulator`

Includes mesh manipulators: for example possibility to remove elements from the mesh etc. Not needed in the labs of the course, but they are useful in other projects.

## `@dpMeshPro`

Inherited from `dpMesh`. Students should add their mesh related methods here. For example, everything related to basis functions.

## `@dpPostProcess`

Class for post processing services.

## `@dpSolver`

Class for solvers.

## `common`

Common utilities. Not special to this project necessarily. For example, nice replacement for Matlab's `figure`.

## `examples`

Some example scripts for dealing with the mesh object. One can learn from these in initialization of the domain and how to use `dpMesh` when implementing the solvers.

## `fileExchange`

Utilities from Matlab FileExchange.

## `labs`

Definitions for the computer labs with example main scripts. 

## Other

* `dpInit` initializes Matlab path so that `labs` and `examples` can be used.
* There is README.md in every folder that describes why the folder is there.
* This is licensed under BSD license. Separate licenses may apply for `fileExchange`. See the folders therein for details.