# Querying with the DbContext

In Entity Framework querying is done using Linq, but PowerShell doesn't have any good ways to do Linq queries. In order to provide a nice query experience in PowerShell, EFPosh uses Dynamic Linq expressions that you can provide yourself or build within the module.

## Building the query

You can build the query directly on your DbContext using this syntax:

``` PowerShell
$Context.<EntityName>.<PropertyName>.Equals("Value").ToList()
```

If you are used to Entity Framework in C#, this should look very familiar. This query will build a SQL query that looks like this:

``` SQL
Select * From EntityName where PropertyName = 'Value'
```

And return all the results in a System.Collections.Generic.List object.

The downside to this method is tab completion - it doesn't exit! This could make it hard to do as you need to remember the EntityName, the PropertyName, and which operators are allowed.

A more PowerShell way to write the above query can be done also!

``` PowerShell
New-EFPoshQuery -DBContext $Context -Entity EntityName
Add-EFPoshQuery -Property PropertyName -Equals "Value"
Start-EFPoshQuery -ToList
```

While it's 3 lines of code, tab completion works between the lines so in line one, Entity will allow tab completion, and PropertyName will also allow tab completion. Using this method, you can also build more complex queries:

``` PowerShell
New-EFPoshQuery -DBContext $Context -Entity EntityName
Add-EFPoshQuery -Property PropertyName -Equals "Value" -And
Add-EFPoshQuery -Property SecondProperty -Equals "Value2"
Start-EFPoshQuery -ToList
```

Using the switch -And or -Or you can build as many conditions as you want into your query! For completion sake, you can write the above query using the $Context object directly like this:

``` PowerShell
$Context.<EntityName>.<PropertyName>.Equals("Value").And.SecondProperty.Equals('Value2').ToList()
```

When writing queries, you can use these operators to filter results:

1. Equals
2. NotEquals
3. Contains
   1. Note - If Contains is passed an array, it'll create a SQL query in the form of ```Property is in ('','')``` however if it's passed an object that isn't an array the resulting query will be in the form of ```Property like '%Value%'```
4. NotContains
5. StartsWith
6. EndsWith
7. GreaterThan
8. LessThan
9. GreaterThanOrEqualTo
10. LessThanOrEqualTo

After filtering results, you can process the query using these methods:

1. Any
   1. Will return true / false depending if there are results.
2. FirstOrDefault
   1. Returns the first result or $null if there are no results
3. ToList
   1. Returns a list of results

## FromSql

One notable advanced property is "FromSql". This is only available for MSSql DbContexts (the property is available for Sqlite contexts, but will error out) and allows you to run a manually written SQL query.

You can use this to create "Virtual" Entities that do not really map to a View or Table in SQL. To explain what I mean, I'll show how this was used inside the EFPosh module.

If you look at the [MSSqlInformationSchemasDbContext.ps1](https://github.com/Ryan2065/EFPosh/blob/master/src/Module/EFPosh/DBContexts/MSSqlInformationSchemasDbContext.ps1) file, you'll see 3 PowerShell classes being created.

1. MSSQLInformationSchemaTables
2. MSSQLInformationSchemaColumns
3. MSSQLInformationSchemaPrimaryKeys

1 and 2 map to real Views inside of MSSql, but MSSQLInformationSchemaPrimaryKeys is not a real table or view. You cannot do ```Select * from MSSQLInformationSchemaPrimaryKeys``` in SQL, and the code used to create the Entity doesn't help us to see what it is:

```
New-EFPoshEntityDefinition -Type 'MSSQLInformationSchemaPrimaryKeys' -Keyless
```

In reality, this is a virtual entity that doesn't exist in the database. It's accessed in [Add-EFPoshModelEntity.ps1](https://github.com/Ryan2065/EFPosh/blob/master/src/Module/EFPosh/Commands/Add-EFPoshModelEntity.ps1) with this code:

``` PowerShell
$foundPrimaryKeys = $Context.MSSQLInformationSchemaPrimaryKeys.FromSql("
    SELECT
        KU.table_name as TABLENAME
        ,column_name as PRIMARYKEYCOLUMN
        ,KU.TABLE_SCHEMA as TABLESCHEMA
        ,KU.ORDINAL_POSITION as POSITION
    FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS AS TC
    INNER JOIN
        INFORMATION_SCHEMA.KEY_COLUMN_USAGE AS KU
            ON TC.CONSTRAINT_TYPE = 'PRIMARY KEY' AND
                TC.CONSTRAINT_NAME = KU.CONSTRAINT_NAME
").TABLENAME.Equals($Name).And.TABLESCHEMA.Equals($DBSchema).ToList()
```

The power in FromSql is that you can still build your filter queries in Entity Framework, and they are added to your SQL query and then processed on the SQL server! The above will only return the Primary Key information when TableName = $Name and TableSchema = $DbSchema!
