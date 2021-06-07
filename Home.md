Welcome to the Plance wiki!

This wiki aims to provide you enough info to working with Plance in an efficient way.

## 1. Introduction
Plance is a powerful but minimal tool that will help you to organize and build your projects. This guide covers the most important parts of working with this awesome tool.

### 1.1 Creating a project
Though it is not necessary, I recommend you to put your projects into a Workspace folder just to keep things organized.
Navigate to that folder and use the Plance command: `plance new <project name> [-t type]`

This will create a new directory with a `src` folder, a README, and the Plance Info files. If you specify a project type (C or C++) a "Hello World!" example will be created in the directory which contains the source files.

If you need a folder not to match the project name, use `plance new <project name> --dir <dirname>`, along with the type option already mentioned.

### 1.2 Initializing a Plance project in an existing directory
> *AKA migrating a project to Plance*
Sometimes you have an existing project and you want to use the advantage of plans. This is the reason why `plance init` exists. Issuing this command can be completed complemented with the following options:

`plance init [--name name] [--create-source]`

* `--name`: if present, the project name will be set to its value instead of the directory name. 
* `--create-source`: if present, a new source directory will be created.

### 1.3 Deleting a project
You probably haven't notice that Plance automatically saves the name and the path of the project in an internal config file (in its current phase of development, it actually doesn't). This is why `rm -r` is not equivalent to `plance delete`. It removes the given project from the config file. 

The delete subcommand is issued this way: `plance delete <path or name>`. It searches for the given path or name and removes it from the config. 