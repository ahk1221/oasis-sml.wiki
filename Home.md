# Oasis Mod Loader
Welcome to the Oasis Mod Loader wiki!

### General
To start using Oasis, you will first need to create a new Class Library project, and reference Assembly-CSharp.dll, OasisModLoader.dll, SMLHelper.dll, and UnityEngine.dll.

The class name **MUST** be EntryPoint! This is **VERY IMPORTANT!**
Add `using` tags at the top of the class. The most important ones are:
```
using OasisModLoader;
using SMLHelper;
using UnityEngine;
```