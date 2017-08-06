Accordingly to [nuspec reference](https://docs.microsoft.com/en-us/nuget/schema/nuspec)

![nuspec](https://docs.microsoft.com/en-us/nuget/schema/media/schemaexplorer.png)

Property         | Attribute
-----------------|-----------
**version**      | ```[assembly: Nuget(Version = "1.0")]```
**description**  | ```[assembly: Nuget(Description = "Package description")]```
**authors**      | ```[assembly: NugetAuthor("Owner name", isOwner: false)]```
title            | ```[assembly: Nuget(Title = "Package title")]```
owners           | ```[assembly: NugetOwner("Owner name")]``` <br> ```[assembly: NugetAuthor("Owner name", isOwner: true)]```
projectUrl       | ```[assembly: Nuget(ProjectUrl = "https://url.com")]```
licenseUrl       | ```[assembly: Nuget(LicenseUrl = "https://url.com/license.txt")]```
iconUrl          | ```[assembly: Nuget(IconUrl = "https://url.com/icon.ico")]```
requireLicenseAcceptance | ```[assembly: Nuget(RequireLicenseAcceptance = true)]```
developmentDependency | ```[assembly: Nuget(DevelopmentDependency = true)]```
summary          | ```[assembly: Nuget(Summary = "Package summary")]```
releaseNotes     | ```[assembly: Nuget(ReleaseNotes = "Package release notes")]```
copyright        | ```[assembly: Nuget(Copyright = "Package copyright")]```
language         | ```[assembly: Nuget(Language = "Package language")]```
tags             | ```[assembly: Nuget(Tags = "Package language")]```
serviceable      | ```[assembly: Nuget(Serviceable = true)]```
minClientVersion | ```[assembly: Nuget(MinClientVersion = "3.0")]```
packageTypes     | **Not supported yet**
dependencies     | ```[assembly: NugetPackageDependency("DependencyPackageID", "[1.0,)", "net452")]``` <br> ```[assembly: NugetPackageDependenciesFromConfiguration(AllDependenciesForAnyFramework = true)]``` <br> ```[assembly: NugetPackageDependenciesFilter("DependencyPackageIDMask*")]```
frameworkAssemblies | ```[assembly: NugetFrameworkReference("System.IO", "net452")]```
references       | ```[assembly: NugetPackageAssemblyReference("Package.dll", "net452")]```
contentFiles     | **Not supported yet**