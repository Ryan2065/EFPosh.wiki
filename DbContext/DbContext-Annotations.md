# Advanced DbContext Concepts - Annotations

If you're familiar with Entity Framework, you know when building out the DbContext, there's many more options for Entities than just PrimaryKey and Keyless. There's two ways to support these properties, Data Annotation Attributes and the Fluent API. I know of no way to support the Fluent API in PowerShell, so the only support EFPosh has for these advanced scenarios are [Data Annotation Attributes](https://www.learnentityframeworkcore.com/configuration/data-annotation-attributes).

Here are examples of how to incorporate them in PowerShell classes. 

## Key

``` PowerShell
using namespace System.ComponentModel.DataAnnotations;

Class MyTable{
    [Key()]
    [int]$Id

    [string]$OtherColumn
}
```

If you want to specify the Primary Key of a table in code (and not in the function ```New-EFPoshEntityDefintion```) you can use the Key attribute! Entity Framework Core only allows one column to be used as a key this way. If your table needs a composite key (means key is two or more columns) then you need to use the function to specify the columns.

## Timestamp and ConcurrencyCheck

I've grouped TimeStamp and ConcurrencyCheck together because they do similar things, because TimeStamp columns are by default ConcurrencyCheck columns. What is a concurrency check? This will make EFCore verify the data before modifying to ensure no one else modified it.  So instead of updating data like this:

``` SQL
UPDATE TableOne
SET ColumnOne = @p1 WHERE KeyColumn = @p2
```

It will update data like this:

``` SQL
UPDATE TableOne
SET ColumnOne = @p1 WHERE KeyColumn = @p2 AND TimeStampColumn = @p3
```

If TimeStamp is different, EFCore will throw a specific error type you can trap. [More reading here](https://www.learnentityframeworkcore.com/concurrency#:~:text=Concurrency%20conflicts%20occur%20when%20one,are%20written%20to%20the%20database).

A great use case for this is a queue. If you have multiple processes all pulling jobs from the same DB, how do you ensure only one starts working on a job? Well, mark a column (like DateModified) as a ConcurrencyCheck:

``` PowerShell
using namespace System.ComponentModel.DataAnnotations;

Class MyTable{
    [Key()]
    [int]$Id

    [string]$OtherColumn

    [TimeStamp()]
    [byte[]]$TimeStampColumn

    [ConcurrencyCheck()]
    [DateTime]$DateModified
}
```

Now, if process 1 grabs the job, have it update DateModified before starting. Then, when process 2 tries to update DateModified, EFCore will throw an error and not update the data. This allows you to skip the job in Process 2 and move on to some other job so only one thread works on the job at a time.

## Required

In Entity Framework, by default most types are considered required if they are not nullable. ```[int]``` is required, but ```[Nullable[int]]``` is not. What about ```[string]```? This is where the Required Attribute comes in!


``` PowerShell
using namespace System.ComponentModel.DataAnnotations;

Class MyTable{
    [Key()]
    [int]$Id

    [Required()]
    [string]$OtherColumn
}
```

Now ```OtherColumn``` is required!

## MaxLength and StringLength

MaxLength and StringLength are so close they are almost the same thing! I'll build a class showing how they are the same, and how they are different.

```PowerShell
using namespace System.ComponentModel.DataAnnotations;

Class MyTable{
    [Key()]
    [int]$Id

#Example 1
    [MaxLength(100)]
    [string]$MaxLengthColumn

    [StringLength(100)]
    [string]$StringLengthColumn

#Example 2
    [MaxLength(100)]
    [byte[]]$MaxLengthByteArray

#Example 3
    [StringLength(50, MinimumLength = 3)]
    [string]$StringLengthColumnWithMin
}
```

The first example of MaxLength and StringLength shows the most common use case for both - and they do the same exact thing. This will create a DB column with a ```nvarchar(<length>)``` column. 

The second example shows that MaxLength can be put on arrays in SQL also. So if you have a column data type that's an array (like byte array), you can restrict the length.

The third example shows that StringLength has another property MinimumLength. This is not enforced at the DB level, or the Entity Framework Core level, but there are many UI frameworks that will do nice validation automagically for you if it's set. I don't see many people using this in a PowerShell class.
