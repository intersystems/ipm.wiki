Available commands: 

* [config](#config)
* [help](#help)
* [install](#install)
* [list-dependents](#list-dependents) 
* [list-installed](#list-installed) 
* [load](#load) 
* [module-action](#module-action) 
* [orphans](#orphans) 
* [quit](#quit)
* repo 
* [search](#search)
* [uninstall](#uninstall) 


## Config

Update ZPM settings. The setting is a key-value pair.

**Command**: `config <action> [<key> [<value>]]`

**Arguments**:
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`action` - one of settings actions: list, get, set, delete
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`key` - setting key
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`value` - setting value

**Examples**:

`config set analytics 0`
      disable collecting analytics data

`config set analytics 1`
      enable collecting analytics data

`config list`
      list all settings

`config get analytics`
      get value for analytics key

`config delete analytics`
      reset to default value for analytics key

## Help
Displays help information for the shell or a particular command

**Command**: `help [flags] [<command>]`

**Alias**: `?`
  
**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-markdown`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Print detail in markdown format (for easy transfer to external documentation)
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-m`

&nbsp;&nbsp;&nbsp;&nbsp;`-verbose`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Show full detail
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-v`

**Arguments**:

&nbsp;&nbsp;&nbsp;&nbsp;command
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Command for which help information should be displayed

**Examples**:

`help -v install`
      
## Install

Installs a module available in a configured repository

**Command**: `install [flags] [<module> [<version>]]`

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-dev`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Sets the DeveloperMode flag for the module's lifecycle. Key consequences of this are that ^Sources will be configured for resources in the module, and installer methods will be called with the dev mode flag set.

&nbsp;&nbsp;&nbsp;&nbsp;`-keywords <value>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Searches for modules matching some set of keywords.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): -k

&nbsp;&nbsp;&nbsp;&nbsp;`-quiet`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces minimal output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): -q

&nbsp;&nbsp;&nbsp;&nbsp;`-verbose`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces verbose output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): -v

**Arguments**:

&nbsp;&nbsp;&nbsp;&nbsp;module 
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of module to install

&nbsp;&nbsp;&nbsp;&nbsp;version
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Version (or version expression) of module to install; defaults to the latest available if unspecified.

**Examples**:

`install restforms2`
<br>Installs the most recent version of **restforms2**  available in any configured repository in the current namespace.

## List-dependents

Lists modules dependent on the specified module

**Command**: `list-dependents [flags] <module> [<version>]`

**Alias**: `dependents`

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-repos <value>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Comma-separated list of repository names to search in. If unspecified, the version of the module in the current namespace will be used instead.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-r`

&nbsp;&nbsp;&nbsp;&nbsp;`-tree`
<br>&nbsp;&nbsp;&nbsp;&nbsp;If specified, show as a tree (rather than a flattened list)
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-t`

**Arguments**:

&nbsp;&nbsp;&nbsp;&nbsp;module
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of module for which dependent modules will be found

&nbsp;&nbsp;&nbsp;&nbsp;version
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Version of the module for which dependent modules will be found (in all configured repositories)

**Examples**:

`list-dependents HS.JSON`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Lists all currently-installed modules dependent on the currently-installed 'HS.JSON' version

`list-dependents -repos AppModules HS.JSON`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Lists all modules in the 'AppModules' repository dependent on all 'HS.JSON' versions.

`dependents -t -r AppModules HS.JSON 0.0.1+snapshot`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Lists all modules in the 'AppModules' repository dependent on 'HS.JSON' version '0.0.1+snapshot', as a tree.





## list-installed

Lists modules installed in the current namespace

**Command**: `list-installed [flags]`
**Alias**: `list`

**Flags**
&nbsp;&nbsp;&nbsp;&nbsp;`-tree`
<br>&nbsp;&nbsp;&nbsp;&nbsp;If specified, show dependency tree for installed modules
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-t`

**Examples**
`list-installed -tree`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Shows all installed modules in tree format.







## Load

Loads a module from the specified directory or archive into the current namespace. Dependencies are also loaded automatically, provided that they can be found in repositories configured with the 'repo' command.

**Command**: `load [flags] <path>`

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-dev`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Sets the DeveloperMode flag for the module's lifecycle. Key consequences of this are that ^Sources will be configured for resources in the module, and installer methods will be called with the dev mode flag set.

&nbsp;&nbsp;&nbsp;&nbsp;`-quiet`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces minimal output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-q`

&nbsp;&nbsp;&nbsp;&nbsp;`-verbose`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces verbose output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-v`

**Arguments**:

&nbsp;&nbsp;&nbsp;&nbsp;path
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Directory on the local filesystem, containing a file named module.xml

**Examples**:

`load C:\module\root\path\`<br>
`load C:\module\root\path\module-0.0.1.tgz`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Loads the module described in C:\module\root\path\module.xml

`load -dev -verbose C:\module\root\path\`<br>
`load -dev -verbose C:\module\root\path\module-0.0.1.tgz`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Loads the module described in C:\module\root\path\module.xml in developer mode and with verbose output.

## Module-action

Performs operations on modules - compiling, running tests, packaging/registering, etc.

`module-action <module> <actions> [flags]`

You can use this by starting a command with the module name.

`<module> <actions> [flags]`

Note that flags appear **after** all actions.

The standard lifecycle phases are:
* clean: removes all dependencies that are not required by other installed modules and their resources. Dependencies required by other modules will also be removed if the -DClean.Force=1 flag is specified.
* reload: pulls module source code into the namespace from disk. Does not compile.(style="font-size:bold;")
* validate: ensures that module API section is up to date, that module resource processor attributes are valid, and that the resources exported to the filesystem (and possible to source control) are consistent with what is in the database.
* compile: compiles all resources within the module.
* activate: performs post-compilation installation/configuration steps.
* test: runs any unit tests associated with the module, in the current namespace.
* package: exports the module's resources and bundles them into a module artifact (.tgz file).
* verify: installs that artifact in a separate namespace, then runs integration tests (if any).
* register: saves that artifact into the current namespace's module cache. This is accessible to other instances configured to look at the current namespace as a module repository.
* publish: saves that artifact to the repository for which deployment is enabled. Currently, there may only be one of these per namespace.

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-dev`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Sets the DeveloperMode flag for the module's lifecycle. Key consequences of this are that ^Sources will be configured for resources in the module, and installer methods will be called with the dev mode flag set.

&nbsp;&nbsp;&nbsp;&nbsp;`-only`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Only runs the specified phase(s), rather than also running predecessors.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): -o

&nbsp;&nbsp;&nbsp;&nbsp;`-quiet`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces minimal output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-q`

&nbsp;&nbsp;&nbsp;&nbsp;`-verbose`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces verbose output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-v`

**Arguments**:

&nbsp;&nbsp;&nbsp;&nbsp;module
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of module on which to perform lifecycle actions

&nbsp;&nbsp;&nbsp;&nbsp;actions
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Space-delimited list of module lifecycle phases to run

**Examples**:

`module-action MyModuleName compile`
<br>Compiles the module named "MyModuleName"

`MyModuleName clean register`
<br>Performs multiple actions on the module named "MyModuleName"; "clean" deletes all of its dependenices, and "install" will then re-download them, package the module, and register it in the current namespace's module cache.

`MyUIModule compile -v -Dmyparam=42`
<br>Compiles the module named MyUIModule with verbose output and pParams("myparam") (passed to all lifecycle phases) set to 42.


## Orphans

Lists resources in the current namespace's default code database that are not part of any module.

**Command**: `orphans [flags]`

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-type <value>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Type (e.g., extension) of resource to show; if unspecified, all types are included.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-t`

**Examples**:
`orphans -type CLS`








## Quit

Exits the package manager shell

**Command**: `quit`

**Aliases**: `q`, `exit`


## Search

Shows all modules in current registry

**Command**: `search`

**Alias**: `find`

**Examples**:

`search`
<br>Shows all modules in current registry

## Uninstall 

Uninstalls a module currently installed locally. This will be prevented if other modules depend on the named module, unless the -force flag is specified.

**Command**: `uninstall [flags] <module>`

**Flags**:

&nbsp;&nbsp;&nbsp;&nbsp;`-force`
<br>&nbsp;&nbsp;&nbsp;&nbsp;If specified, the module will be uninstalled even if other modules depend on it.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-f`

&nbsp;&nbsp;&nbsp;&nbsp;`-purge`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Purge data from tables during uninstall.

&nbsp;&nbsp;&nbsp;&nbsp;`-quiet`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces minimal output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-q`

&nbsp;&nbsp;&nbsp;&nbsp;`-recurse`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Also recursively uninstall dependencies. By default, will not uninstall dependencies that are also required by other installed modules; the -force flag overrides this.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-r`

&nbsp;&nbsp;&nbsp;&nbsp;`-verbose`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Produces verbose output from the command.
<br>&nbsp;&nbsp;&nbsp;&nbsp;alias(es): `-v`

**Arguments**

&nbsp;&nbsp;&nbsp;&nbsp;module
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of a module to uninstall

**Examples**

`uninstall restforms2`
<br>Uninstalls **restforms2** from the current namespace.

