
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
    	"copyright": "Copyright © 2015, vlopatin",
    	"authors": ["vlopatin"],
    	"dependencies": {
    		"dlangui": "0.6.11"
    	}
    }

