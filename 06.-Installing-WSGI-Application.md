# Introduction to running WSGI in IRIS

With IRIS 2024+, users can host [WSGI](https://peps.python.org/pep-3333/) applications using `Security.Applications`. As an example, a user can do something like this

## Minimum working example
```objectscript
zn "%SYS"
Kill props
Set props("Description") = "Sample WSGI Application"
Set props("MatchRoles") = ":%All"
Set props("WSGIAppLocation") = "/path/to/flaskapp"
Set props("WSGIAppName") = "myapp"
Set props("WSGICallable") = "app"
Set props("DispatchClass") = "%SYS.Python.WSGI" // important, otherwise will be recognized as CSP application
Set sc = ##class(Security.Applications).Create("/flask", .props)
zw sc
```
where `/path/to/flaskapp` directory contains an `myapp.py` file that reads
```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, WSGI!"
```

Now, going to the URL http(s)://<iris-root>/flask/, it should show "Hello, WSGI!" in plain text.

## Common pitfalls
* If the URL http(s)://<iris-root>/flask/ is not working, check for the trailing slash first, which must be present.

* Also, when running for the first time, `flask` needs to be [installed](https://docs.intersystems.com/iris20242/csp/docbook/DocBook.UI.Page.cls?KEY=GEPYTHON_loadlib) for embedded python (not your local OS-level python interpreter). 

* Finally, read permission of IRIS user must be granted to `/path/to/flaskapp/myapp.py` and all parent folders.

* If the error still can't be resolved, check for messages.log. You can also post an issue.

# Using IPM to ship WSGI applications for easy install

IPM makes the process easier by 
1. copying flask app directory to a place with guaranteed read-access 
2. installing relevant python dependencies in a `requirements.txt` file

## Package Example
Here is an [example](https://github.com/isc-shuliu/flask-demo) that can be installed easily wherever IPM (v0.6.3+) is installed on IRIS 2024+. Clone this package to a suitable <PACKAGE_ROOT>, and start an IRIS terminal
```objectscript
zn "%SYS"
zpm "load <PACKAGE_ROOT>"
```
Hint: you need to install zpm following instructions [here](https://github.com/intersystems/ipm?tab=readme-ov-file#installing-objectscript-package-manager-client) first for the `zpm` command to work.

The module.xml of the above repo is also listed here for quick reference
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Export generator="Cache" version="25">
  <Document name="flask-demo.ZPM">
    <Module>
      <Name>flask-demo</Name>
      <Version>1.0.0</Version>
      <Description>This is a demo of a flask application</Description>
      <Keywords>flask</Keywords>
      <Author>
        <Person>Shuheng Liu</Person>
        <Organization>InterSystems</Organization>
        <CopyrightDate>2024</CopyrightDate>
        <License>MIT</License>
        <Notes>notes</Notes>
      </Author>
      <Packaging>module</Packaging>
      <SystemRequirements Version=">=2024.1" />
      <SourcesRoot>src</SourcesRoot>
      <FileCopy Name="src/python/flaskapp/" Target="${libdir}flask-demo/flaskapp/"/>
      <SystemSetting Name="CSP.DefaultFileCharset" Value="UTF-8"/>

      <WSGIApplication
        Url="/my/flask/demo"
        UnauthenticatedEnabled="1"
        Description="Sample WSGI application using Flask"
        MatchRoles=":${dbrole}"
        WSGIAppLocation="${libdir}flask-demo/flaskapp/"
        WSGIAppName="app"
        WSGICallable="app"
       />
    <AfterInstallMessage>Module installed successfully!</AfterInstallMessage>     
    </Module>    
  </Document>
</Export>
```