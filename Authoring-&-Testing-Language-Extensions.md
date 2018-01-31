🔥 🚧 This article is a work in progress. The instructions will change frequently, so please check back if you have any issues. 🚧 🔥 

# Authoring config driven language provider

## structure

Your langue worker needs to be in a directory named the same as the `Language` property (i.e. "python"). Inside the directory there needs to be your `worker.config.json` and the files needed to run your language worker

Example:
```
(root) (i.e. "C:\temp\workers")
| python
|| worker.config.json
|| worker.py
```

## worker.config.json

Your `worker.config.json` is a file that tell the Functions host how to start your language worker

Example:

```json
{
    "Description":{
        "Language":"python",
        "Extension":".py",
        "DefaultExecutablePath":"python",
        "DefaultWorkerPath":"worker.py"
        
    },
    "Arguments":[]
}
```

It has two sections: `Description` and `Arguments`. It's important not to include any other settings than what is shown in the example.

Description has 4 arguments that are used to determine when to use your language worker and how to start it.

- `Language`: this is your language descriptor. It doesn't actually need to match the language (You could name your python worker "python-beta1"). All characters need to be lower case and the directory name also needs to be lower case.
- `Extension`: this is the file extension your provider will be used for. (i.e. '.py' or '.test.py')
- `DefaultExecutablePath`: this is the executable that will be invoked, generally it is found on the `PATH`, but an absolute path can be used, if necessary (but probably shouldn't ship like that...) (i.e. "python" or "node")
- `DefaultWorkerPath`: This is the entry point for your worker. It will be passed in as the first argument (i.e. "worker.py" gets passed in with a fully qualified path "python C:/temp/workers/python/worker.py")

Arguments is an array of strings that is can be used to specify additional arguments after the filename

To learn about how the worker should behave and initiate the gRPC connection, please refer to [this](https://github.com/Azure/azure-webjobs-sdk-script/wiki/Language-Extensibility) document.

# Testing

## Dependencies

- [dotnet 2.1.2](https://github.com/dotnet/core/blob/master/release-notes/download-archives/2.1.2-sdk-download.md)
- whatever framework you're using on `PATH` (i.e. python)
- download latest "Functions.Private.xxx.zip" from `engineering/generic-language-worker` branch (should be [here](https://ci.appveyor.com/project/appsvc/azure-webjobs-sdk-script-y8o14/build/2.0.11497-hoyswall/artifacts))
    - You can alternative run everything from source code. Instructions for that are [here](https://github.com/Azure/azure-webjobs-sdk-script/wiki/Contributor-Onboarding).
    - be sure to unzip it somewhere you'll find it
- your implementation of the language worker
- a sample Function App project to run

## Instructions

- Set your environment variables (either globally or in your terminal session)
   - `AzureWebJobsScriptRoot` is the path to your Function App project (i.e. your sample code you're testing with)
   - `workers:config:path` is the path to your workers (i.e. "C:\temp\workers" which contains your worker "C:\temp\workers\python")
- start the host
   - from the "Functions.Private..." directory you unzipped earlier, go to "SiteExtensions/Functions"
   - dotnet .\Microsoft.Azure.WebJobs.Script.WebHost.dll

## Logs

- Logs default to file system. To see them in stdout, set `host:logger:consoleLoggingMode` to `always`.
- Host logs (which will tell you if there was a problem with your config/etc.) are under `Host`
- worker logs are under `Worker` and your `Language` property in your config will determine the directory name
- If you want full verbosity for the logs, be sure to use a `host.json` that looks something like:
```json
{
    "logger": {
        // Filtering for logs written by an ILogger object.
        "defaultLevel": "Trace",
        "categoryLevels": {
            "Worker": "Trace"
        },
        "fileLoggingMode": "always"
    }
}
```