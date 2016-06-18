# Preparing Recast & Detour

* [Download the Source of Recast & Detour](https://github.com/recastnavigation/recastnavigation/releases/tag/1.5.1) or clone it with git (`git clone https://github.com/recastnavigation/recastnavigation.git` and `git checkout tags/1.5.1`)
* Make sure the `recastnavigation` folder is inside `MAEngine\Libraries`
* Use [Premake](https://premake.github.io/) to generate project files
* Execute `premake5 vs2015` in `MAEngine\Libraries\recastnavigation\RecastDemo`
* Open the solution `MAEngine\Libraries\recastnavigation\RecastDemo\Build\vs2015\recastnavigation.sln`
* Change the run-time library from `<name>-DLL` to `<name>` for the projects `DebugUtils`, `Detour` and `Recast` for configurations `Debug` and `Release` ([See MSDN](https://msdn.microsoft.com/en-us/library/2kzt1wy3.aspx))
* Build `Debug` and `Release` configurations for the projects `DebugUtils`, `Detour` and `Recast`