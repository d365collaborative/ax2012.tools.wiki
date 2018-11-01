You ran into an issue with the module and want to try and fix it, while testing things?

```
Set-PSFConfig ax2012.tools.Import.IndividualFiles -Value $true
Import-Module ax2012.tools -Force -Passthru
```

You need better file names and line numbers while playing around?

```
Set-PSFConfig ax2012.tools.import.dodotsource -Value $true 
Import-Module ax2012.tools -Force -Passthru
```