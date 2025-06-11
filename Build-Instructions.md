This document provides information on how to build and execute the SoWin examples:
* EmptyTest - A simple SoWin ExaminerViewer, with no content
* HelloCone - A simple SoWin ExaminerViewer displaying a cone
* Teapot - A simple SoWin ExaminerViewer displaying a teapot loaded from an Open Inventor file

>[!Note]
> Make sure that the **COINDIR** environment variable is set to the path where the Coin3D libraries have been installed.
> Usually this is "_C:\Coin3D_".

# EmptyTest Example

To build the _EmptyTest_ example, use the "**Coin3dExamples.sln**" file found in the _build/msvc15_ directory. Select **Build** for the **EmptyTest** project.

## EmptyTest Runtime Execution

To run the EmptyTest example, configure the Debugging EmptyTest Property Page (in Visual Studio 2017) to reference the correct "_Working Directory_". Also make sure the "_Environment_" **PATH** variable is set to "**%COINDIR%\bin;%PATH%**".

For example:
![EmptyTest runtime properties](https://github.com/magic-lantern-studio/mle-sowin-examples/blob/master/EmptyTest/doc/EmptyTest-runtime-properties-20240808.png)

# HelloCone Example

To build the _HelloCone_ example, use the "**Coin3dExamples.sln**" file found in the _build/msvc15_ directory. Select **Build** for the **HelloCone** project.

## HelloCone Runtime Execution

To run the HelloCone example, configure the Debugging HelloCone Property Page (in Visual Studio 2017) to reference the correct "_Working Directory_". Also make sure the "_Environment_" **PATH** variable is set to "**%COINDIR%\bin;%PATH%**".

For example:
![HelloCone runtime properties](https://github.com/magic-lantern-studio/mle-sowin-examples/blob/master/HelloCone/doc/HelloCone-runtime-properties-20240808.png)

# Teapot Example

To build the _Teapot_ example, use the "**Coin3dExamples.sln**" file found in the _build/msvc15_ directory. Select **Build** for the **Teapot** project.

## Teapot Runtime Execution

To run the Teapot example, configure the Debugging Teapot Property Page (in Visual Studio 2017) to reference the correct "_Working Directory_". Also make sure the "_Environment_" **PATH** variable is set to "**%COINDIR%\bin;%PATH%**".

For example:
![Teapot runtime properties](https://github.com/magic-lantern-studio/mle-sowin-examples/blob/master/Teapot/doc/Teapot-runtime-properties-20240808.png)