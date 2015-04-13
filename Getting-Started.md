
This tutorial describes creation of simple DlangUI based application.

## Build requirements


To build application you will need [DMD](http://dlang.org/download.html) 2.066 or newer compiler and [DUB](http://code.dlang.org/download) 0.9.23 or newer.

Ensure that dmd and dub are available in command line.

Both following commands must show help text:

    dub --help
    dmd --help

## Creating new DUB project

In command line, go to some directory where you want to put your new project.

E.g. I'm using directory dlangui-examples.

Use following command to create stub project

    dub init helloworld dlangui

Where

* helloworld is name of directory and project
* dlangui is dependency library name

Following directory structure will be created by DUB for our new project:

    dlangui-examples
        helloworld
            source           -- directory with .d sources
                app.d        -- main source file
            .gitignore       -- useful when you are planning to put your project into GIT repository
            dub.json         -- DUB project file

Generated app.d file content:

    import std.stdio;

    void main()
    {
    	writeln("Edit source/app.d to start your project.");
    }

Generated dub.json file content:

    {
    	"name": "helloworld",
    	"description": "A minimal D application.",
    	"copyright": "Copyright © 2015, username",
    	"authors": ["username"],
    	"dependencies": {
    		"dlangui": "0.6.11"
    	}
    }

Build and run your app - execute following `dub run` command inside `helloworld` directory:

    cd helloworld
    dub run

You will see output similar to

    D:\projects\d\dlangui-examples\helloworld>dub run
    Fetching derelict-sdl2 1.9.5 (getting selected version)...
    Placing derelict-sdl2 1.9.5 to C:\Users\vlopatin\AppData\Roaming\dub\packages\...
    Target gl3n 1.0.1 is up to date. Use --force to rebuild.
    Target dlib 0.5.2 is up to date. Use --force to rebuild.
    Target derelict-util 1.9.1 is up to date. Use --force to rebuild.
    Target derelict-ft 1.0.2 is up to date. Use --force to rebuild.
    Building derelict-sdl2 1.9.5 configuration "library", build type debug.
    Running dmd...
    Target derelict-gl3 1.0.12 is up to date. Use --force to rebuild.
    Building dlangui 0.6.11 configuration "default", build type debug.
    Running dmd...
    Building helloworld ~master configuration "application", build type debug.
    Compiling using dmd...
    Linking...
    Copying files for dlangui...
    Running .\helloworld.exe
    Edit source/app.d to start your project.

DUB fetches project dependencies from repository, then builds application.

Executable will be placed into project directory unless other location is configured in `dub.json`

Following line is actually produced by your application

    Edit source/app.d to start your project.

