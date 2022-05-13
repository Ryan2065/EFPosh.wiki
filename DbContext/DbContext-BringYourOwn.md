# Bring Your Own DbContext (BYOD)

If you work with Entity Framework and want to access your database in PowerShell, that's possible with the EFPosh module!

> EFPosh on PowerShell 5.1 uses Entity Framework Core 2.2 while EFPosh on PowerShell 7 uses Entity Framework Core 6.0. So if you build a C# DbContext, use EF Core 2.2 or EFCore 6 based on where you want it to run.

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
