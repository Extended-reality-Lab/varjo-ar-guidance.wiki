**src**: https://craftedcart.gitlab.io/blog/ttb1/
-------------------------------------------------------------------------------------
**1**. use unreal engine to generate a blank plugin\
\
**2**. add all necessary files to the public folder inside of your plugin (bin, lib, include, common, etc.)\
\
**3**. modify the _[plugin name].build.cs_ to contain paths\
\
	add "using System" to the includes to use file paths

	add headers like so:

		PublicIncludePaths.AddRange(
			new string[] {
				(ModuleDirectory + "\\Public\\include")
			}

	add libs outside of any prebuild functions like so:
		PublicAdditionalLibraries.Add(ModuleDirectory + "\\Public\\lib\\VarjoLib.lib");
		PublicDelayLoadDLLs.Add(ModuleDirectory + "\\Public\\bin\\opencv_world4100.dll");	// note the different command for dll's

Making a default plugin should have implemented game module automatically under the private folder

**4**. Make the functions callable outside of plugins, you should find the source folder (projectroot\source) open _[projectname].target.cs_ and add your new module inside of "ExtraModuleNames.AddRange" Same for _[projectname]editor.target.cs]_. Should be in the same folder\

**5**. Link the library in your project. _root\source\[project name]\[project name]Game.Build.cs_ as a PubllicDependencyModuleName. Under ExternalPlugins