## Why did i get this alert?
As the runtime gets updates, especially during preview, you may be prompted to update your app to accommodate the changes in the runtime. Please follow the guide below to make relevant changes to your app.

## What is changing?
Refer to [this announcement](https://github.com/Azure/app-service-announcements/issues/129) for detailed information on the changes in the runtime.

## What do i need to do?
### Select function langauge
> The runtime update allows you to run functions from of a single selected language.

Select a language by adding an App setting named **FUNCTIONS_WORKER_RUNTIME**
  - Set value to **dotnet** for CSharp/Fsharp/Precompiled functions
  - Set value to **node** for JavaScript functions
  - Set value to **java** for  Java functions

### Add version information to host.json
> The "version": "2.0" setting is now required in host.json

1. Go to the Function App Setting tab from portal
2. Scroll down, locate the host.json section and add `"version": "2.0"` to your host.json

### Update your extensions
> Changes in the extension model requires an update your installed extensions, additionally if you are using blob, queue, and table triggers and bindings you would have to install storage extension (which was previously part of the runtime).

1. Stop the function app.
2. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
3. Navigate to d:\home\site\wwwroot
4. Delete the bin directory (click the circle icon next to folder)
5. Edit extensions.csproj
6. If you are use blob, queue, and table bindings add the following line to extensions.csproj

    `<PackageReference Include="Microsoft.Azure.WebJobs.Script.ExtensionsMetadataGenerator" Version="1.0.0" />`
7. Update the extensions with the version you need to install ([See the table below](#what-nuget-packages-do-i-need))
8. Save the changes
9. Run `dotnet build extensions.csproj -o bin --no-incremental  --packages D:\home\.nuget`
10. Start the function app

### What Nuget packages do I need?
This table is up to date as of September 19 2018. Please refer to NuGet.org for latest package versions.

|NuGet Package | Version | Notes |
| --- | --- | --- |
|Microsoft.NET.Sdk.Functions | 1.0.22 |
|Microsoft.Azure.WebJobs.Extensions.CosmosDB | 3.0.1|
|Microsoft.Azure.WebJobs.Extensions.DurableTask | 1.6.2|
|Microsoft.Azure.WebJobs.Extensions.MicrosoftGraph| 1.0.0-beta6|
|Microsoft.Azure.WebJobs.Extensions.ServiceBus | 3.0.0 | * see below
|Microsoft.Azure.WebJobs.Extensions.EventHubs | 3.0.0|
|Microsoft.Azure.WebJobs.Extensions.SendGrid | 3.0.0|
|Microsoft.Azure.WebJobs.Extensions.EventGrid | 2.0.0|
|Microsoft.Azure.WebJobs.Extensions.Storage | 3.0.0|
|Microsoft.Azure.WebJobs.Extensions.Twilio | 3.0.0|
|Microsoft.Azure.WebJobs.Script.ExtensionsMetadataGenerator | 1.0.1|

`*` Please note that Microsoft.Azure.WebJobs.Extensions.ServiceBus is a new package (the previous one, used for functions V1 and earlier V2 previews was named Microsoft.Azure.WebJobs.ServiceBus)

### Sample extensions.csproj
```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
	<WarningsAsErrors></WarningsAsErrors>
	<DefaultItemExcludes>**</DefaultItemExcludes>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.CosmosDB" Version="3.0.1-beta1" />
    <PackageReference Include="Microsoft.Azure.WebJobs.Extensions.SendGrid" Version="3.0.0-beta8" />
    <PackageReference Include="Microsoft.Azure.WebJobs.Script.ExtensionsMetadataGenerator" Version="1.0.0" />
  </ItemGroup>
</Project>
```

## Having trouble installing extensions?
Below has some steps to help troubleshoot function extensions in the portal and where/how to debug.

### Known issues
- Installing more that one extension is not very consistent at the moment. A [runtime update](https://github.com/Azure/azure-functions-host/pull/3196) is going to address this.

### Where are my extension installation logs
1. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
2. Navigate to D:\home\data\Functions\extensions
3. Each extension installation would generate a <Guid>.json file.