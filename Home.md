### Overview
Please see the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-script/blob/master/README.md) for an overview of this project.

The main concept in this library is a **ScriptHost**. A ScriptHost is responsible for loading one or more script files (either Node.js or C# files) along with a companion [**manifest.json**](https://github.com/Azure/azure-webjobs-sdk-script/wiki/manifest.json) file, and bootstrapping those functions into a running [Azure WebJobs SDK](https://github.com/Azure/azure-webjobs-sdk) JobHost.

If you're familiar with JobHost and it's use in a continuous WebJob console app, the hosting model for ScriptHost will very familiar (ScriptHost is a subclass of JobHost):

```csharp
static void Main(string[] args)
{
    ScriptHostConfiguration config = new ScriptHostConfiguration()
    {
        ApplicationRootPath = Environment.CurrentDirectory,
        HostAssembly = Assembly.GetExecutingAssembly()
    };

    ScriptHost host = NodeScriptHost.Create(config);
    host.RunAndBlock();
}
```

### Samples
In the [sample](https://github.com/Azure/azure-webjobs-sdk-script/tree/master/sample) directory there are two sample console apps that you can run to see things in action. Just run the console apps to exercise their functions. Both samples include a timer based scheduled job, so you will see the functions running and producing output in the console window. Each sample also includes a Queue and WebHook sample that you can invoke.

* **Host.Node** - A Node.js script host example.
* **Host** - A C# script host example.

### Deployment
The deployment model for a ScriptHost based job is to deploy:

1. A **console app exe** that references the corresponding Script library (either *WebJobs.Script* or *WebJobs.Script.Node*)
2. A **script** directory containing your manifest.json and scripts. This folder should be in the root job directory, peer to the exe host.

You deploy all this to a Continuous WebJob as you would normally for a regular WebJobs SDK job.