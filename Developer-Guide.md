You can build Vipr either via the command line or by using Visual Studio.
We currently only support building and running on Windows. Support for other platforms will
come later.

## Required Software

Visual Studio 2013 (Update 3 or later) or Visual Studio 2015 (Preview or later) is required.

The following free downloads are compatible:
* [Visual Studio Community 2013](http://www.visualstudio.com/en-us/visual-studio-community-vs.aspx)
* [Visual Studio Ultimate 2015 Preview](http://www.visualstudio.com/en-us/downloads/visual-studio-2015-downloads-vs) + [Microsoft Build Tools 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40760)

## Building the Vipr Project

Open a [Visual Studio Command Prompt](http://msdn.microsoft.com/en-us/library/ms229859(v=vs.110).aspx). 
From the root of the repository, type `build`. This will build the Vipr.sln which contains all the necessary projects.

For cleaning the solution run `build /t:clean`.

For rebuilding the solution run `build /t:rebuild`

The default configuration to build is `Debug`. To build for `Release` configuration run `build /p:Configuration=Release`.

Vipr.sln can also be opened with Visual Studio to build, debug and test inside the Visual Studio IDE.

## Running Tests

We use the OSS testing framework [xUnit.net][xunit].

Open a [Visual Studio Command Prompt](http://msdn.microsoft.com/en-us/library/ms229859(v=vs.110).aspx). 
From the root of the repository, type `test`. This will run all the xunit tests under the 'test' folder.
A test report will be output on the console at the end of a run.
Vipr.sln can be opened with Visual Studio to [run the xunit tests][xunit-runner] using the 'Test Explorer' window.

[xunit]: http://xunit.github.io/
[xunit-runner]: http://xunit.github.io/docs/running-v1-tests-in-vs.html
