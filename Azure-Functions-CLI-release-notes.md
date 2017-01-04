# Azure Functions CLI 0.9 release

## New Features

- There's a new logstream command for retrieving Azure Function logs. [CLI: func logstream command \#513](https://github.com/Azure/azure-webjobs-sdk-script/issues/513)

- We've removed the dependency on Yeoman, since it added some latency to `func new` experience. [Improve the function create experience via Template on CLI \#856](https://github.com/Azure/azure-webjobs-sdk-script/issues/856)

- Since the Azure Functions CLI is launched from Visual Studio and would close when the Functions host crashed, we added a key capture to the console window so that the host errors are still visible. [CLI: keep console window open if there's a crash \#1064](https://github.com/Azure/azure-webjobs-sdk-script/issues/1064)

- The CLI now has ASCII art in the help prompts

## Bug Fixes

- [CLI: Allow configuring CORS when running webhost locally \#1012](https://github.com/Azure/azure-webjobs-sdk-script/issues/1012)
- [CLI: folder with a "\." in it creates an invalid host ID \#1006](https://github.com/Azure/azure-webjobs-sdk-script/issues/1006)
- [CLI: New F\# app fails to run locally \#970](https://github.com/Azure/azure-webjobs-sdk-script/issues/970)
- [Timeout too short when debugging azure functions via cli \#788](https://github.com/Azure/azure-webjobs-sdk-script/issues/788)
- [CLI: func azure <X> list should scope to function apps on selected subscription \#930](https://github.com/Azure/azure-webjobs-sdk-script/issues/930)
- [Occasional console related exception \#1076](https://github.com/Azure/azure-webjobs-sdk-script/issues/1076)
- [CLI: func settings encrypt throws an exception \#931](https://github.com/Azure/azure-webjobs-sdk-script/issues/931)
- [CLI: ACL for port is registering to local user instead of domain user \#1067](https://github.com/Azure/azure-webjobs-sdk-script/issues/1067)
- [CLI: can't delete settings using CLI \#1065](https://github.com/Azure/azure-webjobs-sdk-script/issues/1065)
- [CLI: func function create opens new cmd window \#973](https://github.com/Azure/azure-webjobs-sdk-script/issues/973)
- [CLI: func function create throws Win32Exception \#966](https://github.com/Azure/azure-webjobs-sdk-script/issues/966)
- [Empty sample data file generated in function app folder on F5 in VS \#946](https://github.com/Azure/azure-webjobs-sdk-script/issues/946)
- [Secrets folder generated in function app folder when doing F5 from VS \#945](https://github.com/Azure/azure-webjobs-sdk-script/issues/945)
- [CLI: if Git is not on the path, just display a warning in "func init" \#1053](https://github.com/Azure/azure-webjobs-sdk-script/issues/1053)

