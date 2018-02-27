# Oasis Mod Loader
Welcome to the Oasis Mod Loader wiki!

### General
To start using Oasis, you will first need to create a new Class Library project, and reference Assembly-CSharp.dll, OasisModLoader.dll, SMLHelper.dll, and UnityEngine.dll.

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
