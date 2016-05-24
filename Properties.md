# MSBuild Properties
White Tie offers several MSBuild properties with sensible default values. Any of White Tie's properties can be overridden in your project file or as global parameters passed to the MSBuild program directly.

##### $(SolutionDir)
A string property referring to the full path of the directory containing the solution (.sln) file. This property is normally undefined when building outside of Visual Studio; however, White Tie ensures that it is assigned.
> Note: It is assumed that _WhiteTie.props_ is located under your solution's _packages_ folder at its default location, as installed by NuGet. Changing the location of _WhiteTie.props_ or the location of the _packages_ folder, may cause White Tie to fail.

##### $(SourceDir)
A string property referring to the full path of the solution's _Source_ directory.

##### $(BuildDir)
A string property referring to the full path of the solution's _Build_ directory.

##### $(DeploymentDir)
A string property referring to the full path of the solution's _Deployment_ directory.

##### $(TestingDir)
A string property referring to the full path of the solution's _Testing_ directory.

##### $(NuGetDir)
A string property referring to the full path of the solution's _.nuget_ directory.
> The _.nuget_ directory is created automatically by Visual Studio when the [NuGet Package Restore](http://docs.nuget.org/docs/reference/package-restore) feature is enabled for the solution. (Note that it's only required when using White Tie in _Visual Studio 2013_.)

##### $(PreRelease)
A string property indicating whether a pre-release version is being built and its name.
* Any value is permitted; e.g., Alpha, Beta, RC, Private, etc.
* This property is automatically assigned if a [semantic version](http://semver.org) string is specified in the `AssemblyInformationalVersionAttribute` of the output assembly; e.g., 1.4.0-Alpha
* Any non-empty value effects the version of the NuGet package and whether compiled documentation is marked as preliminary.

##### $(StaticAnalysisEnabled)
A boolean property that enables static analysis; e.g., FxCop, StyleCop and Code Contracts.
* Only static analysis tools that are already installed are executed.
* Specifying this property overrides a corresponding setting for each tool in the project file; therefore, setting this property to **True** enables all static analysis. Setting it to **False** disables all static analysis. Omitting it causes each tool to inherit its specific setting from the project file.
* This property is automatically set to **True** when the **Configuration** property equals **Release**. Other configurations will inherit settings from the project file.

##### $(DeploymentEnabled)
A boolean property that allows the **Deploy**, **DeployPackage** and **CleanDeploy** targets to execute.
* This property is automatically set to **True** when the **Configuration** property equals **Release**.

##### $(BuildDocumentationEnabled)
A boolean property that indicates whether the **BuildDocumentation** target can be executed.
* This property is automatically set to **True** when [Sandcastle](https://shfb.codeplex.com) is installed and the **Configuration** property equals **Release**.

##### $(BuildPackage)
A boolean property that causes a NuGet package to be built as part of the project's output.
* Building a NuGet package requires [NuGet Package Restore](http://docs.nuget.org/docs/reference/package-restore) to be enabled on the solution in _Visual Studio 2013_ only. In Visual Studio 2015, White Tie automatically downloads NuGet.exe before building the package.
* A _.nuspec_ file is generated automatically from the [properties listed below](#nuspec-properties). NuGet [replacement tokens](http://docs.nuget.org/docs/reference/nuspec-reference/#Replacement_Tokens) are used as some of the default values. White Tie derives these tokens from attributes in the output assembly.
* This property is automatically set to **True** when the **Configuration** property equals **Release**.

##### $(PackageReferencedProjects)
A boolean property that indicates whether to generate dependencies from project references.
* The default value is **True**.
* A reference to a project that uses White Tie and generates a package is added as a dependency.
* A reference to a project that does not use White Tie or does not generate a package is automatically merged into the NuGet package that is created for the current project.

##### $(PackageSymbols)
A boolean property that indicates whether the NuGet package will include .pdb files, when available, for assemblies in the 'lib' folders.
* The default value is **False** for **Release** builds and **True** for **Debug** builds.

##### $(PackageXmlDocumentation)
A boolean property that indicates whether the NuGet package will include .xml documentation files, when available, for assemblies in the 'lib' folders.
* The default value is **True**.

##### $(PackageCompiledDocumentation)
A boolean property that indicates whether the NuGet package will include .chm documentation files, when available, for assemblies in the 'lib' folders.
* The default value is **True**.

##### $(PackageContent)
A boolean property that indicates whether the NuGet package will include *Content* items, when available.
* The default value is **False**.

## NuSpec Properties
The following properties are used to generate a [.nuspec file](http://docs.nuget.org/docs/reference/nuspec-reference) when [**$(BuildPackage)**](#buildpackage) equals **True**.

<table>
<tr><th>Property</th><th>Default Value</th></tr>
<tr><td>$(NuSpecId)</td><td>$id$</td></tr>
<tr><td>$(NuSpecVersion)</td><td>$version$</td></tr>
<tr><td>$(NuSpecTitle)</td><td>$title$</td></tr>
<tr><td>$(NuSpecAuthors)</td><td>$author$</td></tr>
<tr><td>$(NuSpecOwners)</td><td>$author$</td></tr>
<tr><td>$(NuSpecDescription)</td><td>$description$</td></tr>
<tr><td>$(NuSpecReleaseNotes)</td><td></td></tr>
<tr><td>$(NuSpecSummary)</td><td>$product$</td></tr>
<tr><td>$(NuSpecLanguage)</td><td>en-us</td></tr>
<tr><td>$(NuSpecProjectUrl)</td><td></td></tr>
<tr><td>$(NuSpecIconUrl)</td><td></td></tr>
<tr><td>$(NuSpecLicenseUrl)</td><td></td></tr>
<tr><td>$(NuSpecCopyright)</td><td>$copyright$</td></tr>
<tr><td>$(NuSpecRequireLicenseAcceptance)</td><td>false</td></tr>
<tr><td>$(NuSpecTags)</td><td></td></tr>
<tr><td>$(NuSpecDevelopmentDependency)</td><td>false</td></tr>
</table>

## Documentation Properties
The following properties are used to generate documentation when [**$(BuildDocumentationEnabled)**](#builddocumentationenabled) equals **True**.

<table>
<tr><th>Property</th><th>Description</th><th>Default Value</th></tr>
<tr><td>$(DocumentationProjectName)</td><td>Name of project.</td><td>Value of <strong>AssemblyTitleAttribute</strong></td></tr>
<tr><td>$(DocumentationProductName)</td><td>Name of product.</td><td>Value of <strong>AssemblyProductAttribute</strong></td></tr>
<tr><td>$(DocumentationCompanyName)</td><td>Name of company.</td><td>Value of <strong>AssemblyCompanyAttribute</strong></td></tr>
<tr><td>$(DocumentationCopyright)</td><td>Copyright string.</td><td>Value of <strong>AssemblyCopyrightAttribute</strong></td></tr>
<tr><td>$(DocumentationVersion)</td><td>Product version.</td><td>Value of <strong>AssemblyVersionAttribute</strong></td></tr>
<tr><td>$(DocumentationProjectSummary)</td><td>Project summary string.</td><td></td></tr>
<tr><td>$(DocumentationRootTopicEnabled)</td><td>Generates a topic container.</td><td>True</td></tr>
<tr><td>$(DocumentationRootTopicTitle)</td><td>Title of the root container.</td><td>Namespaces</td></tr>
<tr><td>$(DocumentationFeedbackEmail)</td><td>Email address for feedback.</td><td></td></tr>
<tr><td>$(DocumentationFeedbackLinkText)</td><td>Email link text for feedback.</td><td>Send Feedback to $(DocumentationCompanyName)</td></tr>
<tr><td>$(DocumentationHeader)</td><td>Header string for all topics.</td><td></td></tr>
<tr><td>$(DocumentationFooter)</td><td>Footer string for all topics.</td><td>Updated on $([System.DateTime]::Today.ToString('D'))</td></tr>
<tr><td>$(DocumentationStyle)</td><td>Name of presentation style.</td><td>VS2013</td></tr>
<tr><td>$(DocumentationLanguage)</td><td>Language identifier.</td><td>en-US</td></tr>
</table>