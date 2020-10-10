# Interfaces

Interfaces are defined by the product as ways to customize it. An interface definition will list the parameters and expected output of an action.

For instance, one interface for SendEmail exists with the parameters defined as To, CC, Subject, Message, and IsHtml. 

You can write this Script:

``` PowerShell
Param(
    $To, $Cc, $Subject, $Message, $IsHtml
)

# Custom implementation
```

and register it as an Interface Implementation for the automation or globally.

This allows you to fully customize internal tasks for your environment.

An interface can be global (meaning it will be the default) or on an Automation by Automation basis. 

Note, every interface should have a default implementation that works in *most* cases. These will exist only for the corner cases.