> **Note: This page is no longer being updated, as it has been replaced by [the app settings page on docs.microsoft.com](https://docs.microsoft.com/azure/azure-functions/functions-app-settings).**

In addition to host level settings that are [configurable via host.json](https://github.com/Azure/azure-webjobs-sdk-script/wiki/host.json), there are also various things that you can configure via App Settings, which you can find on the Configure page in the Azure portal. When running locally, these same settings can be configured via environment variables.

|<sub>Name</sub>|<sub>Default</sub>|<sub>Description</sub>|
|:---|---|----|
|<sub>AzureWebJobsDisableHomepage</sub>| <sub>`false`</sub>|<sub>Set to "true" to disable the default landing page shown for the root of the Azure Functions site |
|<sub>FUNCTIONS_EXTENSION_VERSION</sub>| <sub>~1</sub>|<sub>The version specifier governing the version of the Azure Functions runtime will be used. The default is `~1` which means always run with the latest version of the specified major version (in this case 1). This can also be set to a version string to pin the app to specific version (e.g. 1.0.12345).</sub>|
|<sub>AzureWebJobs_TypeScriptPath</sub>|   |<sub>Path to the compiler used for TypeScript. This allows you to override the default if you need to.</sub>|
| <sub>AzureWebJobsDotNetReleaseCompilation</sub>|  <sub>`true`</sub>|<sub>Specifies whether to use Release mode when compiling .NET code. The default is Release mode. Set to "false" to force debug compilation.  |
|<sub>AzureWebJobsScriptRoot</sub>| <sub>On Azure, `%HOME%\site\wwwroot`</sub>|<sub>Specifies the path to the root directory where Functions live (i.e. where the host.json and individual function folders live). When running in Azure, will default to `%HOME%\site\wwwroot`.</sub>|
|<sub>APPINSIGHTS_INSTRUMENTATIONKEY</sub>|   |<sub>Specifies the Application Insights key if you're using App Insights</sub>|
|<sub>WEBSITE_MAX_DYNAMIC_APPLICATION_SCALE_OUT</sub>|   |<sub>Set a maximum number of instances that a function app can scale to. This limit is not yet fully supported - it does work to limit your scale out, but there are some cases where it might not be completely foolproof. See [this document](https://docs.microsoft.com/en-us/azure/azure-functions/event-driven-scaling#limit-scale-out) for the recommended approach for limiting scale out.</sub>|
|<sub>AzureWebJobsFeatureFlags</sub>|   |<sub>Set to a comma delimited list of beta features to enable. Beta features enabled by these flags are not production ready, but can be enabled for experimental use before they go live.</sub>|
|<sub>WEBSITE_USE_PLACEHOLDER</sub>|   |<sub>Set to 0 to disable placeholders.</sub>|