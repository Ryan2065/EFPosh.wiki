# Advanced DbContext Concepts - Additional Annotations

If you don't know what Data Annotations are in regards to Entity Framework, take a look at the previous wiki on this topic.

There are two types of data annotations. The annotations in System.ComponentModel.Annotations namespace, and the ones in System.ComponentModel.DataAnnotations.Schema namespace. 

This article goes over the second group!

## Table and Column

By default, Entity Framework looks for a table / view / Column with the same name as the class name. If you want the names to be different, you need to specify that somehow! So there's attributes for that!

``` PowerShell
using namespace System.ComponentModel.DataAnnotations;
using namespace System.ComponentModel.DataAnnotations.Schema;

[Table("MyRealTableName")]
Class MyTable{
    [Key()]
    [int]$Id

    [Column("RealColumnName")]
    [string]$OtherColumn
}
```

## NotMapped

If you want to include a property on a class that is not in the Database, use the NotMapped property!


``` PowerShell
using namespace System.ComponentModel.DataAnnotations;
using namespace System.ComponentModel.DataAnnotations.Schema;

Class MyTable{
    [Key()]
    [int]$Id

    [string]$OtherColumn

    [NotMapped()]
    [string]$ThisIsNotMapped
}
```

## DatabaseGenerated

Many times, databases will generate their own values for columns. This happens mostly in the case of an Identity column, where the value is a number that increases by one each time, but it happens with other things also!  Set the DatabaseGenerated attribute so EntityFramework knows to not specify a value.

``` PowerShell
using namespace System.ComponentModel.DataAnnotations;
using namespace System.ComponentModel.DataAnnotations.Schema;

Class MyTable{
    [Key()]
    [DatabaseGenerated([DatabaseGeneratedOption]::Identity)]
    [int]$Id

    [string]$OtherColumn
}
```

Now, how does one make use of this? Well the simple answer is you don't! Let me show a code example of creating a new ```MyTable``` item and adding it to the database:

```PowerShell

#Create the object
$NewObject = New-EFPoshEntity -Entity MyTable
$NewObject.OtherColumn = "My Value"
# NewObject.Id will be 0 right now (the default)
$NewObject.Id

#Add to the database:
Add-EFPoshEntity -Entity $NewObject -SaveChanges

#NewObject.Id will now be the value in the database
$NewObject.Id

```
