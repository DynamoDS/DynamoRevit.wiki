DynamoRevit project can be built by building [DynamoRevit.2012.sln](https://github.com/DynamoDS/DynamoRevit/blob/Revit2015/src/DynamoRevit.2012.sln). This project will build Dynamo libraries and plug-in for Revit.
This project depends on Dynamo core libraries and Revit API libraries. 
- You can get Dynamo binaries by making a build from https://github.com/DynamoDS/Dynamo or by installing latest Dynamo from http://dynamobim.com/download/. 

- Revit API libraries can be referenced from Revit install location.

- [CS.props](https://github.com/DynamoDS/DynamoRevit/blob/Revit2015/src/Config/CS.props) contains environment variable **_DYNAMOAPI_** and **_REVITAPI_** to define path for Dynamo and Revit libraries respectively.

- These environment variables can be overwritten by providing correct path for Dynamo and Revit libraries in [user_locals.props](https://github.com/DynamoDS/DynamoRevit/blob/Revit2015/src/Config/user_local.props)

- If you have checked out [Dynamo](https://github.com/DynamoDS/Dynamo) source code in GitHub\Dynamo folder and [DynamoRevit](https://github.com/DynamoDS/DynamoRevit) source code in GitHub\DynamoRevit folder and Revit is installed in default location. Then you don't need to update any configuration. Output binaries will be built at GitHub\Dynamo\bin\[Revit_201X]