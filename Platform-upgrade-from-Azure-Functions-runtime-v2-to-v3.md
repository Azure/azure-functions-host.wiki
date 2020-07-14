In order to keep all elements of the Azure Functions service patched and maintained with security updates moving forward, we will be rolling out a platform upgrade in October 2020 for v2 applications.

For more information on the upgrade, please refer to the [GitHub announcement](https://github.com/Azure/app-service-announcements/issues/266).

Some .NET apps currently running in Azure Functions runtime v2 may be incompatible with v3. For each affected app, you can either choose to opt-out of the platform upgrade, meaning the underlying runtime for your app will continue to run but no longer receive security updates, or make changes to your app to be compatible with the changes.

## Upgrading a .NET function app from runtime v2 to v3

Azure Functions v2 apps target .NET Core 2.2 and v3 apps target .NET Core 3.1. If you are using any APIs that have [changed between .NET Core 2.2 and 3.1](https://docs.microsoft.com/dotnet/core/compatibility/2.2-3.1), you will need to make modifications to your app. The steps required to upgrade your application can be found in [our documentation](https://docs.microsoft.com/azure/azure-functions/functions-versions#migrating-from-2x-to-3x).

## Opting out of the upgrade (remain on Azure Functions v2)

If you do not upgrade your app to Azure Functions runtime v3, you may “pin” your app to Azure Functions v2.

To pin your app to Azure Functions v2, update the application setting `FUNCTIONS_EXTENSION_VERSION` to `~2.0`.