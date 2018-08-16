### Known issues
- Installing more that one extension is not very consistent at the moment. A [runtime update](https://github.com/Azure/azure-functions-host/pull/3196) is going to address this.

### Where are my extension installation logs
1. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
2. Navigate to D:\home\data\Functions\extensions
3. Each extension installation would generate a <Guid>.json file.

### How do i fix a function app in a bad state
1. Stop the function app.
2. Access kudu console through Platform Features -> Advanced Tools -> Debug Console (cmd)
3. Navigate to d:\home\site\wwwroot
4. Delete the bin directory
5. Edit extensions.csproj
6. Add / Update with the extensions with the version you need to install
7. Run `dotnet build extensions.csproj -o bin --no-incremental  --packages D:\home\.nuget`
8. Start the function app