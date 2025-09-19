Availability: IPM v0.11.0
Note: Logging, rollback, and mirroring support will be added in future versions.

IPM 0.11.0 adds a native, in-place module update flow. This page covers:

What zpm "update" does

How to adopt the update framework in your module

Best practices for writing update steps

What does update do?

zpm "update <module> [<new version>]" resolves the target version, then runs your module’s registered update steps (see Adopt the framework below). If <new version> is omitted, the latest available version in configured repositories is used.

Adopt the framework in your module

Declare an update package in module.xml.
Add <UpdatePackage> pointing at the package that will contain your update classes (see example below).

Create a version class that extends the base.
For each major version you’ll update to, add V<major target version> in your update package and extend %IPM.General.Update.VersionBase.

Order your steps.
Implement ClassMethod GetOrderedMethods() As %Library.DynamicArray returning update method names to run, in order.