Often you develop several separated projects with some shared NuGet packages. Everything is good until you need rapidly change this shared package assemblies. Full flow would be:
1. Change NuGet package assemblies source code.
2. Compile assemblies.
3. Pack NuGet package with appropriate package version (which follows approved version sequence. Because your developing process fully automated with [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) system. Right?)
4. Place package in shared location (either local or remote feed)
5. Update NuGet package references in dependent projects
6. Recompile projects.
7. Check compatibility.

To simplify this process current adaptation proposes process called NuGet debug substitution. Since the adaptation already knows what files package contains and where they are located it can substitute them in dependent solution folders.
So flow will be:
1. Change NuGet package assemblies source code.
2. Compile assemblies.
3. Recompile dependent projects.
4. Check compatibility.

Of course after successful check you will need to follow main development flow but only once.

# How to use
First define 
```csharp
[assembly: NugetDebugSubstitution(configurationFilePath: null, generateTemplateFile: true)]
```

This adaptation instruct engine to substitute dependant solution which specified in configuration file. By default configuration file placed in solution folder with name **NuGet.Debug.config**.

# Configuration file structure

## Scheme

```xml
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">

  <xs:complexType name="solutionType">
    <xs:simpleContent>
      <xs:extension base="xs:string">
        <xs:attribute type="xs:string" name="dir" use="required"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
  
  <xs:complexType name="packageType">
    <xs:sequence>
      <xs:element type="solutionType" name="solution" maxOccurs="unbounded" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute type="xs:string" name="id" use="required"/>
  </xs:complexType>
  
  <xs:complexType name="configurationType">
    <xs:sequence>
      <xs:element type="packageType" name="package" maxOccurs="unbounded" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  
  <xs:element name="configuration" type="configurationType"/>
  
</xs:schema>
```
## Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <package id="PackageID">
    <solution dir="c:\projects\solution\" />
  </package>
</configuration>
```

# Possible issues
Make sure your project references inside ```*.csproj``` file does not contains concrete assembly version
```
<Reference Include="PackageAssembly, Version=1.2.3, Culture=neutral, PublicKeyToken=31bf3996ad364e35, processorArchitecture=MSIL">
    <HintPath>..\packages\PackageID.1.2.3\lib\net45\PackageAssembly.dll</HintPath>
</Reference>
```
If so change them to 
```
<Reference Include="PackageAssembly">
    <HintPath>..\packages\PackageID.1.2.3\lib\net45\PackageAssembly.dll</HintPath>
</Reference>
```

# Limitations
* This will not work for ```content``` files.