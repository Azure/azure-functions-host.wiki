## Updating extension versions

As the runtime gets updates, especially during preview, you may be prompted to update your extension versions. By clicking to update, a newer version of the extensions will be pulled into your app. Please verify that everything works as expected after updating, and if you have any issues follow the troubleshooting guide below.

> IMPORTANT: A recent update to the v2 runtime moved some functionality into a new extension.  This means if you have apps which were using Blob, Queue, or Table triggers or bindings, you need to install this new extension.  To install, open the app and navigate to the **Integrate** section of the app.  You should be prompted to install the `Microsoft.Azure.WebJobs.Extensions.Storage` extension.  After installing the extension, the app should work as it did previously.

## Troubleshooting guide
Below has some steps to help troubleshoot function extensions in the portal and where/how to debug.

### Known issues
- Installing more that one extension is not very consistent at the moment. A [runtime update](https://github.com/Azure/azure-functions-host/pull/3196) is going to address this.

### Where are my extension installation logs
1. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
2. Navigate to D:\home\data\Functions\extensions
3. Each extension installation would generate a <Guid>.json file.

### How to fix a function app in a bad state
1. Stop the function app.
2. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
3. Navigate to d:\home\site\wwwroot
4. Delete the bin directory
5. Edit extensions.csproj
6. Add / Update with the extensions with the version you need to install
7. Run `dotnet build extensions.csproj -o bin --no-incremental  --packages D:\home\.nuget`
8. Start the function app

### What Nuget packages do I need?
Please refer NuGet.org for latest package versions.

|NuGet Package | Version |
| --- | --- |
|Microsoft.NET.Sdk.Functions | 1.0.14 |
|Microsoft.Azure.WebJobs.Extensions.CosmosDB | 3.0.0-beta7|
|Microsoft.Azure.WebJobs.Extensions.DurableTask | 1.5.0|
|Microsoft.Azure.WebJobs.Extensions.MicrosoftGraph| 1.0.0-beta3|
|Microsoft.Azure.WebJobs.ServiceBus | 3.0.0-beta5|
|Microsoft.Azure.WebJobs.Extensions.EventHubs | 3.0.0-beta5|
|Microsoft.Azure.WebJobs.Extensions.SendGrid | 3.0.0-beta5|
|Microsoft.Azure.WebJobs.Extensions.EventGrid | 2.0.0-beta1|

### Sample extensions.csproj
```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
	<WarningsAsErrors></WarningsAsErrors>
	<DefaultItemExcludes>**</DefaultItemExcludes>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.CosmosDB" Version="3.0.0-beta7" />
    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.SendGrid" Version="3.0.0-beta5" />
    <PackageReference Include="Microsoft.Azure.WebJobs.Script.ExtensionsMetadataGenerator" Version="1.0.0-beta3" />
  </ItemGroup>
</Project>
```