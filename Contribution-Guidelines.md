In an attempt to keep the project readable for the majority of contributors, here are some guidelines to follow:

### Code
1. Avoid the use of __LINQ__ wherever possible excepting small things like:
 * public string Name => "KUP";
2. If you _must_ use __LINQ__, write it using method syntax only; Breaking it into multiple lines to improve readability.
3. Avoid the use of __var__ wherever possible excepting __LINQ__ queries that return anonymous types.
4. On that note, avoid the use of anonymous types wherever possible.
5. Avoid the use of __yield__, __as__, and __is__. T_T

### Style
* Visual Studio 2015 Settings
 * Text Editor > All Languages > Tabs is set to __Keep Tabs__ and display them as __3 or 4 Spaces__. 
 * Text Editor > C# > Advanced > __Place 'System' directives first when sorting usings__ is checked.

Likely more to come as contributions increase.