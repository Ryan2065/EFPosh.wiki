# Generating a DbContext from an Existing MSSql Database

If you already have an existing Microsoft SQL database and want EFPosh to do the hard work for you, you can have EFPosh generate the Context!

``` PowerShell
Start-EFPoshModel -MSSQLServer 'Lab-CM.Home.Lab' -MSSQLDatabase 'CM_PS1' -FilePath '.\ModelDB.ps1'
```

First you just need to run ```Start-EFPoshModel``` which puts the Module in build mode to generate a context.

Next, you just add the tables / views you wish to model:

``` PowerShell
Add-EFPoshModelEntity -Name v_Collection
Add-EFPoshModelEntity -EntityType Table -Name Collections_L
```

Each Add command will look at the database and model the Table/View into a PowerShell class in the file provided by Start-EFPoshModel.

Once you're done adding all your Tables/Views, you're left with a working context! You can access it with this command:

``` PowerShell
$Context = & '.\ModelDB.ps1'
```

The file automatically has three parameters Server, Database, and Integrated Security, which default to the values provided when you ran Start-EFPoshModel. You can easily change them at run time:

``` PowerShell
$Context = & '.\ModelDB.ps1' -Server 'NewServerName' -Database 'NewDB' -IntegratedSecurity $false
```
