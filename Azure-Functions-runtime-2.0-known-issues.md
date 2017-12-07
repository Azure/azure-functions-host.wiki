The Azure Functions runtime 2.0 (WebJobs SDK script) is in early preview and active development. This new version brings some new features, breaking changes, and its current state, does not have full functional parity with version 1.0.

This wiki page covers some of the key gaps and breaking changes you'll find in the preview **and does not reflect features that will or will not be supported when 2.0 is released**.

During the preview, breaking changes *will be* introduced in minor releases/updates. **Do not use this version to handle production workloads**.

### Functional Gaps
Features that have not yet been migrated to Azure Functions 2.0

- The runtime does not register 1.0 built in bindings and triggers by default. the following bindings are registered: (additional bindings may be registered using the new extensibility model)
  - HTTP Trigger
  - Timer trigger
  - Blob storage trigger, input and output bindings
  - Table storage input and output bindings
  - Storage Queue trigger and output bindings
- Supported languages limited to:
    - .NET Languages using the pre-compiled and scripted (C# and F#) models
    - JavaScript (Node.js, no automatic Typescript compilation)
    - Java
- Open API/Swagger for functions
- Provider WebHooks support (e.g. first class GitHub, Slack, Azure Events)
- Some bindings have not yet been updated: [Service Bus](https://github.com/azure/azure-webjobs-sdk/issues/1329)
- Proxies do not yet work in 2.0. [Announcment](https://github.com/Azure/app-service-announcements/issues/68)
### Known Issues
Some of the key issues are:
- First request to function endpoint may result in a 404 ([#1944](https://github.com/Azure/azure-webjobs-sdk-script/issues/1944))
- Package restore not fully functional and not yet supporting the correct framework target (package references will move from away the legacy `project.json` format. Please follow [this issue](https://github.com/Azure/azure-webjobs-sdk-script/issues/1928) to track this item)
- Missing `HttpRequestMessage` extension methods from WebApi client packages (e.g. `GetQueryNameValuePairs`, `CreateResponse`). The assembly is not registered by default and the approach is to either reference the package or bind to `HttpRequest` instead.
- Official support for Node.js version >= 8.4.0 only
- azure-functions-core-tools may require `sudo npm i --unsafe-perm` for installation on osx / linux
- `LoaderExceptions` errors when running the host locally with precompiled functions. Add `<PackageReference Include="Microsoft.NET.Sdk.Functions" Version="1.0.4" />` to your csproj, see ([#230](https://github.com/Azure/azure-functions-cli/issues/230#issuecomment-332333995))
- Throttling and the configuration options documented [here](https://github.com/Azure/azure-webjobs-sdk-script/wiki/Http-Functions#throttling) are not currently supported. ([#1953](https://github.com/Azure/azure-webjobs-sdk-script/issues/1953))
- 'unable to determine entry point' when using funcpack, see ([#254](https://github.com/Azure/azure-functions-cli/issues/254))
- Path casing issue causes a failure to load the worker module on Linux. See [this issue](https://github.com/Azure/azure-functions-cli/issues/270) for a workaround.

Additional issues currently tracked may be found [here](https://github.com/Azure/azure-webjobs-sdk-script/issues?q=is%3Aopen+is%3Aissue+label%3A2.0)
