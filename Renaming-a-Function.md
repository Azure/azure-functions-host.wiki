The UI does not directly support renaming a Function, but you can work around this using the following manual steps:

1. Stop your Function App. To do this, go under Function app settings / Go To App Service Settings, and click on the Stop button.
2. Go to Kudu Console: Function app settings / Go to Kudu
3. In Kudu Console, go to `D:\home\site\wwwroot` and rename the Function folder to the new name
4. Now go to `D:\home\data\Functions\secrets` and rename `[oldname].json` to `[newname].json`
5. Then go to `D:\home\data\Functions\sampledata` and rename `[oldname].dat` to `[newname].dat`
6. Start your function app, in the same place where you stopped it above
7. In the Functions UI, click the refresh button in the top left corner, and your renamed function should appear

Note that doing this can lose some historical logging.
