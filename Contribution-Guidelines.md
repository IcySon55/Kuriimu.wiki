In an attempt to keep the project readable for the majority of contributors, here are some guidelines to follow:

### Code
1. Avoid the use of __LINQ__ wherever possible excepting small things like:
 * public string Name => "KUP";
2. If you _must_ use __LINQ__, write it using method syntax only; Breaking it into multiple lines to improve readability.
3. Avoid the use of anonymous types wherever possible.
5. Avoid the use of __yield__. T_T

### Style
* Visual Studio 2015 Settings
 * Tools > Options > Text Editor > All Languages > Tabs is set to __Keep Tabs__ and display them as __3 or 4 Spaces__. 
 * Tools > Options > Text Editor > C# > Advanced > __Place 'System' directives first when sorting usings__ is checked.
* To avoid mixing tabs and spaces I also have the following extension installed: [Productivity Power Tools](https://marketplace.visualstudio.com/items?itemName=VisualStudioProductTeam.ProductivityPowerTools2015)

Likely more to come as contributions increase.