# Preparing Bullet Physics

* [Download the Source of Bullet](https://github.com/bulletphysics/bullet3/releases/tag/2.83.7) or clone it with git (`git clone https://github.com/bulletphysics/bullet3.git` and `git checkout tags/2.83.7`)
* Make sure the `bullet3` folder is inside `MAEngine\Libraries`
* Use [CMake](https://cmake.org/) to generate project files
* Configure the project (Generator should be set to `Visual Studio 14 2015`)
* Select `MAEngine\Libraries\bullet3` as source and set the output directory to `MAEngine\Libraries\bullet3\msvc\2015`
* Deselect `BUILD_BULLET2_DEMOS`, `BUILD_CPU_DEMOS` and `BUILD_OPENGL3_DEMOS`
* Generate the project
* Open the solution `MAEngine\Libraries\bullet3\msvc\2015\BULLET_PHYSICS.sln`
* Build `Debug` and `Release` configurations for all projects