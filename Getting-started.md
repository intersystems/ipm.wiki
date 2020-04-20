1. Download the [latest version](https://pm.community.intersystems.com/packages/zpm/latest/installer) of ZPM from the registry

2. Import the zpm.xml into IRIS and compile via any desired way (Management Portal, Studio or Terminal)

> If you are working with InterSystems IRIS Community Edition in Docker, you can use 
> `iintersystemsdc/iris-community:2020.2.0.196.0-zpm` Image, which already includes ZPM
> instead of step 1 and 2.

3. Check if you call a zpm in command line and get the following

```
    USER>zpm
    zpm: USER>
```

You can use ZPM to install modules in any namespace.
 
4. To get the list of all available modules use **search** command

```
    zpm: USER>search
    registry https://pm.community.intersystems.com:
    analyzethis 1.1.4
    dsw 2.1.41
    objectscript-package-template 1.0.3
```

The Registry pm.community.intersystems.com is used by default.

5. Install or Update a module using **install** command:

```
    zpm: USER>install objectscript-package-template
```
or 
```
    zpm: USER>install objectscript-package-template -v
```

Key -v (-verbose) produces verbose output from the command.
