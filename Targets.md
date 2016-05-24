# MSBuild Targets
### Deploy
Copies the project's build output and `<Content />` items to [**$(DeploymentDir)**](Properties#deploymentdir).
* This target automatically executes after the project's **Build** target runs successfully.
* _Condition:_ [**$(DeploymentEnabled)**](Properties#deploymentenabled) equals **True**.
* Additional files can be specified in the [**@(Deploy)**](Items#deploy) item group.

### DeployPackage
Copies the project's NuGet package to [**$(DeploymentDir)**](Properties#deploymentdir).
* This target automatically executes after NuGet's **BuildPackage** target runs successfully.
* _Condition:_ [**$(DeploymentEnabled)**](Properties#deploymentenabled) equals **True**.
* Additional files can be specified in the [**@(NuGetPackage)**](Items#nugetpackage) item group.

### CleanDeploy
Deletes the project's entire output folder in [**$(DeploymentDir)**](Properties#deploymentdir).
* This target automatically executes after the project's **Clean** target runs successfully.
* _Condition:_ [**$(DeploymentEnabled)**](Properties#deploymentenabled) equals **True**.

### BuildDocumentation
Builds reference documentation for the output assembly.
* This target automatically executes after the **Build** target runs successfully, but before the **Deploy** target runs.
* _Condition:_ [**$(BuildDocumentationEnabled)**](Properties#builddocumentationenabled) equals **True**.
* _Condition_: [Sandcastle](http://shfb.codeplex.com) must be installed.
* Additional content and configuration files can be specified in various item groups.

### GetCommonAssemblyAttributes
Reflects into the output assembly, reads common assembly attributes and stores them in MSBuild properties.
* This target is automatically executed when building documentation or a NuGet package. You can also execute it yourself at any time.
* Executing this target causes the **Build** target to be executed, if it wasn't executed already.

*Output properties:*
> **$(TargetAssemblyVersion)**

> **$(TargetAssemblyInformationalVersion)**

> **$(TargetAssemblyTitle)**

> **$(TargetAssemblyDescription)**

> **$(TargetAssemblyConfiguration)**

> **$(TargetAssemblyProduct)**

> **$(TargetAssemblyCompany)**

> **$(TargetAssemblyCopyright)**