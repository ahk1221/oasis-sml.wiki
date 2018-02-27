# Oasis Mod Loader
Welcome to the Oasis Mod Loader wiki!

### General
To start using Oasis, you will first need to create a new Class Library project, and reference Assembly-CSharp.dll, OasisModLoader.dll, SMLHelper.dll, and UnityEngine.dll. All of these DLLs are available in Subnautica/Subnautica_Data/Managed folder.

Add `using` tags at the top of the class. The most important ones are:
```csharp
using OasisModLoader;
using SMLHelper;
using UnityEngine;
```
The class name **MUST** be EntryPoint! This is **VERY IMPORTANT!** Also, it should inherit from `Mod`.
At the end, your class file should look like this:
```csharp
using System;
using OasisModLoader;
using SMLHelper;
using UnityEngine;

namespace YourModName 
{
    public class EntryPoint : Mod
    {
        public override void OnGameStart()
        {
        }
       
        public override void OnGameFinishLoad()
        {
        }
    }
}
```
To make sure your mod works, lets just add a simple log entry:
```csharp
public override void OnGameStart()
{
    OasisModLoader.Logging.Logger.Log("Hello World!");
}
```
This will add a Log Entry "Hello World!" in your SMLLog.log file (located in your Subnautica root folder).
If you want to simplify the logging feature, all you have to do is add another `using` tag:
```csharp
using Logger = OasisModLoader.Logging.Logger;
```
And then, you can easily just call `Logger.Log()`:
```csharp
public override void OnGameStart()
{
    Logger.Log("Hello World!");
}
```
Happy modding!