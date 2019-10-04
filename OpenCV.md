# OpenCV

[OpenCV](https://opencv.org/)

## NuGet

* [opencv3.1](https://www.nuget.org/packages/opencv3.1/) [opencv3.1.redist](https://www.nuget.org/packages/opencv3.1.redist/)
* [opencv3](https://www.nuget.org/packages/opencv3/) [opencv3.redist](https://www.nuget.org/packages/opencv3.redist/)

### Setup

use **Release**.

* Configuration Properties
	* Debugging
		* Environment
			* `PATH=$(SolutionDir)packages\opencv3.redist.3.0.0.1\build\native\bin\Win32\v120\Release;%PATH%;`
	* Linker
		* General
			* Additional Library Directories
				* `$(SolutionDir)packages\opencv3.3.0.0.1\build\native\lib\$(Platform)\v120\Release`
		* Input
			* Additional Dependencies
				* Add `*.lib` filenames.(ippicvmt.lib, opencv_bgsegm300d.lib, etc.)
