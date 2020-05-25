# What is a DbContext

A DbContext in Entity Framework is the model of your database. Once you have a properly created DbContext, you can query the database, create objects, remove them, track changes, and even create the database if it doesn't already exist!

You always have to start with a DbContext, and EFPosh gives you three ways to create one:

1. [Generate a DbContext](DbContext/DbContext-Generate.md)
2. [Manually build a DbContext](DbContext/DbContext-Build.md)
3. [Bring a compiled C# DbContext](DbContext/DbContext-BringYourOwn.md)

Once you have a DbContext, you can 