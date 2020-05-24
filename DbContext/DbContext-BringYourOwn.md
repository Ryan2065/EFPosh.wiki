# Bring Your Own DbContext (BYOD)

If you work with Entity Framework and want to access your database in PowerShell, that's possible with the EFPosh module!

>At the time of this writing (May 24th, 2020), we use Entity Framework Core 2.2.6 because Windows PowerShell Editor Services for PS 5.1 has a reliance on .netstandard 2.0. Entity Framework 3.0+ requires .netstandard 2.1 and the two dlls cannot live side by side. So if your Entity Framework class library was built using EF Core 3.0+ it might not run correctly at this time.

To load an existing library, you simply need to point ```New-EFPoshContext``` to the dll:

``` PowerShell
$ContextParams = @{
    'MSSQLServer' = 'Server/InstanceName'
    'MSSQLDatabase' = 'SqlDB'
    'MSSQLIntegratedSecurity' = $true
    'AssemblyFile' = 'c:\mydll.dll'
    'ClassName' = 'MyDbContext'
}
$Context = New-EFPoshContext @ContextParams
```

This will work for MSSql Contexts or Sqlite contexts.

Please note, your context will require a constructor with DbOptions like this:

``` C#
namespace EFPosh.InformationSchemaDB
{
    public class InformationSchemaDBContext : DbContext
    {

        public InformationSchemaDBContext(DbContextOptions options) : base(options)
        {

        }
    }
}
```

When the context is created, DbContextOptions is passed in with the connection string specified.
