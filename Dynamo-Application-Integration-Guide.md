### Who Is This Document For?  
This document is for application engineers interested in building an integration with Dynamo.  It provides high level documentation of each of the pieces of the Dynamo architecture which deal with things like transaction management, element binding, etc. For in-depth documentation and examples of how each of these work, please refer to the source code in the [Dynamo for Revit repository](https://github.com/DynamoDS/DynamoRevit).

### Why Do a Dynamo Integration?  
Integrating Dynamo with your application allows your users to experiment with your API using a visual programming language. By using a visual programming environment, you invite even those users who have never written source code to experiment with your API. As those users gain proficiency, and want to further extend Dynamo, they might want to try scripting in python or compiling their own "zero touch" node libraries using any .net language. Because the Dynamo Workspace is compiled to Design Script, users can also experiment with turning their nodes into code, enhancing their understanding of how code is generated from the visual programming interface.

### Can My Application Integrate with Dynamo?
An application can integrate with Dynamo using the components described here-in if:
- It has a .net API. This is not a hard and fast rule as we also have a version of Dynamo that runs on the mono run-time as a service, and can therefore be called from any application on any platform. If you have a cross-platform application or web service that would like to use Dynamo as a Service, please contact @ikeough for more information.
- It exposes unique ids for elements. Unique ids are required to bind nodes in Dynamo to the elements which they create.
- It has persistent storage of elements. Dynamo handles element binding, but does not store elements for _your_ application.

### Core Components  

#### Dynamo Model
The `DynamoModel` is the core component of any Dynamo application integration. A `DynamoModel` contains a collection of `Workspaces` and has an `EngineController` for executing those Workspaces using the Design Script Virtual Machine. The first thing your application integration will do is construct an instance of `DynamoModel`.

For an example of constructing a `DynamoModel`, see [Dynamo for Revit's example](https://github.com/DynamoDS/DynamoRevit/blob/Revit2015/src/DynamoRevit/DynamoRevit.cs#L272).

#### Element Binder
Dynamo allows for two-way interaction between the visual programming environment and the application. For example, you can build functionality in your application integration which allows a user to select an element in the document, and have Dynamo "bind" that element to a node in the workspace. The element binder generates serializable Ids from your documents' elements, and manages the storage and retrieval of those ids during execution. 
- These bound element ids are used by `CallsiteData` objects. `CallsiteData` instances are serialized to the .dyn file allowing re-loading of `CallsiteData` objects at startup. This allows Dynamo to re-bind to elements in your document.
- The element binder is used during construction and disposal of instances of element wrapper types.
- Between executions, Dynamo disposes of all references to wrapper types. You must use the element binder to maintain an association between an element and a call site between executions.

For an example, see the [ElementBinder](https://github.com/DynamoDS/DynamoRevit/blob/Revit2015/src/Libraries/RevitServices/Persistence/ElementBinder.cs) class 

#### Element Id Lifecycle Manager  
The `ElementIdLifecycleManager` class is a singleton which keeps track of elements in the model that have been deleted.
- The manager uses reference counting to ensure that an Element is not deleted from the document if other references to the element still exist.

#### Transaction Manager
The `TransactionManager` class is a singleton which is responsible for opening and closing transactions in your application as necessary to support batch operations on the application’s API.
- Dynamo tries to minimize the number of transactions that are created during execution. To do this, the transaction manager opens a transaction at the start of execution and subsequent method calls during execution use that open transaction.
- Allows for the active transaction to be forced closed, and a new transaction started, if your API requires this.

#### Element Wrapper






