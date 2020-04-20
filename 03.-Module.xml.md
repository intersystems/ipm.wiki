## Module.xml example

```
<?xml version="1.0" encoding="UTF-8"?>
<Export generator="Cache" version="25">
  <Document name="demo-module.ZPM">
    <Module>
      <Name>demo-module</Name>
      <Version>1.0.0</Version>
      <Packaging>module</Packaging>
      <Dependencies>
        <ModuleReference>
          <Name>MDX2JSON</Name>
          <Version>2.2.*</Version>
        </ModuleReference>
      </Dependencies>
      <Defaults>
        <Default Name="count" Value="7" />       
      </Defaults>
      <SourcesRoot>src</SourcesRoot>
      <Resource Name="Demo.PKG"/>
      <Resource Name="REST.Dispatch.CLS"/>
      <Resource Name="Demo.test.GBL"/>
      <Resource Name="Myapp.MAC" Directory="newmac"/>
      <UnitTest Name="/tests/unit_tests/" Package="Test.Unit" Phase="test"/>
      <SystemSetting Name="CSP.DefaultFileCharset" Value="UTF-8"/>
      <Invokes>
        <Invoke Class="Demo.First" Method="Populate"></Invoke>
        <Invoke Class="Demo.First" Method="Populate">
          <Arg>${count}</Arg>
          <Arg>test string</Arg>
        </Invoke>
      </Invokes>

      <CSPApplication
        Url="/hello"
        ServeFiles="1"
        Recurse="1"
        CookiePath="/hello"
        UseCookies="2"
        MatchRoles=":${dbrole}"
        PasswordAuthEnabled="1"
        UnauthenticatedEnabled="0"
       />

       <CSPApplication 
        Url="/rest-test"
        Path="/src/csp"
        Recurse="1"
        Directory="${cspdir}/rest-test" 
        MatchRoles=":${dbrole}"
        PasswordAuthEnabled="1"
        UnauthenticatedEnabled="0"
        DispatchClass="REST.Dispatch"
        ServeFiles="1"
        CookiePath="/rest-test"
        UseCookies="2"
       />
    </Module>    
  </Document>
</Export>


```

## Elements
1. `<Export generator="Cache" version="25">` - root element

2. `<Document>`<br>
In name attribute specify your module name with .ZPM suffix<br>
`<Document name="demo-module.ZPM">`

3. `<Module>` - contains all module metadata elements

4. `<Name>`<br>
Module name, don't use whitespace characters<br>
`<Name>demo-module</Name>`

5. `<Version>1.0.0</Version>`<br>
Module version<br>
`<Version>1.0.0</Version>`

6. `<Dependencies>`<br>
Module dependencies, specify each dependent module in `<ModuleReference>` element.<br>
In dependant module `Version` element you can specify an exact version (1.2.36) or use asterisk.<br>
`<Version>2.2.*</Version>` - means the latest version grater than 2.2.0 and less then 2.3.0<br>
`<Version>*</Version>` - means the latest version<br>


7. `<Defaults>` (starting from ZPM version 0.2)<br>
Contains one or more custom parameters with their default values<br>
You can use these parameters to transfer data to the module installer during installation.
If you define a parameter<br>
`<Default Name="count" Value="7" />`<br>
you can pass a parameter value in install or load command
`zpm: USER>install demo-module -Dzpm.count=12`

8. `<SourcesRoot>`<br>
Specify the directory where code of the module is placed<br>
This element is required<br>
`<SourcesRoot>src</SourcesRoot>`

9. `<Resource>`<br>
Use the following suffixes for different types of resources:

* .PKG - Package
* .CLS - Class
* .INC - Include
* .MAC - Routine
* .LOC - LocalizedErrorMessages
* .GBL - Global
* .DFI - DeepSee Item
* <nosuffix> - document 

Use default folders in /src:

* /cls - for your Classes (.PKG, CLS)
* /mac - for your Routines
* /inc - for Include

or specify Directory attribute

```   
      <SourcesRoot>src</SourcesRoot>
      <Resource Name="REST.Dispatch.CLS" />
      <Resource Name="Myapp.MAC" Directory="newmac"/>
```

10. `<UnitTest>`<br>
`<UnitTest Name="/tests/unit_tests/" Package="Test.Unit" Phase="test"/>`


11. `<Invokes>`<br>
Each `<Invoke>` indicates which Classmethod should be called at the module configuration stage (during installation)<br>
Specify method arguments with `<Arg>` if necessary.
```
<Invoke Class="Demo.First" Method="Populate">
    <Arg>${count}</Arg>
    <Arg>stringvalue</Arg>
</Invoke>
```

11. `<CSPApplication>`
Each `<CSPApplication>` defines a web application. Use attributes as they are described [here](https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GCI_manifest)
          






