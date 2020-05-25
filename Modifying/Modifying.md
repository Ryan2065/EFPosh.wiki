# Using EFPosh to Modify Database Information

Entity Framework makes managing data in a database really easy in C#, and EFPosh brings that ease of use to PowerShell!

## Creating A New Row

Adding a row to a database couldn't be easier! Simply create the object with the class you want to insert, and add it!

``` PowerShell
$NewObject = [TableClass]::new()
$NewObject.ColumnOne = 'test'
$Context.Add($NewObject)
```

The above code will add your new object to the change tracker. To make your code actually execute against the database, you will need to run:

``` PowerShell
$Context.SaveChanges()
```

SaveChanges will take all changes it is tracking and make them against the SQL server. Entity Framework allows you to store up a bunch of changes so you don't kill the SQL server. If I had a loop to add a bunch of new objects, I could call SaveChanges at the end of the loop to make the entire thing run quickly:

``` PowerShell
0..10 | foreach-object {
    $NewObject = [TableClass]::new()
    $NewObject.ColumnOne = 'test'
    $Context.Add($NewObject)
}
$Context.SaveChanges()
```

The above will add 10 new rows to the database, but only run one SQL query against the SQL server with 10 insert statements.

## Editing a Row

Entity Framework's built in change tracker makes it easy to edit rows in SQL! Simply grab an object from the database, make your edit, then call SaveChanges:

``` PowerShell
$Entity = $Context.Table.FirstOrDefault() #Grabs the first row in the table
$Entity.Property = 'NewValue'
$Context.SaveChanges()
```

Entity Framework sets up a change tracker on any entity returned from the Database and if it's modified the change is queued up to be written once SaveChanges is called. 

>The change tracker can be expensive, so if you are performing a query that will return a lot of results and you don't want to edit any of them, use the -AsNoTracking switch on Start-EFPoshQuery or the .AsNoTrackingMethod() on the context. If you only want to query with your database context, you can set it as ReadOnly to speed up your queries also so you don't have to do this!

## Deleting a Row

Removing an object in Entity Framework is really easy. Simply run the Remove method:

``` PowerShell
$Entity = $Context.Table.FirstOrDefault()
$Context.Remove($Entity)
$Context.SaveChanges()
```

One potential downfall of Entity Framework is you have to first find the object before you can delete it. So if you want to remove all objects that match a query, you first have to query for all those objects, then run .Remove() or .RemoveRange() on the results.
