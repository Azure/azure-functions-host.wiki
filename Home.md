### Overview
Please see the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-script/blob/master/README.md) for an overview of this project.

The main concept in this library is a **ScriptHost**. A ScriptHost is responsible for loading one or more script files (either Node.js or C# files) along with a companion [**function.json**](https://github.com/Azure/azure-webjobs-sdk-script/wiki/function.json) file, and bootstrapping those functions into a running [Azure WebJobs SDK](https://github.com/Azure/azure-webjobs-sdk) JobHost. Global host configuration options are specified in a [**host.json**](http://github.com/Azure/azure-webjobs-sdk-script/wiki/host.json) metadata file in the root of the scripts directory.

If you're familiar with JobHost and it's use in a continuous WebJob console app, the hosting model for ScriptHost will very familiar (ScriptHost is a subclass of JobHost):

```csharp
static void Main(string[] args)
{
    ScriptHost host = ScriptHost.Create();
    host.RunAndBlock();
}
```

### Samples
In the [sample](https://github.com/Azure/azure-webjobs-sdk-script/tree/master/sample) directory there is a sample console app (**Host.Script**) that you can run to see things in action. The sample includes a timer based scheduled job, so you will see the functions running and producing output in the console window and WebJobs Dashboard. The sample also includes a Queue/Blob/WebHook functions that you can also trigger.

### Deployment
The deployment model for a ScriptHost based job is to deploy:

1. A **console app exe** that references the corresponding Script library (either **WebJobs.Script** or **WebJobs.Script.Node**)
2. A **scripts** directory your scripts and metadata files. This folder should be in the root job directory, peer to the exe host.

You deploy all this to a Continuous WebJob as you would normally for a regular WebJobs SDK job.