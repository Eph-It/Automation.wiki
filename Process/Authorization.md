# Authorization

## Default User

Whatever user account is running the web service is automatically granted the full administrator role. This happens in startup.cs on the web service. This works for debug to ensure the current windows user has full admin and can do anything.

## Available Policies

Policy names are generated based on the enums ```RBACObjectEnum``` and ```RBACActionEnum```. So for the object name ```Scripts``` there's a policy to match the action ```Read``` called ```ScriptsRead```. These policies can be used in the controllers to set up authorization:

``` c#
        [HttpPut]
        [Route("[controller]/{scriptId}")]
        [Authorize("ScriptsModify")]
        public async Task Update(int scriptId, [FromBody] ScriptPostParameters postParams)
        {
            await _scriptManager.Update(scriptId, postParams.Name, postParams.Description, postParams.Published_Version);
        }
```

If you wanted to add a new object type (let's say Certificates), you just need to add it to ```RBACObjectEnum``` and it will automatically be added to the policies and all actions will be available. 

These policy names are set in ```Startup.cs``` in the Service project in this code snippet:

```c#
services.AddAuthorization(options => 
{
    RBACObjectEnum[] objEnums = (RBACObjectEnum[]) Enum.GetValues(typeof(RBACObjectEnum));
    foreach (RBACActionEnum actionEnum in (RBACActionEnum[])Enum.GetValues(typeof(RBACActionEnum)))
    {
        foreach(var objEnum in objEnums)
        {
            string name = $"{objEnum}{actionEnum}";
            options.AddPolicy(name, policy => policy.Requirements.Add(new EphItAuthRequirement(actionEnum, objEnum)));
        }
    }
});
```

## Authorization Filter

There's an authorization filter in the class library ```EphIt.Bl\Authorization\EphItAuthRequirement.cs```. This gets called whenever a user tries to go to a controller protected with policy names used above. It will check in the database to ensure the user is in a role that has access to that specific Object and Action combination.

You can restrict down to the ObjectId as well in this method. Here's the implementation for how Script is set:

```c#
AuthorizedObjects authObjects = new AuthorizedObjects();
object objectId = null;
switch (requirement.RBACObject)
{
    case RBACObjectEnum.Scripts:
        objectId = GetObjectId("ScriptId");
        if (objectId != null)
        {
            authObjects = await _userAuth.GetAuthorizedScripts((int)objectId, requirement.RBACAction);
        }
        else
        {
            authObjects = await _userAuth.GetAuthorizedScripts(null, requirement.RBACAction);
        }
        break;
}
```

Add a new case for the specific object to add more objects.

I don't know if this specific implementation is going to scale well. The way we authorize if someone has the ability to create a new object is it checks if the user has create permissions to any existing objects - if they do, they have permissions to create something. It's an odd implementation that I want to re-visit but for now it works.

Also if the user is "globally authorized" meaning they aren't scoped to any subset of objects, we still hit the DB to see what objects they have access to. That should not happen in a future implementation.