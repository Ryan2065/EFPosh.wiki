# EFPosh - Querying Data

## Querying 
Querying a database with EFPosh is simple once you have a DbContext!

All querying happens through the function ```Search-EFPosh``` and this accepts PowerShell expressions:

```PowerShell
Search-EFPosh -Entity 'MyTable' -Expression { $_.Name -eq 'Test1' }
```
The above Search-EFPosh statement will convert to this SQL query:

```SQL
Select * FROM MyTable where Name = 'Test1'
```

If you want to see what the SQL query is, simply turn on debugging with ```$Global:DebugPreference = 'Continue'``` and it will write the SQL statement to the console window. This gives you a way to check and make sure nothing weird is happening.

## Selecting specific properties

If you don't want to bring back all properties, and just bring back a few, use the Select parameter on Search-EFPosh:

```PowerShell
Search-EFPosh -Entity 'MyTable' -Expression { $_.Name -eq 'Test1' } -Select @('Property1','Property2')
```

The above query will only hit SQL for Property1 and Property2. If you know the properties you want back, this is much nicer on SQL.

Note: The object you get back will still be of type MyTable. If there are non-nullable properties (like ```int```) these values will be the default. So if, in the above example, there's an int ID property, the value will be 0, as 0 is the default int value.


