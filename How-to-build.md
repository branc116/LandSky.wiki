# How to build

* Windows
 * `>git clone https://github.com/branc116/LandSky`
 * Install [MS Build Tools](https://www.microsoft.com/en-us/download/details.aspx?id=48159)
 * `>msbuild \src\LandSky.sln` if you want to build it with .NET
 * Install [Mono](http://www.mono-project.com/docs/getting-started/install/windows/)
 * `>xbuild \src\LandSky.sln` if you want to build it with Mono
 * Binary is in any case located in `\src\core\bin\Debug\LandSky.exe`

* Linux
 * `>git clone https://github.com/branc116/LandSky`
 * Install [Mono](http://www.mono-project.com/docs/getting-started/install/linux/)
 * `>xbuild /src/LandSky.sln` You are forced to build with Mono... I think
 * Binary is located in `/src/core/bin/Debug/LandSky.exe`

* OSX
 * Don't know, maybe same as Linux, I don't have Mac so I can't test it :(