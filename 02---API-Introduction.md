# API Introduction

To use the REST API you need a user account.

You can obtain a user account on [QuantForce portal](https://portal.quantforce.net)

Register and the set your password.

API coverage as of May 26, 2021 is QuantDisqovery. 
You can mix API usage or interactive usage in the portal.

For example you can use the portal create a project and use the deployement from the API. You can mix beetween API and interactive action at will.

Have a look at the C# example, it's quite simple with a lot of comments. Reading should be easy for everyone.

[C# Example](../../QFAPI/blob/master/CSharp/Example1/Program.cs)

Also available the Open API Swagger

http://portal.quantforce.net/swagger/index.html


##  Dependency of your projects with APIs

QuantDisqovery and QuantModeling are tools for data scientist. They produce binning and score cards (in json). This mean once you get the results there is no longer any dependency with QuantDisqovery and QuantModeling.

There is only a dependency if you choose to use deployment API to avoid to write deployment it yourself.
