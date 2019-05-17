# Target just one Revit version (e.g. while debugging)

Sometimes you don't need / want to build multiple Revit versions.
Currently addin template supports 3 different configurations:
* Release - builds all Revit versions in Release mode (code is optimized, no PDBs)
* Debug - builds addin for all Revit versions in Debug mode (code is unoptimized and you can debug it)
* Debug One - this special config targets only one specific Revit version, it's useful when you are actively debugging your addin and you don't need to target a wide range of Revit versions. You can change the target version by editing .csproj file:

![Just one target](https://github.com/Equipple/vs-templates-revit-addin/raw/master/.github/assets/one_target.png)

so by replacing `net47` with `net451` you will target Revit 2016 instead of 2019.


# Support only few Revit versions (instead of 2014-2020)

You can restrict the range of Revit version your addin targets by modifying .csproj file:

![Many targets](https://github.com/Equipple/vs-templates-revit-addin/raw/master/.github/assets/targets.png)

So by removing `net40` from the list you will exclude Revit 2014 from supported Revit versions.


# Taming the Ribbon (tabs, panels, buttons)

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

